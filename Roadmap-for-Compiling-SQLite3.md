The ultimate milestone for the c2go project is to be able to compile and run SQLite3 without modification. This is certainly no small task. This page outlines the steps going forward that would need to happen.

1. **COMPLETED:** Have c2go produce an output file with `sqlite3.c` on Mac. Basically prove that c2go can parse the source code without panicking for any reason. Once this is done it should be added to the build process.
2. Have c2go produce an output file with `sqlite3.c` on linux (including all clang versions supported). This should also be added to the build process.
3. All generated files should not contain raw syntax errors. That is, making sure the Go AST is valid, even if the logic is wrong or incomplete.
4. All generated files should now have assertions activated and their equivalent Go produced.
5. Being able to successfully compile `sqlite3.go` (without any errors).
6. Being able to run the SQLite3 test suite (I believe this is a bunch of TCL tests).
7. Having all tests pass in the test suite.