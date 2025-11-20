# Terra Package Analysis

## Overview
This document analyzes the Terra package files to understand how to create a similar R package that uses `x@pntr$summary(fun, na.rm, opt)` calls.

## Files to analyze:
- https://github.com/alrobles/terra/blob/master/src/RcppModule.cpp
- https://github.com/alrobles/terra/blob/master/src/spatRaster.cpp
- https://github.com/alrobles/terra/blob/master/src/spatRaster.h

## Implementation Analysis

### 1. Method Definition in Header File (spatRaster.h)
The summary method is defined in `/workspace/src/spatRaster.h` at lines 874-875:
```cpp
SpatRaster summary(std::string fun, bool narm, SpatOptions &opt);
SpatRaster summary_numb(std::string fun, std::vector<double> add, bool narm, SpatOptions &opt);
```

### 2. Rcpp Module Registration (RcppModule.cpp)
The method is exposed to R in `/workspace/src/RcppModule.cpp` at lines 1039-1040:
```cpp
.method("summary", &SpatRaster::summary)
.method("summary_numb", &SpatRaster::summary_numb)
```

### 3. Implementation in arith.cpp
The actual implementation is in `/workspace/src/arith.cpp`:

- `summary` method (lines 1438-1441):
```cpp
SpatRaster SpatRaster::summary(std::string fun, bool narm, SpatOptions &opt) {
    std::vector<double> add;
    return summary_numb(fun, add, narm, opt);
}
```

- `summary_numb` method (lines 1384-1435) implements the core functionality:
  - Validates the function name using `haveFun()`
  - Gets the function using `getFun()`
  - Processes the raster data block by block
  - Applies the summary function to each pixel across layers

### 4. Function Registry (vecmath.cpp)
The available summary functions are defined in `/workspace/src/vecmath.cpp`:

- `haveFun()` function (lines 25-32) defines the list of allowed functions:
```cpp
std::vector<std::string> f {"sum", "mean", "median", "modal", "which", "which.min", "which.max", "min", "max", "prod", "any", "all", "sd", "std", "first", "expH"};
```

- `getFun()` function (lines 34-72) maps function names to actual C++ functions:
  - "mean" -> `vmean<double>`
  - "sum" -> `vsum<double>`
  - "min" -> `vmin<double>`
  - etc.

### 5. Core Vector Math Functions (vecmath.h)
The header file `/workspace/src/vecmath.h` contains template functions like:
- `vsum()` - computes sum of vector elements
- `vmean()` - computes mean of vector elements
- `vmin()`, `vmax()` - compute min/max
- `vmedian()` - computes median
- etc.

## How to Create Your Own Package with Similar Functionality

### 1. Define Your Data Structure
Create a C++ class that represents your data structure (similar to `SpatRaster`):
```cpp
class MyDataStructure {
public:
    // Your data members
    MyDataStructure summary(std::string fun, bool narm, MyOptions &opt);
    MyDataStructure summary_numb(std::string fun, std::vector<double> add, bool narm, MyOptions &opt);
};
```

### 2. Implement Summary Functions
Create functions similar to those in vecmath.h:
```cpp
template <typename T>
T vsum(const std::vector<T>& v, bool narm) {
    // Implementation for sum
}

template <typename T>
T vmean(const std::vector<T>& v, bool narm) {
    // Implementation for mean
}
```

### 3. Create Function Registry
Implement `haveFun` and `getFun` functions:
```cpp
bool haveFun(std::string fun) {
    std::vector<std::string> f {"sum", "mean", "min", "max"}; // Add your functions
    auto it = std::find(f.begin(), f.end(), fun);
    return (it != f.end());
}

std::function<double(std::vector<double>&, bool)> getFun(std::string fun) {
    if (fun == "mean") {
        return vmean<double>;
    } else if (fun == "sum") {
        return vsum<double>;
    }
    // Add other functions
    return vmean<double>; // default
}
```

### 4. Implement Summary Methods
In your main class, implement the summary methods similar to arith.cpp:
```cpp
MyDataStructure MyDataStructure::summary_numb(std::string fun, std::vector<double> add, bool narm, MyOptions &opt) {
    MyDataStructure out = geometry(1); // Create output structure
    if (!hasValues()) { return out; }
    
    // Validate function
    if (!haveFun(fun)) {
        out.setError("unknown function argument");
        return out;
    }
    
    // Get the function to apply
    std::function<double(std::vector<double>&, bool)> sumFun = getFun(fun);
    
    // Process data block by block
    for (/* your data blocks */) {
        std::vector<double> values = getBlockData(i);
        std::vector<double> results;
        
        for (size_t j = 0; j < values.size(); j++) {
            std::vector<double> pixelValues = getPixelValues(values, j);
            double result = sumFun(pixelValues, narm);
            results.push_back(result);
        }
        
        writeBlock(out, results, i);
    }
    
    return out;
}
```

### 5. Register with Rcpp Module
Register your class and methods in your Rcpp module:
```cpp
RCPP_MODULE(your_module_name) {
    class_<MyDataStructure>("MyDataStructure")
        .constructor()
        .method("summary", &MyDataStructure::summary)
        // other methods
    ;
}
```

### 6. R Interface
On the R side, you can then use:
```r
# Create your object
obj <- create_my_object()

# Call the summary method
result <- obj$summary("mean", na.rm = TRUE, opt = options())
```

## Key Components Summary
1. **C++ Class** - Your main data structure
2. **Vector Math Functions** - Functions to perform operations on vectors
3. **Function Registry** - Maps string names to function pointers
4. **Rcpp Module** - Exposes C++ methods to R
5. **R Interface** - Access the methods via object$method() syntax

This architecture allows for efficient processing of large datasets while providing a flexible interface for various summary operations.