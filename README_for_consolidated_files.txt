Terra Package Source Files Consolidation
========================================

This directory contains a consolidated text file with key source code from the Terra R package.

File: all_src_files.txt
----------------------
This file contains the following key source files from the Terra package:

1. spatRaster.cpp - Core raster functionality including the summary methods
2. spatRaster.h - Header file for the SpatRaster class
3. RcppModule.cpp - Rcpp module definitions that expose C++ classes to R
4. raster_stats.cpp - Statistical functions for raster data
5. spatBase.cpp - Base functionality for spatial objects
6. spatBase.h - Header file for base spatial classes
7. math_utils.cpp - Mathematical utilities and statistical functions
8. math_utils.h - Header file for mathematical utilities
9. arith.cpp - Arithmetic operations
10. NA.h - Missing value handling utilities

Each file is clearly separated with a header indicating the file name.

The purpose of this consolidation is to help understand how Terra implements
the x@pntr$summary(fun, na.rm, opt) functionality, which was the original
request. The key files show:

- How the summary methods are implemented in C++
- How the methods are exposed to R through Rcpp modules
- How different statistical functions are registered and called by name
- How NA values are handled during computations
- How the data is processed in blocks for efficiency