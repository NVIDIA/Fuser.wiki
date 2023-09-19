# Developer guide

## Build nvfuser

```
# Optionally, fetch a remote branch
$ git fetch origin <BRANCH_NAME>
$ git switch <BRANCH_NAME>
$ pip install -e .
```

See https://github.com/NVIDIA/Fuser/wiki/Building-fuser-project for a more
detailed guide.

## Test nvfuser

```
$ bin/nvfuser_tests
```

Optionally, specify which test(s) to run via `--gtest_filter`, e.g.,

```
$ bin/nvfuser_tests --gtest_filter=NVFuserTest.DynamicTransformIssue418_CUDA
```

## Benchmark nvfuser

```
$ bin/nvfuser_bench
```

Often, you'd like to measure the performance impact of a change.

```
$ git checkout <BASE_BRANCH>
$ pip install -e .
$ bin/nvfuser_benchmark --benchmark_format=json --benchmark_out=base.json
$ git checkout <COMPARE_BRANCH>
$ pip install -e .
$ bin/nvfuser_benchmark --benchmark_format=json --benchmark_out=compare.json
$ third_party/benchmark/tools/compare.py benchmarks base.json compare.json
```

## Debug nvfuser

### NVFUSER_DUMP

Use the `NVFUSER_DUMP` environment variable to control what intermediate results
to dump and verbose logging. It can be prepended to any command that launches
nvfuser, e.g., `bin/nvfuser_tests`, `bin/nvfuser_bench` and `python3
a_python_script_that_imports_and_runs_nvfuser.py`.
https://github.com/NVIDIA/Fuser/blob/f978d7758d678e8f711a20791e6d9bc32b17acc6/csrc/options.cpp#L103
lists all dumping options.

Examples:
* `NVFUSER_DUMP=cuda_kernel` prints the generated CUDA kernels.
* `NVFUSER_DUMP=segmenter_logging` prints which scheduler gets used.

### gdb

```
$ python setup.py develop --debug
$ gdb --args bin/nvfuser_tests --gtest_filter=<FILTER>
(gdb) catch throw
(gdb) r
```
