Objects that need documentation
===============================

Documentation is composite of multiple [elements](elements).  Documentation also will need to have a nested structure for classes so that function documentation and class members can be described by pulling the function documentation.

* functions
  + arguments (not called parameters in R)
    - valid values list
    - acceptable classes
  + return value
  + see also / related functions.
  + what sort of function am I; regular function, class method, S3methods, localized, etc.
* S3 classes
* S4 classes
* Reference Classes
* [R6](http://cran.r-project.org/package=R6) classes
* [`proto`](http://cran.r-project.org/package=proto) classes/objects
* data.frames
  + variables
  + source of data.
* Packages.

## class considerations

Classes have members and methods.
Each member could be considered a variable and documented similar to a `data.frame` variables. 
Methods are special functions that operate in a special scope of the object.  
In this way class documentation, at least for S4, Ref and R6 classes, contain documentation for functions and variables.

