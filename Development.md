[![Build Status](https://travis-ci.org/hfp/libxsmm.svg?branch=release)](https://travis-ci.org/hfp/libxsmm)
[![Build Status](https://travis-ci.org/hfp/libxsmm.svg?branch=master)](https://travis-ci.org/hfp/libxsmm)
[![coverage](https://codecov.io/github/hfp/libxsmm/coverage.svg?branch=master)](https://codecov.io/github/hfp/libxsmm?branch=master)&#160;&#160;&#160;
[![Build status](https://badge.buildkite.com/50789cf8d9579541e5ab5882a99a765ee3590dc966ecf3eccc.svg)](https://buildkite.com/intel/intel-2014)
[![Build status](https://badge.buildkite.com/e6a008d3228ed7eb5b94b59d16e4d8cb5cd67212b00f561000.svg)](https://buildkite.com/intel/intel-2015)
[![Build status](https://badge.buildkite.com/92cef709f74713e293f30cc9fc16eb31ac6e51a96dd7cd0afe.svg)](https://buildkite.com/intel/intel-2016)
[![Build status](https://badge.buildkite.com/63b5dc4095f460f1c011ae782f8e67ec0b8a6a9732d8abe3c7.svg)](https://buildkite.com/intel/intel-2017)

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