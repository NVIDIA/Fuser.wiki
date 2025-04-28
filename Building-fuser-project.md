# How to Build Fuser project from source.

1. Install PyTorch with CUDA support (either build from source or install via pip wheel);
2. Clone Fuser code to your local machine `git clone --recursive https://github.com/NVIDIA/Fuser.git`;
3. Install required pip modules: `pip install -r requirements.txt`;
4. Build NvFuser with `pip install -v --no-build-isolation python`;

## Details
* Use `-e` or `--editable` flag for editable install
* Use environment flags starting with `NVFUSER_BUILD_` to configure `pip install`. See [Comprehensive List of NVFUSER_BUILD environment variables](https://github.com/NVIDIA/Fuser/blob/93fa96a6313f7f6871acd5cf20e0a875ca88989e/python/setup.py#L13-L64).

# Pip wheel build and usage

Here are the steps to create pip wheel that can be distributed and used on top of a pip installed pytorch wheel package:
```bash
# Repeat steps 1-3 from building Fuser from source.
# Specify NVRTC for pip wheel
export NVFUSER_BUILD_INSTALL_REQUIRES="nvidia-cuda-nvrtc-cu12,nvidia-nvtx-cu12"; \
# Skip building tests
export NVFUSER_BUILD_NO_TEST=1; \
# Skip building benchmarks
export NVFUSER_BUILD_NO_BENCHMARK=1; \
# Build pip wheel
python -m build --wheel --outdir dist --no-isolation ./python; \
```

## Details:
* _**Build against upstream pip package**_ - if you need to work with upstream distributed pytorch https://pytorch.org/, you need to make sure that you nvfuser is built against a pytorch library with the same CXX ABI flag, otherwise, you are going to see undefined symbols. The safest bet is just build against upstream pip package directly!
* _**Specify additional pip packages**_ - Currently, upstream pytorch pip package can run on system with no cuda installation. NvFuser links against `libnvrtc`. You need to specify the _**proper**_ nvrtc as required package. This can be done via specify `NVFUSER_BUILD_INSTALL_REQUIRES=...` environment variable.