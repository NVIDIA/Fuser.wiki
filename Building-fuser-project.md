How to build fuser project.

Currently we build nvfuser as part of pytorch's subdirectory (submodule). You want to:
1. clone pytorch code base to your local machine. https://github.com/pytorch/pytorch (we do nightly build against pytorch upstream. `viable/strict` branch is recommended for stable CI.)
2. clone fuser code base to your local machine. https://github.com/NVIDIA/Fuser (default to `main`, which is our development branch)
3. Build pytorch from the `[PATH_TO_PYTORCH]`, with one environment variable `export NVFUSER_SOURCE_DIR=[PATH_TO_FUSER]` to use the latest fuser code base, replacing the submodule fuser code that's shipped with pytorch under `[PATH_TO_PYTORCH]/third_party/nvfuser`.