_molecool_ relies on a number of external libraries.  Static linking is used to reduce the requirements on the end user.  Unfortunately, this slows down compiling time.

## Intel MKL
Highly optimized matrix operations, vectorized random number generation, backend for odeint.

## openmp
Almost trivial parallelization.  

## Boost
Mostly for the odeint library.

## spdlog
For logging
