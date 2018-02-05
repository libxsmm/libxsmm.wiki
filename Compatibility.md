### Linux

All Linux distributions are meant to be fully supported (please [report](https://github.com/hfp/libxsmm/issues/new) any compatibility issue). A shared library (STATIC=0) necessarily implies some performance hit when accessing thread-local memory (contended multicore execution). The GNU Compiler Collection prior to v4.9 may imply performance hits in some CPUID-dispatched code paths (non-JIT). This can be mitigated by supplying AVX=2, however this limits a broader deployment (Linux distributions, etc.).

### CRAY

The CRAY Compiling Environment (CCE) is supported: the Intel Compiler as well as the GNU Compiler Collections are detected even when invoked per CCE, and the CRAY compiler is supported per generic build flags ("make COMPATIBLE=1"). In any case, the CCE may suppress to build a shared library (`STATIC=0`).

```bash
make CXX=CC CC=cc FC=ftn
```

The compatibility settings imply minor issues when using the CRAY compiler: full control and [customization](http://libxsmm.readthedocs.io/libxsmm_tune/) is not implemented, enabling symbols (`SYM=1`) appears to imply an unoptimized debug/non-release build due to the `-g` flag being present. Some sample codes/benchmarks enable symbols but are meant to not enable debug builds. The LIBXSMM library however is built without symbols by default.

### Windows

#### Microsoft Windows

Microsoft Windows is [supported](https://github.com/hfp/libxsmm/wiki/Q&A#what-operating-systems-are-covered-by-libxsmm-and-what-about-microsoft-windows) using the Microsoft Visual Studio environment (no `make`). It is advised to review the build settings, however the following configurations are available: `debug`, `release`, and release mode with `symbols`. JIT-code generations is enabled but limited to the MM domain (GEMM kernels and matcopy kernels; no transpose kernels). Moreover, GEMM kernels with prefetch signature remain as non-prefetch kernels i.e., prefetch locations are ignored due to the effort of fully supporting the Windows calling convention.

#### Cygwin

Cygwin (non-MinGW) is fully supported. However, building DLLs (STATIC=0) may yield a SEGFAULT (Binutils). Please note, that all limitations of Microsoft Windows apply.

#### MinGW

The "native" MinGW environment has not been tested, but rather the Cygwin-hosted bits of MinGW. Building DLLs (STATIC=0) yields a SEGFAULT similar to Cygwin (Binutils). Please note, that all limitations of Microsoft Windows apply.

```bash
make EFLAGS=-fno-asynchronous-unwind-tables \
  CXX=x86_64-w64-mingw32-g++ \
  CC=x86_64-w64-mingw32-gcc \
  FC=x86_64-w64-mingw32-gfortran
```

To run tests, `BLAS=0` may be supplied (since Cygwin does not seem to provide BLAS-bits for the MinGW part). However, this may be different for "native" MinGW, or can be fixed by supplying a BLAS library somehow else.

### OSX

LIBXSMM for OSX is fully supported (i.e., it qualifies a release). It is the default to rely on Apple's Clang based (platform-)compiler ("gcc"), to use the actual GCC, or to rely on the Intel Compiler for OSX.

### BSD

There is no reason for LIBXSMM to not work on BSD since OSX is fully supported and validated (and known to be related to BSD).

```bash
bash
gmake
```
An attempt to run the [tests](https://github.com/hfp/libxsmm/wiki/Validation) may aks for a LAPACK/BLAS installation (unless `BLAS=0` is given).

### PGI

The PGI compiler suite is occassionally tested, and it just works normally:

```bash
make \
  CXX=/opt/pgi/linux86-64/17.10/bin/pgc++ \
  CC=/opt/pgi/linux86-64/17.10/bin/pgcc \
  FC=/opt/pgi/linux86-64/17.10/bin/pgf95
```
