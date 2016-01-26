# Welcome to the LIBXSMM Wiki!

We are simply collecting various kinds of information in the Wiki. The Wiki can be use whenever the piece of information is not (yet) ready or never intended to end up in the end-user documentation. The Wiki can be also used to document internal development process, or to keep best practices in mind.
***

**Release Checklist**
* Last commit before release should update `version.txt` to anticipated version (e.g., master-1.2)
* Release information is drafted, and intended version tag matches 'version.txt' (last commit)

**Debugging CI Failures**
* Rely on a virtualized environment (Vagrant) similar to the Travis-CI environment, and attempt to build, debug, reproduce the failure.
* Download [artifacts](https://www.strongspace.com/shared/k3pfkushey) as built by [Travis-CI](https://travis-ci.org/hfp/libxsmm) environment and attempt to debug locally (likely different environment).