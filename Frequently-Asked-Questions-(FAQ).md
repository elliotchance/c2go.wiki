### Why are C strings (`const char*`) treated as `[]byte`, instead of using Go's `string` type?

There are a few reasons:

1. [Strings in Go are immutable](https://stackoverflow.com/questions/8018081/which-types-are-mutable-and-immutable-in-the-google-go-language). In C, strings can (and often are) manipulated directly. This would cause huge issues with the garbage collector as every change would have to create a new string.
2. Since C strings are pointers they are always passed by reference, allowing functions to manipulate them. This would require all strings to be passed by reference and make the output very un-Go-like and error prone.
3. You may also notice that all strings have a NULL byte appended to them. This is to make compatibility of low-level functions more consistent with how they work in C. C strings do not have a defined length and so they have a virtual end at the first NULL character which may or may not be the last character in the dynamically or statically allocated memory block. Unlike Go strings which have a defined length, despite including NULL characters.