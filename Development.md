### General Information

**Branches**
* Master: unreleased features and development (unstable)
* Release: selected changes for upcoming release

**Release Checklist**
* Switch to the release branch, and to merge all necessary changes.
* Update `version.txt` (in release branch!) to the upcoming version (e.g., release-1.5.1).
* The offline documentation should be regenerated (PDF).
* The version tag (release branch) matches the version in 'version.txt'.
* The release information is drafted and ready.

**Pedantic Tests**: this is an incomplete list only given by keywords as a reminder
* Exotic: `ILP64=1` with Win32, KNC (`OFFLOAD=1 DBG=1 MNK=23 PEDANTIC=2 STATIC=0` w/ Intel Compiler 2017)
* Environments: Cray (CCE/Cray, CCE/Intel, CCE/GNU), MinGW 64-bit, Cygwin
* Deep static analysis (Coverity)
* ARM cross-compilation

**Debugging CI Failures**
* Rely on a virtualized environment (Vagrant) similar to the Travis-CI environment, and attempt to build, debug, reproduce the failure.
* Download [artifacts](https://www.strongspace.com/shared/k3pfkushey) as built by [Travis-CI](https://travis-ci.org/libxsmm/libxsmm) environment and attempt to debug locally (likely different environment).

### Longer-term Issues

* [Issue #13](https://github.com/libxsmm/libxsmm/issues/13): Remove exit calls and instead propagate errors to the call side
* [Issue #14](https://github.com/libxsmm/libxsmm/issues/14): Remove any calls performing non-private file I/O (incl. console output)
* [Issue #18](https://github.com/libxsmm/libxsmm/issues/18): Support for TransB in the generator backend
* [Issue #19](https://github.com/libxsmm/libxsmm/issues/19): Support for Alpha=-1
* [Issue #20](https://github.com/libxsmm/libxsmm/issues/20): Support for arbitrary values of alpha and beta
* [Issue #21](https://github.com/libxsmm/libxsmm/issues/21): Loop elimination in generated code
* [Issue #71](https://github.com/libxsmm/libxsmm/issues/71): Make LIBXSMM available for Microsoft Windows OS
* [Issue #72](https://github.com/libxsmm/libxsmm/issues/72): Share code registry across MPI processes
* [Issue #85](https://github.com/libxsmm/libxsmm/issues/85): Support the CBLAS interface
* [Issue #92](https://github.com/libxsmm/libxsmm/issues/92): Deprecating libxsmm_prefetch_type
* [Issue #153](https://github.com/libxsmm/libxsmm/issues/153): libxsmm_gemm with trans arguments "T", "T"