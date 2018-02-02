### Basic Tests

To run basic [tests](http://libxsmm.readthedocs.io/#classic-library-abi):

```bash
make tests
```

Remember: a set of key-value pairs represents a single unique (re-)build (and test):

```bash
make STATIC=0 tests
```

There is actually a whole collections of test targets available (`tests`, `test-cpp`, `test`, `test-nek`). However, it is then better to rely on test-suites.

### Test Suites

It is possible to run tests similar to LIBXSMM's continuous integration tests ([https://travis-ci.org/hfp/libxsmm](https://travis-ci.org/hfp/libxsmm)):

```bash
./.travis.sh
```

The above command runs the entire collection (".travis.sh 0"). However, one test (of currently 11 tests) can be selected by number (1-11):

```bash
./.travis.sh 1
```

The suite itself can be also selected. For example, some DNN tests are described in `.test-dnn.yml`:

```bash
TESTSET=test-dnn ./.travis.sh
```

In general, all key-value pairs valid for LIBXSMM's `make` can be given as part of the environment:

```bash
AVX=3 MIC=0 TESTSET=test-dnn ./.travis.sh
```

Please note, the suite/test itself may be comprised of key-value pairs that take precedence.