# How to build fuser project from source.

1. Install PyTorch with CUDA support (either build from source or install via pip wheel);
2. Clone Fuser code to your local machine `git clone --recursive https://github.com/NVIDIA/Fuser.git`;
3. Install required pip modules: `pip install -r requirements.txt`;
5. Build NvFuser with `pip install -v --no-build-isolation python`;

# Details
* Use `-e` or `--editable` flag for editable install
* Use environment flags starting with `NVFUSER_BUILD_` to configure `pip install`. See [Comprehensive List of NVFUSER_BUILD environment variables](https://github.com/NVIDIA/Fuser/blob/93fa96a6313f7f6871acd5cf20e0a875ca88989e/python/setup.py#L13-L64).

# Pip wheel build and usage

After finish standalone build step 1-5 above, you can run `python setup.py bdist_wheel` to build a pip wheel. Which can be distributed and used on top of a pip installed pytorch wheel pacakge.
A few notes:
* _**Build against upstream pip package**_ - if you need to work with upstream distributed pytorch https://pytorch.org/, you need to make sure that you nvfuser is built against a pytorch library with the same CXX ABI flag, otherwise, you are going to see undefined symbols. The safest bet is just build against upstream pip package directly!
* _**Specify additional pip packages**_ - currently upstream pytorch pip package can run on system with no cuda installation, there's some complicated story on how we link against libnvrtc. Long story short, you need to specify the _**proper**_ nvrtc as required pacakge. This can be done via specify `-install_requires=...` in the setup.py script. i.e. `python setup.py bdist_wheel --no-test --no-benchmark -install_requires=nvidia-cuda-nvrtc-cu12` (note that I'm also skipping test & benchmark during the build since those are not packaged by pip wheel neither).
* _**Patch nvfuser binary for pip installation**_ - after nvfuser pip package is installed on your local machine, we need to swap nvfuser library targets with what upstream pytorch ships. Simply running `patch-nvfuser` (which is defined as a wheel entry_point) would be enough