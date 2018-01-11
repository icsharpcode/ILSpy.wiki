In ILSpy we use four different kinds of unit tests:

* Correctness Tests
* Pretty Tests
* IL-Pretty Tests
* Roundtrip Tests

It is important for each language feature to have at least correctness tests. Pretty tests are preferred, because they do test the code output of the decompiler as well, but sometimes it is not possible to create a working pretty test. If that's the case, try to create correctness tests instead. See below for more details.

# Correctness Tests

The test runner is `/ICSharpCode.Decompiler.Tests/CorrectnessTestRunner.cs`. The test cases are located in `/ICSharpCode.Decompiler.Tests/TestCases/Correctness/`. Each test case consists of either a cs or il file. One test consists of the following steps:

* compile/assemble a test case (call the result "executable 1")
* decompile "executable 1" to C# ("decompiled.cs")
* compile decompiled.cs, resulting in "executable 2"
* run both executable and compare their output (exit code, stdout, stderr)

We repeat the steps above with a few different compiler options (/o+ or not; /debug or not).

The tests pass if the code compiles without error and produces the same output.
The tests do not care at all if the resulting code is pretty, or if any high-level constructs like closures were detected.

## Adding New Tests
When adding new tests, please make sure that you only check in the test case in `CorrectnessTestRunner.cs` and the test case files (i.e. source files) in the `TestCases/Correctness` directory. Any executables that are generated in the test run must not be added. Please note further that the executables are compiled to the TestCases directory, so you can open them in ILSpy for debugging and testing purposes more easily.

# Pretty Tests

TODO

# IL-Pretty Tests

TODO

# Roundtrip Tests

TODO