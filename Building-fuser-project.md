# How to build fuser project from source.

## Option 1 - build nvfuser as part of pytorch's subdirectory (submodule):
1. clone pytorch code base to your local machine. https://github.com/pytorch/pytorch (we do nightly build against pytorch upstream. `viable/strict` branch is recommended for stable CI.)
2. clone fuser code base to your local machine. https://github.com/NVIDIA/Fuser (default to `main`, which is our development branch)
3. Build pytorch from the `[PATH_TO_PYTORCH]`, with one environment variable `export NVFUSER_SOURCE_DIR=[PATH_TO_FUSER]` to use the latest fuser code base, replacing the submodule fuser code that's shipped with pytorch under `[PATH_TO_PYTORCH]/third_party/nvfuser`.

## Option 2 - build nvfuser separately from PyTorch (Pending PR: [#59](https://github.com/NVIDIA/Fuser/pull/59)):
1. Install pytorch (either from source or via pip wheel, Note that whl package currently have some packaging issue [pytorch_issue](https://github.com/pytorch/pytorch/pull/97404));
2. clone fuser code to your local machine `https://github.com/NVIDIA/Fuser`;
3. Update nvfuser submodule: `git submodule sync --recursive; git submodule update --init --recursive`;
4. Install required pip modules: `pip install -r requirements.txt`;
5. Build nvfuser with `python setup.py develop`;