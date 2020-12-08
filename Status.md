The status (as shown below) is auto-updated for every commit of LIBXSMM. The Travis CI test set covers a broad range and most facilities of LIBXSMM (Travis cloud infrastructure is typically hardware with fairly older capabilities). The Buildkite based tests including Deep Learning tests run on dedicated hardware. The DNN-tests mostly rely on [DNN code samples](https://github.com/hfp/libxsmm/tree/master/samples/deeplearning/cnnlayer). Buildkite tests are covering the full range of supported hardware from latest capabilities down to baseline and fallback code-paths.

Name | Status
-----|-------
Intel | [![Build status](https://badge.buildkite.com/63b5dc4095f460f1c011ae782f8e67ec0b8a6a9732d8abe3c7.svg)](https://buildkite.com/intel/intel)
Clang | [![Build status](https://badge.buildkite.com/dafe7b363a2e66f7d5c9087f074f3eceb69b9aae4278202fd7.svg)](https://buildkite.com/intel/clang)
GCC | [![Build status](https://badge.buildkite.com/2e962d4cfc7ddb10a6cd6c27b0d8033edf179a799e156cb363.svg)](https://buildkite.com/intel/gcc)
Mixed | [![Build status](https://badge.buildkite.com/fad67b2fcad79e07ddfe9141974f360e9eca6223cd89e3593f.svg)](https://buildkite.com/intel/mixed)
Deep Learning | [![Build status](https://badge.buildkite.com/0cffdb31ced5ab25ab3973c65d8f9130772d35d5813afb11ac.svg)](https://buildkite.com/intel/deep-learning)

[![coverage](https://codecov.io/github/hfp/libxsmm/coverage.svg?branch=master)](https://codecov.io/github/hfp/libxsmm?branch=master)