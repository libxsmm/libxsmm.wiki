Dear Contributor,

this is an agile project, and you are welcome to make suggestions, to improve our implementation, or to refine the interface of LIBXSMM! There are only a few rules and coding standards to follow, and we are asking you to review (and perhaps discuss and refine these rules), but to also adhere with your best effort.

**Coding Standard**
* The library is implemented in C, and more specifically adheres pedantically to the C89 standard. One may check compilation of any contribution using `make PEDANTIC=2`.
* Since the library also supports a header-only use case (mainly aiming for C++ libraries using LIBXSMM), the C code must be also accepted as C++ code. This is currently only weakly exercised (`make test`, and perhaps some sample codes), and may be combined with PEDANTIC=2.
* Sample code may be written in C, C++, Fortran, or any language used by an application represented by the sample code. For example Shell scripts or Python code.
* Regarding Git, this follow any good and usual practices. However, it is expected to make meaningful comments (commit message).

**Supported Compilers**
* Our main compiler suite is based on GNU's Compiler Collection, but complemented by Clang/Clang++. Our Travis CI suite tends to use older GCC/Clang versions, which is our effective minimum requirement. The actual compiler versions are exercised and stated during compilation. Travis CI must pass for any contribution, and should not introduce warnings (Travis log).
* The variety of Intel Compiler version is also needed to be checked with prior to any release of LIBXSMM. It is not necessary to check with Intel Compiler when making a contribution.

**Pedantic Rules**
* Beyond compilation with PEDANTIC=2, there are more "unwritten" rules such as respecting the coding style of a particular component of LIBXSMM. The frontend code (`include/*` and `src/libxsmm*`) somewhat differs in style when compared to the backend code (rest of `src` directory). For instance:
  * The way functions are called or arguments are embraced.
  * The way the signature of a function is laid out.
  * The way control structures and blocks are embraced and indented.
* More rules:
  * Macros should place the hash at column zero, i.e. leftmost.
  * Conditional compilation may look like `#if defined(SYMBOL)` or `#if !defined(SYMBOL)`,  
    except for include guards where `#ifndef` is preferred.
  * Make variables as constant as possible even when everything is C code.
  * Comparisons against a constant value should bring the constant into a leading position.