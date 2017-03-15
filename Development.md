### General Information

**Branches**
* Master: unreleased features and development (unstable)
* Release: selected changes for upcoming release

**Release Checklist**
* Switch to the release branch, and to merge all necessary changes.
* Update `version.txt` (in release branch!) to the upcoming version (e.g., release-1.5.1).
* The offline documentation should be regenerated (PDF).
* The [homepage](http://hfp.github.io/libxsmm/) should be regenerated as well (can be postponed).
* The version tag (release branch) matches the version in 'version.txt'.
* The release information is drafted and ready.

**Debugging CI Failures**
* Rely on a virtualized environment (Vagrant) similar to the Travis-CI environment, and attempt to build, debug, reproduce the failure.
* Download [artifacts](https://www.strongspace.com/shared/k3pfkushey) as built by [Travis-CI](https://travis-ci.org/hfp/libxsmm) environment and attempt to debug locally (likely different environment).

### Longer-term Issues

* Issue #13: Remove exit calls and instead propagate errors to the call side
* Issue #14: Remove any calls performing non-private file I/O (incl. console output)
* Issue #18: Support for TransB in the generator backend
* Issue #19: Support for Alpha=-1
* Issue #20: Support for arbitrary values of alpha and beta
* Issue #21: Loop elimination in generated code
* Issue #25: Implement streaming stores
* Issue #71: Make LIBXSMM available for Microsoft Windows OS
* Issue #72: Share code registry across MPI processes
* Issue #85: Support the CBLAS interface
* Issue #153: libxsmm_gemm with trans arguments "T", "T"