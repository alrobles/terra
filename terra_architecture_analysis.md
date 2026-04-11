# Architecture Analysis of the `terra` R Package: Rcpp Bindings for GDAL

## Executive Summary

The `terra` package (v1.8-83) implements a two-tier architecture where **C++ handles all computation and GDAL I/O** while **R serves as a thin orchestration layer**. The binding mechanism is Rcpp Modules (`RCPP_MODULE`), which exposes C++ classes directly to R as reference classes. This design allows R to act as a driver for block-based workflows, while all number-crunching and file I/O happens at native speed. Below is a detailed analysis organized by architectural concern.

---

## 1. Rcpp Module Binding Pattern

**Key File:** `src/RcppModule.cpp`

Terra uses the **Rcpp Modules** pattern rather than the more common `Rcpp::export` function-by-function approach. A single monolithic module named `"spat"` is declared at line 217:

```cpp
RCPP_MODULE(spat){
    using namespace Rcpp;
    ...
}
```

Within this module, C++ classes are exposed using `class_<T>("T")` declarations with method, property, and field chaining:

- **`SpatExtent`** (line 267): Exposed with two constructors, property accessors (`.property("vector", &SpatExtent::asVector)`), and methods like `align`, `intersect`.
- **`SpatOptions`** (line 311): Configuration object with getters/setters for memory fraction, data types, file types, GDAL options.
- **`SpatDataFrame`** (line 362): Typed column accessors for integer, double, string, long, and boolean vectors.
- **`SpatVector`** (line 449): 100+ methods for geometric operations (buffer, intersect, union).
- **`SpatRaster`** (line 684): 200+ method bindings covering I/O, computation, metadata—the central workhorse.

**Binding techniques used:**
- `.constructor<Types...>()` for typed constructors (e.g., line 687: `std::vector<size_t>, std::vector<double>, std::string`)
- `.method("name", &Class::method)` for method dispatch (line 695: `.method("has_error", &SpatRaster::hasError)`)
- `.property("name", &getter, &setter)` for bidirectional properties (line 725: `.property("extent", &SpatRaster::getExtent, &SpatRaster::setExtent)`)
- `.field("name", &Class::member)` for direct field access
- `.field_readonly(...)` for read-only access

**Helper wrapper functions** bridge Rcpp types to pure C++ types when needed. For example, `getBlockSizeR()` (line 42) converts the C++ `BlockSize` struct to an `Rcpp::List`:

```cpp
Rcpp::List getBlockSizeR(SpatRaster* r, SpatOptions* opt) {
    BlockSize bs = r->getBlockSize(*opt);
    Rcpp::List L = Rcpp::List::create(
        Rcpp::Named("row") = bs.row,
        Rcpp::Named("nrows") = bs.nrows,
        Rcpp::Named("n") = bs.n);
    return(L);
}
```

**Module loading** happens at package startup in `R/zzz.R` (line 42):
```r
loadModule("spat", TRUE)
```

The auto-generated `src/RcppExports.cpp` provides additional standalone C function wrappers (e.g., `_terra_have_TBB()` at line 14) registered via a `CallEntries` table (line 444), including the module bootstrap entry `_rcpp_module_boot_spat` (line 482).

**Lesson:** Rcpp Modules are ideal when the C++ library has rich, stateful objects (like rasters with open GDAL connections). The module pattern avoids the boilerplate of writing individual `Rcpp::export` wrappers for hundreds of methods.

---

## 2. R-Side Thin Wrapper Architecture (S4 Classes as Opaque Handles)

**Key File:** `R/Aclasses.R`

Every core type is an S4 class with a **single slot** `pntr = "C++Object"` that holds a reference to the Rcpp-exposed C++ object:

```r
setClass("SpatRaster",
    representation(pntr = "C++Object"),
    prototype(pntr = NULL),
    validity = function(object) {
        if (is.null(object@pntr) || is(object@pntr, "Rcpp_SpatRaster")) {
            return(TRUE)
        } else {
            return(FALSE)
        }
    }
)
```
(Lines 6–20)

The same pattern repeats for `SpatVector` (line 55), `SpatExtent` (line 106), `SpatOptions` (line 123), `SpatRasterDataset` (line 22), `SpatVectorProxy` (line 71), and `SpatVectorCollection` (line 88).

This means **R objects are lightweight handles**—they carry no data themselves. All state lives in C++. When an R method is called, it simply delegates to `object@pntr$method(...)`.

**Example from `R/rast.R` (line 35–36):**
```r
r <- methods::new("SpatRaster")
r@pntr <- SpatRaster$new(c(nrows, ncols, nlyrs), e, crs)
```

**Example from `R/read.R` (line 8):**
```r
success <- x@pntr$readStart()
```

**Lesson:** The "opaque handle" pattern (single `pntr` slot wrapping a C++ object) is directly transferable to Python. An xarray-based system could use a similar approach where Python objects hold a `ctypes` or `pybind11` pointer to a C++ computation engine.

---

## 3. GDAL I/O Layer: Connection Management and RasterIO

**Key Files:** `src/read_gdal.cpp`, `src/write_gdal.cpp`, `src/gdalio.h`, `src/gdalio.cpp`

### 3a. Read Path

The read lifecycle follows an **open-read-close** protocol:

1. **`readStartGDAL()`** (`src/read_gdal.cpp`, line 1349): Opens the GDAL dataset and stores the connection:
   ```cpp
   GDALDataset *poDataset = openGDAL(source[src].filename, 
       GDAL_OF_RASTER | GDAL_OF_READONLY, ...);
   source[src].gdalconnection = poDataset;
   source[src].open_read = true;
   ```

2. **`readValuesGDAL()`** (line 1518): Reads a rectangular chunk using GDAL's `RasterIO` API:
   ```cpp
   err = poDataset->RasterIO(GF_Read, col, row, ncols, nrows, 
       &out[0], ncols, nrows, GDT_Float64, nl, &panBandMap[0], 0, 0, 0, NULL);
   ```
   After reading, it applies NoData masking and scale/offset via the `NAso()` helper (line 1583).

3. **`readStopGDAL()`** (line 1373): Closes the dataset:
   ```cpp
   GDALClose((GDALDatasetH) source[src].gdalconnection);
   source[src].open_read = false;
   ```

### 3b. Write Path

1. **`writeStartGDAL()`** (`src/write_gdal.cpp`, line 335): Creates the output dataset:
   ```cpp
   poDS = poDriver->Create(filename.c_str(), ncol(), nrow(), nlyr(), gdt, papszOptions);
   ```
   Handles driver selection (lines 346–357), datatype determination (lines 372–441), and GDAL creation options including compression (line 476).

2. **`writeValuesGDAL()`** (line 898): Writes blocks via `RasterIO(GF_Write, ...)`:
   ```cpp
   err = source[0].gdalconnection->RasterIO(GF_Write, startcol, startrow, 
       ncols, nrows, &vals[0], ncols, nrows, GDT_Float64, nl, NULL, ...);
   ```
   Also handles type conversion for integer outputs (lines 971–1048) and tracks per-band statistics (lines 920–960).

3. **`writeStopGDAL()`** (line 1049): Computes final statistics and closes:
   ```cpp
   GDALClose((GDALDatasetH) source[0].gdalconnection);
   ```

### 3c. Driver Selection

`src/gdalio.cpp` (lines 18–57) maps file extensions to GDAL drivers:
- `.tif` → `GTiff`, `.nc` → `netCDF`, `.gpkg` → `GPKG`, `.img` → `HFA`, etc.

The `openGDAL()` function (line 99) wraps `GDALOpenEx()` with configurable allowed drivers and open options.

**Lesson:** The clean separation of open/read/close with per-source connection state is essential for supporting heterogeneous multi-file datasets. For xarray, a similar `DatasetHandle` abstraction wrapping `GDALDatasetH` would be valuable.

---

## 4. Block-Based Processing: The Core Computation Pattern

**Key Files:** `src/memory.cpp`, `src/spatRaster.h` (lines 188–194), `R/app.R`

This is the most important architectural pattern in terra.

### 4a. Memory Decision System (`src/memory.cpp`)

**`canProcessInMemory()`** (line 24): Dynamically decides in-memory vs. chunked processing:
```cpp
double demand = size() * opt.ncopies;  // total cells × copies needed
if (demand < opt.get_memmin()) return true;  // small data → always in-memory
double supply = availableRAM() * opt.get_memfrac();  // available RAM × fraction
return (demand < supply);
```

**`chunkSize()`** (line 44): Computes optimal rows per chunk:
```cpp
double cells_in_row = ncol() * nlyr() * n;
double rows = supply * frac / cells_in_row;
```

**`getBlockSize()`** (line 95): Produces a `BlockSize` struct:
```cpp
class BlockSize {
    std::vector<size_t> row;   // starting row for each block
    std::vector<size_t> nrows; // rows in each block
    size_t n;                  // total number of blocks
};
```

Platform-specific RAM detection (`src/ram.cpp`): uses `GlobalMemoryStatusEx` on Windows (line 41), `/proc/meminfo` on Linux (line 46), and Mach VM statistics on macOS (line 76).

### 4b. The "R as Driver" Block Loop

The canonical computation pattern, best seen in `R/app.R` (lines 55–189):

```r
setMethod("app", signature(x="SpatRaster"),
function(x, fun, ..., cores=1, filename="", overwrite=FALSE, wopt=list()) {
    # Fast path: built-in C++ functions
    txtfun <- .makeTextFun(fun)
    if (txtfun %in% .cpp_funs) {
        x@pntr <- x@pntr$summary(txtfun, na.rm, opt)  # entirely in C++
        return(messages(x, "app"))
    }
    
    # Slow path: custom R function with block processing
    readStart(x)
    on.exit(readStop(x))
    b <- writeStart(out, filename, overwrite, wopt=wopt, n=ncops, sources=sources(x))
    for (i in 1:b$n) {
        v <- readValues(x, b$row[i], b$nrows[i], 1, nc, TRUE)
        r <- apply(v, 1, fun, ...)
        writeValues(out, r, b$row[i], b$nrows[i])
    }
    writeStop(out)
})
```

**Key observations:**
1. **Two-tier dispatch**: Built-in functions (sum, mean, median, etc.) route entirely to C++ (line 63). Custom R functions fall back to the block loop.
2. **Block size is computed by C++** based on available RAM and raster dimensions, then returned to R as a list.
3. **R only holds one block in memory at a time**, reading and writing sequentially.
4. **Parallel support**: When `cores > 1`, uses `parallel::parRapply()` (line 159) to parallelize within each block.

The same pattern appears in:
- `R/focal.R`: Built-in focal functions call `x@pntr$focal(...)` (line 51); custom functions use the block loop with `x@pntr$focalValues()` for window extraction (line 117).
- `R/arith.R`: Simple block loop with `readValues` → `fun(v)` → `writeValues` (lines 27–32).
- `R/lapp.R`, `R/tapp.R`, `R/rapp.R`: All follow the same readStart/block-loop/writeStop pattern.

**Lesson:** This is the most transferable pattern for xarray. The concept of computing `BlockSize` in C++ based on available memory, then having Python drive a `read_block → compute → write_block` loop, enables processing datasets larger than RAM while keeping the user-facing API simple.

---

## 5. Computation-Heavy Operations in C++

**Key Files:** `src/arith.cpp`, `src/focal.cpp`, `src/raster_stats.cpp`, `src/raster_methods.cpp`

### 5a. Raster Arithmetic (`src/arith.cpp`, line 170)

The `SpatRaster::arith()` method demonstrates **fully C++ block processing**:

```cpp
SpatRaster SpatRaster::arith(SpatRaster x, std::string oper, bool falseNA, SpatOptions &opt) {
    SpatRaster out = geometry(nl);
    readStart();
    x.readStart();
    out.writeStart(opt, filenames());
    
    for (size_t i = 0; i < out.bs.n; i++) {
        std::vector<double> a, b;
        readBlock(a, out.bs, i);      // read block from this raster
        x.readBlock(b, out.bs, i);    // read block from other raster
        recycle(a, b);                // handle layer recycling
        
        // Apply operator using std::transform
        if (oper == "+") {
            std::transform(a.begin(), a.end(), b.begin(), a.begin(), std::plus<double>());
        } else if (oper == "-") {
            std::transform(a.begin(), a.end(), b.begin(), a.begin(), std::minus<double>());
        }
        // ... more operators
        
        out.writeBlock(a, i);
    }
    out.writeStop();
    readStop();
    x.readStop();
    return out;
}
```
(Lines 170–290)

**Notable details:**
- Uses `std::transform` with standard functors for basic arithmetic (lines 235–241)
- Operator overloads handle NaN propagation (e.g., `operator%()` at line 77 checks `std::isnan()`)
- The `recycle()` function handles mismatched layer counts (line 232)
- `smooth_operator()` (line 140) normalizes and validates operator strings

### 5b. Focal Operations (`src/focal.cpp`)

`focal_values()` (line 43) extracts windowed neighborhoods efficiently in C++:
- Computes padding for window dimensions (lines 52–66)
- Reads data blocks with extra rows for window overlap (line 101)
- Handles global lon/lat wraparound (lines 120–127)
- Returns a flat vector that R can reshape into a matrix

This allows R to call `x@pntr$focalValues(w, fillvalue, row, nrows, opt)` and receive pre-extracted windows, avoiding O(n × window_size) R-level array slicing.

### 5c. Statistical Operations (`src/raster_stats.cpp`)

`freq()` (line 34) uses block-wise `std::map<double, size_t>` frequency tables:
```cpp
BlockSize bs = getBlockSize(opt);
for (size_t i=0; i<bs.n; i++) {
    readValues(v, bs.row[i], bs.nrows[i], 0, nc);
    // accumulate into map
}
```

`quantile()` (line 137) reads all layers per cell, computes quantile per cell across layers.

**Lesson:** The pattern of "built-in operations are fully C++ block loops, custom functions fall back to R block loops" is powerful. For xarray, the equivalent would be: NumPy ufuncs and known operations run in C++ via the dask/xarray engine, while arbitrary Python callables use the block-loop pattern.

---

## 6. Multi-Source Architecture

**Key File:** `src/spatRaster.h` (line 221)

A `SpatRaster` contains a **vector of `SpatRasterSource`** objects:
```cpp
std::vector<SpatRasterSource> source;
```

Each `SpatRasterSource` (line 54) tracks:
- **GDAL connection**: `GDALDataset* gdalconnection` (line 59)
- **Dimensions**: `ncol, nrow, nlyr` (lines 74–75)
- **In-memory data**: `std::vector<double> values` (line 123), `bool memory` (line 148)
- **Band mapping**: `std::vector<size_t> layers` (line 103) for selecting bands from multi-band files
- **Metadata**: time, depth, units, categories, color tables (lines 110–146)

When `readStart()` is called, it iterates over all sources and opens each one. When `readValues()` is called, it reads from each source and concatenates the results. This enables a single `SpatRaster` to represent layers from different files seamlessly.

**Lesson:** A multi-source abstraction is essential for lazily-loaded datasets. For xarray, this maps to `dask.array` backed by multiple zarr/netCDF stores, but terra's approach of managing the source list in C++ with explicit open/close lifecycle gives finer control over file handles.

---

## 7. Options and Configuration Flow

**Key Files:** `src/spatBase.h` (line 104), `R/options.R`

`SpatOptions` is a C++ class (lines 104–219 of `spatBase.h`) that carries all processing configuration:
- Memory control: `memmax`, `memmin`, `memfrac`, `ncopies` (lines 108–110, 124)
- I/O: `filetype`, `datatype`, `filenames`, `gdal_options` (lines 127–148)
- Behavior: `todisk`, `overwrite`, `threads`, `verbose` (lines 107, 130, 126, 135)
- Default data type: `FLT4S` (line 127), default file type: `GTiff` (line 128)

R-side option management (`R/options.R`, line 4) creates a package-level `SpatOptions` object on attach:
```r
opt <- methods::new("SpatOptions")
opt@pntr <- SpatOptions$new()
```

Every C++ computation method accepts `SpatOptions &opt`, allowing per-call configuration of output format, memory limits, and GDAL creation options.

**Lesson:** A centralized options object that flows through every operation is cleaner than global state. For xarray, a similar `ComputeContext` carrying chunk sizes, memory limits, and backend preferences would be useful.

---

## 8. Error/Warning Propagation

**Key File:** `src/spatBase.h` (lines 49–101)

Every major C++ class inherits `SpatMessages`:
```cpp
class SpatMessages {
    bool has_error = false;
    bool has_warning = false;
    std::string error;
    std::vector<std::string> warnings;
    void setError(std::string s);
    std::string getError();
    void addWarning(std::string s);
    std::vector<std::string> getWarnings();
};
```

After each C++ method call, R checks for errors/warnings via `messages(x, "methodname")`. This avoids exceptions crossing the R-C++ boundary and provides a consistent error reporting mechanism.

**Lesson:** For pybind11/ctypes bindings, a similar message-passing pattern (return codes + message buffer) is safer than throwing C++ exceptions into Python.

---

## 9. Summary: Reusable Techniques for an xarray-based System

| Terra Pattern | Technique | xarray Equivalent |
|---|---|---|
| **Rcpp Module** (single `RCPP_MODULE(spat)`) | Expose entire C++ class hierarchy as a named module | pybind11 module exposing C++ engine classes |
| **Opaque handle** (S4 with single `pntr` slot) | R objects are lightweight wrappers around C++ objects | Python classes holding `capsule`/`shared_ptr` to C++ objects |
| **Two-tier dispatch** (C++ fast path + R fallback) | Built-in ops run entirely in C++; custom functions use block loop | NumPy ufuncs → C++ engine; arbitrary callables → dask block map |
| **Block-based processing** (`getBlockSize` → loop) | C++ computes optimal chunk sizes; R/Python drives the loop | dask chunk graph or explicit block iterator |
| **Adaptive memory management** (`canProcessInMemory`) | Query available RAM at runtime to decide processing strategy | dask scheduler + memory-aware chunking |
| **Multi-source abstraction** (`vector<SpatRasterSource>`) | Heterogeneous files behind a single logical array | xarray `open_mfdataset` with zarr/netCDF backends |
| **GDAL connection lifecycle** (readStart/readValues/readStop) | Explicit open/close for file handles with per-source state | Context managers around GDAL/rasterio handles |
| **Options object** (`SpatOptions` flows through all methods) | Per-call configuration of memory, output format, GDAL options | `ComputeContext` or `BackendOptions` dataclass |
| **Message-based error propagation** (`SpatMessages`) | Errors/warnings stored in object, checked after C++ returns | Return status codes + error buffer instead of cross-boundary exceptions |

---

## Block-Based Read/Write Pattern Flow Diagram

| Phase | C++ Function | R Function | Purpose |
|-------|--------------|-----------|---------|
| **SETUP** | `readStartGDAL()` | `readStart()` | Opens GDAL datasets; marks `open_read=true` |
| | `writeStartGDAL()` | `writeStart()` | Creates output file; computes `BlockSize` struct with block dimensions |
| **LOOP INIT** | - | `b <- writeStart(...)`  | Returns BlockSize: `b$n`, `b$row[i]`, `b$nrows[i]` |
| **BLOCK READ** | `readValuesGDAL()` with `RasterIO(GF_Read,...)` | `readValues(x, b$row[i], b$nrows[i], ...)` | Reads rectangular chunk via GDAL RasterIO call |
| **PROCESS** | - | User R function on chunk data | Transform/apply function to block |
| **BLOCK WRITE** | `writeValuesGDAL()` with `RasterIO(GF_Write,...)` | `writeValues(out, result, b$row[i], ...)` | Writes rectangular chunk via GDAL RasterIO call |
| **LOOP** | - | `for (i in 1:b$n)` | Repeat for all blocks |
| **CLEANUP** | `readStopGDAL()` | `readStop()` | Closes GDAL datasets; marks `open_read=false` |
| | `writeStopGDAL()` | `writeStop()` | Computes statistics; closes output file |
