# Developer guide

## Build nvfuser

```shell
# Optionally, fetch a remote branch
$ git fetch origin <BRANCH_NAME>
$ git switch <BRANCH_NAME>

$ pip install -e .
```

See https://github.com/NVIDIA/Fuser/wiki/Building-fuser-project for a more
detailed guide.

## Test nvfuser

```shell
$ bin/nvfuser_tests [--gtest_filter=<FILTER_REGEX>]
```

## Benchmark nvfuser

```shell
$ bin/nvfuser_bench [--benchmark_filter=<FILTER_REGEX>]
```

It includes non-nvFuser based benchmarks. To run only the nvFuser-based benchmarks:

```shell
$ bin/nvfuser_bench --benchmark_filter=NvFuserScheduler
```

Often, you'd like to measure the performance impact of a change.

```shell
$ git checkout <BASE_BRANCH>
$ pip install -e .
$ bin/nvfuser_benchmark --benchmark_format=json --benchmark_out=base.json --benchmark_filter=NvFuserScheduler --benchmark_min_time=0.01

$ git checkout <COMPARE_BRANCH>
$ pip install -e .
$ bin/nvfuser_benchmark --benchmark_format=json --benchmark_out=compare.json --benchmark_filter=NvFuserScheduler --benchmark_min_time=0.01

$ third_party/benchmark/tools/compare.py benchmarks base.json compare.json
```

nvFuser has thousands of microbenchmarks and it's hard to show them in one screen. You can use `tools/summarize_benchmark_comparison.py` to summarize the time changes.

```shell
$ third_party/benchmark/tools/compare.py -d comparison.json benchmarks base.json compare.json

$ python tools/summarize_benchmark_comparison.py comparison.json comparison.png
Top 5 improvements:
  Benchmark NvFuserScheduler_LayerNorm_fp16___GRAPH/NvFuserScheduler_LayerNorm_fp16/16/2097152/manual_time changed from 235.70649740466797 seconds 173.04190461790853 (0.73x)
  Benchmark NvFuserScheduler_LayerNorm_fp16___GRAPH/NvFuserScheduler_LayerNorm_fp16/8/2097152/manual_time changed from 138.39395947220675 seconds 102.51789488799382 (0.74x)
  Benchmark NvFuserScheduler_Broadcast_Outer_fp16___GRAPH/NvFuserScheduler_Broadcast_Outer_fp16/8/2097152/manual_time changed from 66.96629544563652 seconds 50.55804438076262 (0.75x)
  Benchmark NvFuserScheduler_Broadcast_Outer_fp16___GRAPH/NvFuserScheduler_Broadcast_Outer_fp16/16/2097152/manual_time changed from 115.90680760401582 seconds 91.29062974831477 (0.79x)
  Benchmark NvFuserScheduler_LayerNorm_LargeHiddenSize_fp32___GRAPH/NvFuserScheduler_LayerNorm_LargeHiddenSize_fp32/8192/34816/manual_time changed from 1788.1167894834052 seconds 1567.6858208396222 (0.88x)

Top 5 regressions:
  Benchmark NvFuserScheduler_Reduction_Outer_fp32___GRAPH/NvFuserScheduler_Reduction_Outer_fp32/1024/8/manual_time changed from 9.868966872637673 seconds 10.735423786849232 (1.09x)
  Benchmark NvFuserScheduler_Broadcast_Outer_fp16___GRAPH/NvFuserScheduler_Broadcast_Outer_fp16/1/320/manual_time changed from 5.658855892095212 seconds 6.134677312527026 (1.08x)
  Benchmark NvFuserScheduler_Reduction_Inner_fp16___GRAPH/NvFuserScheduler_Reduction_Inner_fp16/8/320/manual_time changed from 6.313002350175524 seconds 6.8305892441798015 (1.08x)
  Benchmark NvFuserScheduler_Reduction_Outer_fp16___GRAPH/NvFuserScheduler_Reduction_Outer_fp16/2/4096/manual_time changed from 6.264241068695716 seconds 6.77447848660655 (1.08x)
  Benchmark NvFuserScheduler_BatchNorm_nhwc_fp16___GRAPH/NvFuserScheduler_BatchNorm_nhwc_fp16/2/8/2/manual_time changed from 7.216345496261045 seconds 7.765639299028032 (1.08x)

Saved the histogram of time changes to /home/me/workspace/ca_cs_root_comparison.png.

$ open comparison.png
```

![comparison.png](https://github.com/NVIDIA/Fuser/assets/2772612/e63d0aed-54c3-4e2a-95dc-7852c5f0af06)

## Debug nvFuser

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

```shell
$ python setup.py develop --debug
$ gdb --args bin/nvfuser_tests --gtest_filter=<FILTER>
(gdb) catch throw
(gdb) r
```

### asan

```shell
$ python setup.py develop --build-with-asan
# The ASAN_OPTIONS is needed to work around https://github.com/google/sanitizers/issues/629.
$ ASAN_OPTIONS=protect_shadow_gap=0 <CMD>
```

### Profile heap

```shell
# Install tcmalloc and some other tools. 
$ sudo apt install google-perftools

# For me, tcmalloc was installed at /usr/lib/x86_64-linux-gnu/libtcmalloc.so.4
$ LD_PRELOAD=<path to libtcmalloc.so> HEAPPROFILE=/tmp/<NAME> <CMD>
```

The above command should print out "Starting tracking the heap" at the beginning. During or at the end of the program execution, you should be able to see something like "Dumping heap profile to /tmp/<NAME>.<NUMBER>.heap". These are the dumped heap profiles to be examined by `pprof`. 

```shell
$ sudo apt install golang
$ go install github.com/google/pprof@latest
$ $HOME/go/bin/pprof -dot -output /tmp/<NAME>.dot /tmp/<NAME>.<NUMBER>.heap
$ dot -Tpng /tmp/<NAME>.dot -o /tmp/<NAME>.png
```
