# Creating Your Own Package with Summary Functionality

## Complete Example

Here's a complete example of how to create your own R package that mimics the Terra package's `x@pntr$summary(fun, na.rm, opt)` functionality.

### 1. Directory Structure
```
my_package/
├── DESCRIPTION
├── NAMESPACE
├── R/
│   └── RcppExports.R
├── src/
│   ├── my_data_structure.h
│   ├── my_data_structure.cpp
│   ├── vecmath_custom.h
│   ├── vecmath_custom.cpp
│   ├── RcppExports.cpp
│   └── RcppModule.cpp
└── inst/
    └── include/
        └── my_package/
            └── my_data_structure.h
```

### 2. Core Header File (src/my_data_structure.h)
```cpp
#ifndef MY_DATA_STRUCTURE_H
#define MY_DATA_STRUCTURE_H

#include <Rcpp.h>
#include <functional>
#include <vector>
#include <string>

class MyDataStructure {
private:
    std::vector<std::vector<double>> data;  // 2D data structure
    size_t nrow, ncol;

public:
    MyDataStructure();
    MyDataStructure(size_t rows, size_t cols);
    
    void setData(const std::vector<std::vector<double>>& input_data);
    bool hasValues() const;
    
    // Summary methods
    MyDataStructure summary(std::string fun, bool narm);
    MyDataStructure summary_numb(std::string fun, std::vector<double> add, bool narm);
    
    // Helper methods
    size_t n_rows() const { return nrow; }
    size_t n_cols() const { return ncol; }
    std::vector<double> get_column(size_t col_idx) const;
};

#endif
```

### 3. Vector Math Functions Header (src/vecmath_custom.h)
```cpp
#ifndef VECMATH_CUSTOM_H
#define VECMATH_CUSTOM_H

#include <functional>
#include <string>
#include <vector>

// Function registry
bool haveFun(std::string fun);
std::function<double(std::vector<double>&, bool)> getFun(std::string fun);

// Vector math functions
template <typename T>
T vsum(const std::vector<T>& v, bool narm) {
    if (v.empty()) return std::numeric_limits<T>::quiet_NaN();
    T x = 0;
    if (narm) {
        for (size_t i = 0; i < v.size(); i++) {
            if (!std::isnan(v[i])) {
                x += v[i];
            }
        }
    } else {
        for (size_t i = 0; i < v.size(); i++) {
            if (std::isnan(v[i])) {
                return std::numeric_limits<T>::quiet_NaN();
            }
            x += v[i];
        }
    }
    return x;
}

template <typename T>
T vmean(const std::vector<T>& v, bool narm) {
    if (v.empty()) return std::numeric_limits<T>::quiet_NaN();
    T sum = 0;
    size_t count = 0;
    if (narm) {
        for (size_t i = 0; i < v.size(); i++) {
            if (!std::isnan(v[i])) {
                sum += v[i];
                count++;
            }
        }
    } else {
        for (size_t i = 0; i < v.size(); i++) {
            if (std::isnan(v[i])) {
                return std::numeric_limits<T>::quiet_NaN();
            }
            sum += v[i];
            count++;
        }
    }
    if (count == 0) return std::numeric_limits<T>::quiet_NaN();
    return sum / static_cast<T>(count);
}

template <typename T>
T vmin(const std::vector<T>& v, bool narm) {
    if (v.empty()) return std::numeric_limits<T>::quiet_NaN();
    T min_val = v[0];
    bool found_valid = !std::isnan(v[0]);
    
    if (narm) {
        for (size_t i = 1; i < v.size(); i++) {
            if (!std::isnan(v[i])) {
                if (!found_valid || v[i] < min_val) {
                    min_val = v[i];
                    found_valid = true;
                }
            }
        }
    } else {
        for (size_t i = 1; i < v.size(); i++) {
            if (std::isnan(v[i])) {
                return std::numeric_limits<T>::quiet_NaN();
            }
            if (v[i] < min_val) {
                min_val = v[i];
            }
        }
    }
    return found_valid ? min_val : std::numeric_limits<T>::quiet_NaN();
}

template <typename T>
T vmax(const std::vector<T>& v, bool narm) {
    if (v.empty()) return std::numeric_limits<T>::quiet_NaN();
    T max_val = v[0];
    bool found_valid = !std::isnan(v[0]);
    
    if (narm) {
        for (size_t i = 1; i < v.size(); i++) {
            if (!std::isnan(v[i])) {
                if (!found_valid || v[i] > max_val) {
                    max_val = v[i];
                    found_valid = true;
                }
            }
        }
    } else {
        for (size_t i = 1; i < v.size(); i++) {
            if (std::isnan(v[i])) {
                return std::numeric_limits<T>::quiet_NaN();
            }
            if (v[i] > max_val) {
                max_val = v[i];
            }
        }
    }
    return found_valid ? max_val : std::numeric_limits<T>::quiet_NaN();
}

#endif
```

### 4. Implementation File (src/my_data_structure.cpp)
```cpp
#include "my_data_structure.h"
#include "vecmath_custom.h"
#include <limits>
#include <algorithm>

MyDataStructure::MyDataStructure() : nrow(0), ncol(0) {}

MyDataStructure::MyDataStructure(size_t rows, size_t cols) : nrow(rows), ncol(cols) {
    data.resize(rows, std::vector<double>(cols, 0.0));
}

void MyDataStructure::setData(const std::vector<std::vector<double>>& input_data) {
    data = input_data;
    nrow = data.size();
    ncol = nrow > 0 ? data[0].size() : 0;
}

bool MyDataStructure::hasValues() const {
    return !data.empty() && nrow > 0 && ncol > 0;
}

MyDataStructure MyDataStructure::summary(std::string fun, bool narm) {
    std::vector<double> add;
    return summary_numb(fun, add, narm);
}

MyDataStructure MyDataStructure::summary_numb(std::string fun, std::vector<double> add, bool narm) {
    MyDataStructure out(1, ncol);  // Output has 1 row, same number of columns
    
    if (!hasValues()) {
        return out;
    }
    
    if (!haveFun(fun)) {
        Rcpp::stop("Unknown function: " + fun);
    }
    
    std::function<double(std::vector<double>&, bool)> sumFun = getFun(fun);
    
    // Process each column
    for (size_t j = 0; j < ncol; j++) {
        std::vector<double> col_data = get_column(j);
        
        // Add additional values if provided
        if (!add.empty()) {
            col_data.insert(col_data.end(), add.begin(), add.end());
        }
        
        double result = sumFun(col_data, narm);
        out.data[0][j] = result;
    }
    
    return out;
}

std::vector<double> MyDataStructure::get_column(size_t col_idx) const {
    std::vector<double> col;
    if (col_idx >= ncol) return col;
    
    col.reserve(nrow);
    for (size_t i = 0; i < nrow; i++) {
        col.push_back(data[i][col_idx]);
    }
    return col;
}
```

### 5. Function Registry Implementation (src/vecmath_custom.cpp)
```cpp
#include "vecmath_custom.h"
#include <algorithm>
#include <string>

bool haveFun(std::string fun) {
    std::vector<std::string> f {"sum", "mean", "min", "max", "median", "sd"};
    auto it = std::find(f.begin(), f.end(), fun);
    return (it != f.end());
}

std::function<double(std::vector<double>&, bool)> getFun(std::string fun) {
    if (fun == "mean") {
        return vmean<double>;
    } else if (fun == "sum") {
        return vsum<double>;
    } else if (fun == "min") {
        return vmin<double>;
    } else if (fun == "max") {
        return vmax<double>;
    }
    // Default to mean if function not recognized
    return vmean<double>;
}
```

### 6. Rcpp Module Registration (src/RcppModule.cpp)
```cpp
#include <Rcpp.h>
#include "my_data_structure.h"

RCPP_EXPOSED_CLASS(MyDataStructure)

RCPP_MODULE(my_module) {
    using namespace Rcpp;
    
    class_<MyDataStructure>("MyDataStructure")
        .constructor()
        .constructor<size_t, size_t>()
        .method("summary", &MyDataStructure::summary)
        .method("summary_numb", &MyDataStructure::summary_numb)
        .property("nrow", &MyDataStructure::n_rows)
        .property("ncol", &MyDataStructure::n_cols)
        .method("hasValues", &MyDataStructure::hasValues)
    ;
}
```

### 7. R Interface (R/my_package.R)
```r
#' My Data Structure Class
#'
#' Creates an object that supports summary operations similar to Terra
#'
#' @param rows Number of rows
#' @param cols Number of columns
#' @return An object of class MyDataStructure
#' @export
create_my_data_structure <- function(rows = 1, cols = 1) {
  obj <- new(MyDataStructure, rows, cols)
  return(obj)
}

#' @export
print.MyDataStructure <- function(x) {
  cat("MyDataStructure object\n")
  cat("Dimensions:", x$nrow, "x", x$ncol, "\n")
  cat("Has values:", x$hasValues(), "\n")
}

#' @export
summary_method <- function(obj, fun = "mean", na.rm = FALSE) {
  if (!obj$hasValues()) {
    stop("Object has no values")
  }
  return(obj$summary(fun, na.rm))
}
```

### 8. Package DESCRIPTION File
```
Package: my_package
Type: Package
Title: My Package with Summary Functionality
Version: 0.1.0
Authors@R: person("Your", "Name", email = "your.email@example.com", role = c("aut", "cre"))
Description: A package that demonstrates how to create objects with summary methods similar to the Terra package.
License: GPL-3
Encoding: UTF-8
LazyData: true
RoxygenNote: 7.2.3
Imports: Rcpp
LinkingTo: Rcpp
```

### 9. NAMESPACE File
```
# Generated by roxygen2: do not edit by hand

export(create_my_data_structure)
import(Rcpp)
useDynLib(my_package, .registration = TRUE)
```

## Usage Example

Once your package is built and installed, you can use it like this:

```r
library(my_package)

# Create your data structure
data_obj <- create_my_data_structure(5, 3)  # 5 rows, 3 columns

# Set some example data (this would depend on your specific implementation)
# data_obj$setData(your_data)

# Call the summary method similar to Terra
result <- data_obj$summary("mean", na.rm = TRUE)
print(result)

# Other functions
min_result <- data_obj$summary("min", na.rm = FALSE)
max_result <- data_obj$summary("max", na.rm = TRUE)
```

## Key Points to Remember

1. **Memory Management**: Use Rcpp properly to manage memory between C++ and R
2. **Error Handling**: Always validate inputs and handle edge cases
3. **NA/NaN Handling**: Implement proper NA/NaN handling with the `narm` parameter
4. **Performance**: Process data in chunks when dealing with large datasets
5. **Testing**: Thoroughly test your functions with various data types and edge cases

This architecture provides a flexible and efficient way to implement summary operations on custom data structures, similar to how the Terra package works.