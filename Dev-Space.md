## Testing

Using `dub test` will compile and run all tests defined in `tests/`, which includes
- dd-dos.d -- DD-DOS unittests
- Interpreter.d -- Interpreter unittests
- Utilities.d -- Utilities unittests

## Benchmarking

Using `dub test -b bench` will compile and run benchmarks defined in bench/, which includes
- Benchmark.d -- Utilities benchmark

Currently, only `MemString` is benchmarked.