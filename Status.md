The status (as shown below) is auto-updated for every commit of LIBXSMM. The Travis CI test set covers a broad range and most facilities of LIBXSMM, and it runs on the Travis cloud infrastructure (typically on hardware with fairly older capabilities) as well as on dedicated hardware (up to AVX-512 capable systems). The DNN-tests are using the [DNN code samples](https://github.com/hfp/libxsmm/tree/master/samples/deeplearning/cnnlayer) and the tests are covering the full range of supported hardware (including the fallback code-paths).

Name | Status
-----|-------
Deep Learning | [![Build status](https://badge.buildkite.com/0cffdb31ced5ab25ab3973c65d8f9130772d35d5813afb11ac.svg)](https://buildkite.com/intel/deep-learning)
Intel legacy | [![Build status](https://badge.buildkite.com/50789cf8d9579541e5ab5882a99a765ee3590dc966ecf3eccc.svg)](https://buildkite.com/intel/intel-legacy)
Intel current | [![Build status](https://badge.buildkite.com/63b5dc4095f460f1c011ae782f8e67ec0b8a6a9732d8abe3c7.svg)](https://buildkite.com/intel/intel-current)
Intel older | [![Build status](https://badge.buildkite.com/b5c452523ea223bb6e1693e8ee8f334b6dcae9b3104124f4ab.svg)](https://buildkite.com/intel/intel-new)
Clang older | [![Build status](https://badge.buildkite.com/9049e809bc25ec244525a66daf085492dc9b13bdd457e1f727.svg)](https://buildkite.com/intel/clang-older)
Clang current | [![Build status](https://badge.buildkite.com/dafe7b363a2e66f7d5c9087f074f3eceb69b9aae4278202fd7.svg)](https://buildkite.com/intel/clang-current)
GCC legacy | [![Build status](https://badge.buildkite.com/416f6c1e57c061a355dcbadb7553dc1ead225c22ce4081231f.svg)](https://buildkite.com/intel/gcc-legacy)
GCC older | [![Build status](https://badge.buildkite.com/5c3fd242c27b364186eef1343f3d2229d6267f2e23cfc95902.svg)](https://buildkite.com/intel/gcc-older)
GCC current | [![Build status](https://badge.buildkite.com/2e962d4cfc7ddb10a6cd6c27b0d8033edf179a799e156cb363.svg)](https://buildkite.com/intel/gcc-current)
Travis CI | [![Build status](https://travis-ci.org/hfp/libxsmm.svg?branch=master)](https://travis-ci.org/hfp/libxsmm)

[![coverage](https://codecov.io/github/hfp/libxsmm/coverage.svg?branch=master)](https://codecov.io/github/hfp/libxsmm?branch=master)