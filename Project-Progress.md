c2go is still a very young project and there is a lot of work to be done. This page aims to provide an overview of what is supported and what isn't.

# Header Files

Any standard C header file that is not directly listed below is not supported. This does not mean that it won't work (since they all get preprocessed down) but it pretty much means you can't rely on it working right now.

## assert.h

This header file is fully supported.

It's important to note that `assert.h` only provides the `assert` macro. Since it is a macro and is expanded to include the the original details of the assertion failure, so you will see the file path and line numbers of the C file, not the Go file.

## ctypes.h

All of the functions for `ctype.h` are supported.

## math.h

All of the C99 functions are supported, you can find a [list of them here](https://github.com/elliotchance/c2go/tree/master/tests/math).

There are functions provided in newer versions of C, see [this complete list](http://www.cplusplus.com/reference/cmath/).

## stdio.h

Only `printf()` and `scanf()` are supported right now.

# C Language

The following general languages features are not supported:

* Function pointers.
* `union`s.