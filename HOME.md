# Welcome to the LIBXSMM Wiki!

We are collecting various kinds of information in the Wiki. These pages can be used whenever a piece of information is not (yet) ready for the end-user documentation, or if it is targeting a different audience (contributors). The Wiki can document the development process and to keep best practices in mind.
***
[![Build Status](https://travis-ci.org/hfp/libxsmm.svg?branch=release)](https://travis-ci.org/hfp/libxsmm)
[![Build Status](https://travis-ci.org/hfp/libxsmm.svg?branch=master)](https://travis-ci.org/hfp/libxsmm)
[![coverage](https://codecov.io/github/hfp/libxsmm/coverage.svg?branch=master)](https://codecov.io/github/hfp/libxsmm?branch=master)

**Branches**
* Master: unreleased features and development (unstable)
* Release: selected changes for upcoming release

**Release Checklist**
* Make sure to switch to the release branch and to merge all necessary changes from master branch (and later merge adjustments for the release back into the master).
* The last commit before release should update `version.txt` to the upcoming version (e.g., release-1.5.1).
* The download-URL in README.md should be updated, and the documentation should be regenerated. The [homepage](http://hfp.github.io/libxsmm/) should be regenerated as well (can be done later).
* The release information is drafted, and the version tag (release branch) matches the version in 'version.txt'.

**Debugging CI Failures**
* Rely on a virtualized environment (Vagrant) similar to the Travis-CI environment, and attempt to build, debug, reproduce the failure.
* Download [artifacts](https://www.strongspace.com/shared/k3pfkushey) as built by [Travis-CI](https://travis-ci.org/hfp/libxsmm) environment and attempt to debug locally (likely different environment).