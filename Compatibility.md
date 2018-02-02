### MinGW

It is convenient to use MinGW as hosted by the Cygwin environment. The "native" MinGW environment has not been tested, but it should work similarly. Of course, Cygwin (non-MinGW) also works normally. However, building DLLs (STATIC=0) yields a SEGFAULT in case of MinGW and Cygwin (Binutils).

```bash
make EFLAGS=-fno-asynchronous-unwind-tables \
  CXX=x86_64-w64-mingw32-g++ \
  CC=x86_64-w64-mingw32-gcc \
  FC=x86_64-w64-mingw32-gfortran
```

To run tests, `BLAS=0` may be supplied (since Cygwin does not seem to provide BLAS-bits for the MinGW part). However, this may be different for "native" MinGW, or can be fixed by supplying a BLAS library somehow else.

### BSD

There is no reason for LIBXSMM to not work on BSD since OSX is fully supported and validated (and known to be related to BSD).

```bash
bash
gmake
```
Attempt to run the tests `gmake tests` requires a LAPACK/BLAS installation unless `BLAS=0` is given.

### PGI

The PGI compiler suite is occassionally test. It just works normally:

```bash
make \
  CXX=/opt/pgi/linux86-64/17.10/bin/pgc++ \
  CC=/opt/pgi/linux86-64/17.10/bin/pgcc \
  FC=/opt/pgi/linux86-64/17.10/bin/pgf95
```
