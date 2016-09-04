Gotchas:

* C++ static method are converted to instance methods
* C++ functions taking arrays as parameters should declare the type with the pointer operator
`DoubleMatrix(std::size_t rows, std::size_t columns, double* _values`
instead of
`DoubleMatrix(std::size_t rows, std::size_t columns, double[] _values`
* Constructors, functions and method can only be overridden by number of arguments, NOT by arguments type
 `void DoubleMatrix(long rows, long columns, int value);`
as far as the WebIDL glue code generator is concerned, is the same as
`void DoubleMatrix(long rows, long columns, double value);`
and therefore an error will occur during the generation of the glue code.
* Passing and returning arrays is not supported