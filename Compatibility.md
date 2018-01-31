### MinGW

It is certainly easier to use MinGW as hosted by the Cygwin environment. Cygwin (non-MinGW) works "normally", and no fix-up is needed.

```bash
make EFLAGS=-fno-asynchronous-unwind-tables \
  CXX=x86_64-w64-mingw32-g++ \
  CC=x86_64-w64-mingw32-gcc \
  FC=x86_64-w64-mingw32-gfortran
```

In addition, `BLAS=0` may be supplied (since Cygwin does not seem to provide BLAS-bits for the MinGW part). However, this may be different for "native" MinGW, or can be fixed by supplying a BLAS library somehow else.

### PGI

There is apparently no support for GCC's new- or old-style atomics (PGI C Compiler v17.10). On the other hand, LIBXSMM does not support C11 atomics. Instead of disabling foundational synchronization support (`THREADS=0`) for the PGI C-compiler (`pgcc`), or trying to rely on the C++ compiler (`CC=pgc++` appears to carry some atomic support), the current solution is to *not* use atomic instructions. This (dangerous) fall-back has been enabled in LIBXSMM because the PGI C Compiler appears to magically use atomic instructions (likely based on `volatile` variables). In the end, the support for PGI looks normally (at least in terms of `make`):

```bash
make \
  CXX=/opt/pgi/linux86-64/17.10/bin/pgc++ \
  CC=/opt/pgi/linux86-64/17.10/bin/pgcc \
  FC=/opt/pgi/linux86-64/17.10/bin/pgf95
```
