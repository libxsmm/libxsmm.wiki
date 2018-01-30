### MinGW

It is certainly easier to use MinGW as hosted by the Cygwin environment. Cygwin (non-MinGW) works "normally", and no fix-up is needed.

```bash
make EFLAGS=-fno-asynchronous-unwind-tables \
  CXX=x86_64-w64-mingw32-g++ \
  CC=x86_64-w64-mingw32-gcc \
  FC=x86_64-w64-mingw32-gfortran
```

In addition, `BLAS=0` may be supplied (since Cygwin does not seem to provide BLAS-bits for the MinGW part). However, this may be different for "native" MinGW or can be fixed by supplying BLAS somehow else.

### PGI

```bash
make \
  CXX=/opt/pgi/linux86-64/17.10/bin/pgc++ \
  CC=/opt/pgi/linux86-64/17.10/bin/pgcc \
  FC=/opt/pgi/linux86-64/17.10/bin/pgf95 \
  THREADS=0
```
