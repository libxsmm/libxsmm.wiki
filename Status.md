The status (as shown below) is auto-updated for every commit of LIBXSMM. The Travis CI test set covers a broad range and most facilities of LIBXSMM, and it runs on the Travis cloud infrastructure (typically on hardware with fairly older capabilities) as well as on dedicated hardware (up to AVX-512 capable systems). The DNN-tests are using the [DNN code samples](https://github.com/hfp/libxsmm/tree/master/samples/dnn) and the tests are covering the full range of supported hardware (including the fallback code-paths).

Name | Status | Release | Master
-----|--------|---------|-------
Intel 2014 | [![Build status](https://badge.buildkite.com/50789cf8d9579541e5ab5882a99a765ee3590dc966ecf3eccc.svg)](https://buildkite.com/intel/intel-2014) | &#10004; | &#10004;
Intel 201x | [![Build status](https://badge.buildkite.com/92cef709f74713e293f30cc9fc16eb31ac6e51a96dd7cd0afe.svg)](https://buildkite.com/intel/intel-201x) | &#10004; | &#10008;
Intel 2018 | [![Build status](https://badge.buildkite.com/63b5dc4095f460f1c011ae782f8e67ec0b8a6a9732d8abe3c7.svg)](https://buildkite.com/intel/intel-2018) | &#10004; | &#10004;
Clang older | [![Build status](https://badge.buildkite.com/9049e809bc25ec244525a66daf085492dc9b13bdd457e1f727.svg)](https://buildkite.com/intel/clang-older) | &#10004; | &#10004;
Clang current | [![Build status](https://badge.buildkite.com/36dc4a118e5d2b9d0f6f019237cfa3a027c07fbbbaae6e9fec.svg)](https://buildkite.com/intel/clang-current) | &#10004; | &#10004;
Clang new | [![Build status](https://badge.buildkite.com/dafe7b363a2e66f7d5c9087f074f3eceb69b9aae4278202fd7.svg)](https://buildkite.com/intel/clang-new) | &#10004; | &#10008;
GCC 4.x | [![Build status](https://badge.buildkite.com/5c3fd242c27b364186eef1343f3d2229d6267f2e23cfc95902.svg)](https://buildkite.com/intel/gcc-4-dot-x) | &#10004; | &#10004;
GCC 5.x | [![Build status](https://badge.buildkite.com/416f6c1e57c061a355dcbadb7553dc1ead225c22ce4081231f.svg)](https://buildkite.com/intel/gcc-5-dot-x) | &#10004; | &#10008;
GCC 6.x | [![Build status](https://badge.buildkite.com/3763eac2100de77bc6b2cc983745a602835fc2a3efbd482827.svg)](https://buildkite.com/intel/gcc-6-dot-x) | &#10004; | &#10008;
GCC 7.x | [![Build status](https://badge.buildkite.com/2e962d4cfc7ddb10a6cd6c27b0d8033edf179a799e156cb363.svg)](https://buildkite.com/intel/gcc-7-dot-x) | &#10004; | &#10004;
Travis CI | [![Build status](https://travis-ci.org/hfp/libxsmm.svg?branch=master)](https://travis-ci.org/hfp/libxsmm) | &#10004; | &#10004;

Name | Status | Release | Master
-----|--------|---------|-------
DNN-0 | [![Build status](https://badge.buildkite.com/3cd19f744b0e8a9ef3d4c53e0b2cfeecb14efa924e03f54089.svg)](https://buildkite.com/intel/dnn-0) | &#10004; | &#10004;
DNN-1 | [![Build status](https://badge.buildkite.com/a0152fef01d7e96ed81498b99c9ea89c547d0bfe3571bee8eb.svg)](https://buildkite.com/intel/dnn-1) | &#10004; | &#10004;
DNN-2 | [![Build status](https://badge.buildkite.com/97f0c5c9fd79325bd303771da3f42adc4dadf227e44928947f.svg)](https://buildkite.com/intel/dnn-2) | &#10004; | &#10004;
DNN-3 | [![Build status](https://badge.buildkite.com/fbddd79db33e5689d61934e32563cf43fbc8cb6a2b8300f20a.svg)](https://buildkite.com/intel/dnn-3) | &#10004; | &#10004;
DNN-4 | [![Build status](https://badge.buildkite.com/df3e511c9ef0271f73d887da79126e48de0d9c121eaee64955.svg)](https://buildkite.com/intel/dnn-4) | &#10004; | &#10004;

[![coverage](https://codecov.io/github/hfp/libxsmm/coverage.svg?branch=master)](https://codecov.io/github/hfp/libxsmm?branch=master)