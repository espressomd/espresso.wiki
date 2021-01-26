This page assumes that you have set up a working build environment for ESPResSo.
Instructions can be found in the [Installation](http://espressomd.org/html/doc/installation.html)
section of the User Guide.

The following sections will explain how to set up a development environment for ESPResSo.
If you encounter any issue, please refer to the [Installation FAQ](https://github.com/espressomd/espresso/wiki/Installation-FAQ)

# Build system tooling

You will need a recent version of CMake to compile the code. If your version of
CMake is too old, you can install a newer one with the `pip` package manager:
```bash
pip3 install --user 'cmake==3.17'
```

The build time can be reduced by using [ccache](https://ccache.samba.org/).
This can be enabled by the CMake option `WITH_CCACHE`, e.g.
```bash
cmake -DWITH_CCACHE=ON .
```
in the build directory. This requires the ccache binary to be available.

The build system integrates well with Clang tools:

* [clang-tidy](https://clang.llvm.org/extra/clang-tidy/)
  ```sh
  cmake .. -DWITH_CLANG_TIDY=ON
  ```
* [include-what-you-use](https://include-what-you-use.org/)
  ```sh
  cmake .. -DCMAKE_CXX_INCLUDE_WHAT_YOU_USE="iwyu;-Xiwyu;--no_fwd_decls;-Xiwyu;--max_line_length=120;-Xiwyu;--keep=config.hpp"
  ```
* [scan-build](https://clang-analyzer.llvm.org/scan-build.html)
  ```sh
  scan-build cmake .. -DCMAKE_BUILD_TYPE=Debug -DWITH_CUDA=OFF -DWITH_PYTHON=OFF
  scan-build -k -o static-analysis/ make -j$(nproc)
  scan-build -k -o static-analysis/ make -j$(nproc) check_unit_tests
  ```

# Python packages

Make sure all dependencies listed in [requirements.txt](https://github.com/espressomd/espresso/blob/python/requirements.txt)
are installed on your machine. This can be achieved with the following command:
```bash
pip3 install --user -r requirements.txt
```

The `pip` package manager will always install the newest version of a package, unless
a version that meets the requirements is found. You can pin a package version like so:
```bash
pip3 install --user 'scipy==1.6.0'
```

Some of these dependencies will install binaries, e.g. sphinx, and jupyter and autopep.
These binaries need to be accessible in your terminal. This is achieved by setting the
`$PATH` environment variable. This variable can be set automatically by editing your
`~/.bashrc` and adding the following line:
```sh
export PATH="${HOME}/.local/bin/:${HOME}/bin${PATH:+:${PATH}}"
```
This shell command adds `~/.local/bin:` in front of the `$PATH` variable.
If the variable was an empty string, it will set it to `~/.local/bin`. The
colon symbol acts as a separator between paths.

# Docker

You can reproduce the build environment used in our CI pipeline using Docker. The Docker
images are available on GitHub and DockerHub. The image SHAs and environment variables are
found in  [`.gitlab-ci.yml`](https://github.com/espressomd/espresso/blob/python/.gitlab-ci.yml).
Here is how to pull an image locally and run the `maxset` CI job on Ubuntu 20.04:
```bash
docker run --user espresso docker.pkg.github.com/espressomd/docker/ubuntu-20.04:1c6cfb03f7cedf008cf0d288fe460303627fc217 bash
git clone --depth=1 --recursive -b python https://github.com/espressomd/espresso.git
cd espresso
export with_ccache=true build_procs=$(nproc) check_procs=$(nproc)
export CC=gcc-9 CXX=g++-9 with_cuda=false myconfig=maxset with_coverage=false
export with_scafacos=true with_stokesian_dynamics=true
bash maintainer/CI/build_cmake.sh
```