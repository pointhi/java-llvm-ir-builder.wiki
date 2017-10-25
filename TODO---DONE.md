## DONE

* add missing x86_fp80 functions
* add missing arithmetic builtins
* Variable Arguments handling
  * https://blog.nelhage.com/2010/10/amd64-and-va_arg/
* Vector arithmetic
* Casts between variable integers or vector types
* add parameterattributes support

## TODO

* test floating point behaviour of Nan (comparison, arithmetic, conversation)
  * https://stackoverflow.com/questions/1565164/what-is-the-rationale-for-all-comparisons-returning-false-for-ieee754-nan-values
  * http://www.cs.yale.edu/homes/aspnes/pinewiki/C(2f)FloatingPoint.html
  * https://stackoverflow.com/questions/8627331/what-does-ordered-unordered-comparison-mean
  * https://randomascii.wordpress.com/2012/02/25/comparing-floating-point-numbers-2012-edition/
  * https://en.wikipedia.org/wiki/Extended_precision
  * https://docs.oracle.com/cd/E19957-01/806-3568/ncg_math.html
* inline assembly (test arithmetic builtins)
  * https://www.ibm.com/developerworks/aix/library/au-inline_assembly/index.html
  * http://home.agh.edu.pl/~amrozek/x87.pdf