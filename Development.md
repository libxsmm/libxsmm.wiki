# Development

[![Build Status](https://travis-ci.org/hfp/libxsmm.svg?branch=release)](https://travis-ci.org/hfp/libxsmm)
[![Build Status](https://travis-ci.org/hfp/libxsmm.svg?branch=master)](https://travis-ci.org/hfp/libxsmm)
[![Code Health](https://landscape.io/github/hfp/libxsmm/master/landscape.svg?style=flat)](https://landscape.io/github/hfp/libxsmm/master)
[![coverage](https://codecov.io/github/hfp/libxsmm/coverage.svg?branch=master)](https://codecov.io/github/hfp/libxsmm?branch=master)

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