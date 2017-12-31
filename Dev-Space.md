Welcome! This page is dedicated to developers or people who simply wants to build dd-dos.

## Folder structure

| Folder | Build type | Description |
|---|---|---|
| src | executable | Main source |
| tests | unittest | Unit testing |
| bench | bench | Benchmarks |

## Source structure

| File | Description |
|---|---|
| dd-dos.d | OS emulation, interrupts, and internal shell |
| Interpreter.d | Intel 8086/80486 emulator |
| InterpreterUtils.d | Helper functions for the emulator |
| Loader.d | Executable/file loader for dd-dos |
| main.d | Command Line Interface |
| ddcon.d | In-house console/terminal library |
| Utilities.d | Generic utilities |

## Building

Using `dub build` will result in a debugging build.

For a plain build, `dub build -b plain` is fine for the default settings.

For an optimized build, `dub build -b release-nobounds` should be the most optimized.

Official releases SHOULD use `dub build -b release-nobounds --compiler=ldc2`.

## Testing

Using `dub test` will compile and run all tests defined in tests/, which includes
- dd-dos.d -- DD-DOS unittests
- Interpreter.d -- Interpreter unittests
- Utilities.d -- Utilities unittests

## Benchmarking

Using `dub test -b bench` will compile and run benchmarks defined in bench/, which includes
- Benchmark.d -- Utilities benchmark

Currently, only `MemString` is benchmarked.