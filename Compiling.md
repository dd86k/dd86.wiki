Compiling DD-DOS requires a D compiler. At the moment, DMD, LDC, and GDC are supported. It is recommended to use DUB, D's official package manager, since build options have been defined in dub.sdl, the project's build options file.

To build a debug build: `dub build`

To build a release build with a compiler of your choice: `dub build -b release --compiler=ldc`

# Debug builds

Debug builds adds extra, hard-coded debugging information, which can be messy while using a TUI program.

# Testing

Using `dub test` will compile and run all tests in `tests/`.

# Benchmarking

Using `dub test -b bench` will compile and run benchmarks defined in `bench/`.

Currently, only `MemString` is benchmarked.