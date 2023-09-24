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
$ bin/nvfuser_tests [--gtest_filter=<FILTER_REGEX>]
```

## Benchmark nvfuser

```
$ bin/nvfuser_bench [--benchmark_filter=<FILTER_REGEX>]
```

It includes non-nvFuser based benchmarks. To run only the nvFuser-based benchmarks:

```
$ bin/nvfuser_bench --benchmark_filter=NvFuserScheduler
```

Often, you'd like to measure the performance impact of a change.

```
$ git checkout <BASE_BRANCH>
$ pip install -e .
$ bin/nvfuser_benchmark --benchmark_format=json --benchmark_out=base.json --benchmark_filter=NvFuserScheduler --benchmark_min_time=0.01

$ git checkout <COMPARE_BRANCH>
$ pip install -e .
$ bin/nvfuser_benchmark --benchmark_format=json --benchmark_out=compare.json --benchmark_filter=NvFuserScheduler --benchmark_min_time=0.01

$ third_party/benchmark/tools/compare.py benchmarks base.json compare.json
```

## Debug nvfuser

### NVFUSER_DUMP

Use the `NVFUSER_DUMP` environment variable to control what intermediate results
to dump and verbose logging. It can be prepended to any command that launches
nvfuser, e.g., `bin/nvfuser_tests`, `bin/nvfuser_bench` and `python3
a_python_script_that_imports_and_runs_nvfuser.py`.
`csrc/options.cpp` lists all dumping options and their meanings.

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

### asan

```
$ python setup.py develop --build-with-asan
# The ASAN_OPTIONS is needed to work around https://github.com/google/sanitizers/issues/629.
$ ASAN_OPTIONS=protect_shadow_gap=0 <CMD>
```

### Profile heap

```
# Install tcmalloc and some other tools. 
$ sudo apt install google-perftools

$ LD_PRELOAD=<path to libtcmalloc.so> HEAPPROFILE=/tmp/<NAME> <CMD>
```

The above command should print out "Starting tracking the heap" at the beginning. During or at the end of the program execution, you should be able to see something like "Dumping heap profile to /tmp/<NAME>.<NUMBER>.heap". These are the dumped heap profiles to be examined by `pprof`. 

```
$ sudo apt install golang
$ $HOME/go/bin/pprof -dot -output /tmp/<NAME>.dot /tmp/<NAME>.<NUMBER>.heap
$ dot -Tpng /tmp/<NAME>.dot -o /tmp/<NAME>.png
```
