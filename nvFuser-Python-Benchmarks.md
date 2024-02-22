The python benchmarks use `pytest-benchmark` and `torch.profiler`. Most of the CPP benchmarks have been ported to Python. The key differences as compared to the CPP interface are:
1. Validation: Python benchmarks validate the nvFuser output against torch output to verify correctness.
2. PyTorch baselines (`torch.compile` and `eager`): Python benchmarks support benchmarking other executors such as `torch.compile` and `eager`.
3. Python benchmarks use CUPTI (through `torch.profiler`) for accurate and low-overhead kernel measurements.

## Adding a benchmark
To benchmark any target function, use `run_benchmark` (`python_benchmarks/core.py`):

`run_benchmark(benchmark, target_function, function_inputs, rounds=10, warmup_rounds=1)`

**Arguments:**
* benchmark: pytest-benchmark fixture passed to every function intended to be run as a benchmark by pytest.
* target_function: Function to benchmark
* function_inputs: List of inputs to the target_function
* rounds: Number of rounds the target_function is run (Default = 10).
* warmup_rounds: Number of warmup rounds the target_function is run before benchmarking (Default = 1).

Example:
```
# Parametrize over any number of arguments (e.g., input sizes, dtypes)
@pytest.mark.parametrize("param1", ...)
@pytest.mark.parametrize("param2", ...)
def test_example_benchmark(````
    benchmark, param1, param2, ...
):
   # Setup function inputs
   run_benchmark(benchmark, target_function, function_inputs)
```
The benchmark name should start with `test_` to be automatically discovered by `pytest`.


## Executing benchmarks
* Running a benchmark file: `pytest [options] <benchmark-file>`.

* Running the complete benchmark suite: `pytest [options] python_benchmarks/`

* Sharding: Pytest is memory-intensive resulting in CPU OOMs when running a large number of tests. Sharding is recommended when running the complete benchmarking suite. We use `pytest-shard` in our CI. To execute a specific shard with `n` total shards: 

    `pytest --shard-id=i --num-shards=n [options]` where `i = {0..n-1}`.

### Some useful options for running benchmarks:

**Pytest/Pytest-benchmark options:**

* Filtering benchmarks:  `-k <filter>`
* Saving benchmarks: `--benchmark-save=NAME`, `--benchmark-autosave`, `--benchmark-json=PATH`
* Debugging: `--benchmark-verbose`.

**Custom command-line options:**

* Disable output validation: `--disable-validation` Skips the output validation in the nvFuser benchmarks.
* Disable benchmarking: `--disable-benchmarking` Skips the nvFuser benchmarking, useful for only testing correctness of fusion definitions without benchmarking the fusions.
* Run eager mode benchmarks: `--benchmark-eager`
* Run torch.compile mode benchmarks: `--benchmark-torchcompile`

### Resources:
1. Pytest: https://pytest-benchmark.readthedocs.io/en/latest/
2. Pytest-benchmarks: https://pytest-benchmark.readthedocs.io/en/latest/index.html
3. Pytest-shard: https://pypi.org/project/pytest-shard/