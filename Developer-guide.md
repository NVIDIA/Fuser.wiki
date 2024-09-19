# Developer guide

## Build nvfuser

```shell
# Optionally, fetch a remote branch
$ git fetch origin <BRANCH_NAME>
$ git switch <BRANCH_NAME>

# Only needed initially or when submodules are updated. 
$ git submodule update --init --recursive

$ pip install -e .
```

See https://github.com/NVIDIA/Fuser/wiki/Building-fuser-project for a more
detailed guide.

## Test nvfuser

```shell
$ ./manual_ci.sh
```

## Benchmark nvfuser

```shell
$ bin/nvfuser_bench [--benchmark_filter=<FILTER_REGEX>]
```

To run only the nvFuser-based benchmarks:

```shell
$ bin/nvfuser_bench --benchmark_filter=NvFuserScheduler
```

Often, you'd like to measure the performance impact of a change.

```shell
$ python tools/compare_benchmark.py <baseline_branch_or_commit> <contender_branch_or_commit> <out_dir> -- <args to bin/nvfuser_bench, e.g., --benchmark_filter=NvFuserScheduler>
```

This script builds and runs both the baseline and the contender, and compares the two results. It also skips the expensive benchmarking when `<out_dir>` already contains `<baseline_branch_or_commit>.json` or `<contender_branch_or_commit>.json`. Below is an example output. 

```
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

Saved the histogram of time changes to /home/me/workspace/benchmark_test/histogram.png. 

$ open /home/me/workspace/benchmark_test/histogram.png
```

![histogram.png](https://github.com/NVIDIA/Fuser/assets/2772612/e63d0aed-54c3-4e2a-95dc-7852c5f0af06)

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
(gdb) catch throw nvfuser::nvfError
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

### Profile kernels

You can do that with `nvprof` or `ncu`. For example,

```
$ nsys profile <CMD>
$ nsys stats --report cuda_gpu_kern_sum <the .nsys-rep file generated by the above command>
```

```
$ ncu -k <KERNEL_NAME_FILTER> <CMD>
```

Unlike `nvprof`, `ncu` by default tries to stabilize measurement by flushing GPU caches and locking clocks. `ncu -h` for knobs to change that behavior. 

For better UI, you can let `ncu` export profiling results to `.ncu-rep` remotely and open that from the Nsight Compute GUI on your host (e.g. a MacBook). Note that Nsight Compute is a different tool from Nsight Systems. 

```
$ ncu -o <OUTPUT_NAME> <OTHER_OPTIONS> <CMD>
...
==PROF== Report: <OUTPUT_NAME>.ncu-rep
```

When examine nvrtc compiled kernel, it's useful to associate cuda source file with the lowered device code. `-lineinfo` is useful for that as well as the source code.
```
$ NVFUSER_ENABLE=kernel_lineinfo NVFUSER_DUMP=cuda_to_file ncu <CMD>
```