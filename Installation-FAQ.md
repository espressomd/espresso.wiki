# Installation from sources

Installation instructions for Linux and macOS are available online for the following releases:
- [devel](http://espressomd.org/html/doc/installation.html)
- [4.1.4](http://espressomd.org/html/doc4.1.4/installation.html)
- [4.0.2](http://espressomd.org/html/doc4.0.2/installation.html)

# Installation from packages

The software is available via package managers on:
- Fedora: [espresso](https://src.fedoraproject.org/rpms/espresso)
- CentOS 8: [python3-espresso](https://pkgs.org/search/?q=python3-espresso-)
- OpenSUSE Factory: [python3-espressomd](https://build.opensuse.org/package/show/openSUSE%3AFactory/python3-espressomd)
- Spack for HPC: [py-espresso](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/py-espresso/package.py)

# Containers

Dockerfiles with fully functional build environments can be found for multiple Linux operating systems in [espressomd/docker](https://github.com/espressomd/docker). There is one branch per ESPResSo minor release. The docker images can be downloaded from GitHub ([espressomd/packages](https://github.com/orgs/espressomd/packages?repo_name=docker)) or DockerHub ([espressomd](https://hub.docker.com/u/espressomd)).

# Troubleshooting

## CMake version is too old

Ubuntu 18.04 ships CMake 3.10, which is no longer supported. You can install a more recent version with:
```sh
pip3 install --user 'cmake==3.17'
```

If you need ccmake (the curses interface to CMake), you will need to compile CMake from sources.

## Tutorial 12 constant-pH fails with pint

Ubuntu 18.04 ships pint 0.8 which has several known bugs. You can install a more recent version of pint with:
```sh
pip3 install --user 'pint>=X.Y' # X.Y is found in requirements.txt
```

## Compiler error with GCC 11

ESPResSo 4.1.3 and 4.1.4 are missing includes. Apply the patch for 4.1.3 ([`rpms/espresso@77dad47a`](https://src.fedoraproject.org/rpms/espresso/blob/77dad47afa6330ab64b14ce1417ec1f99174b88e/f/espresso-gcc11.patch)) or 4.1.4 ([`rpms/espresso@e7dd6efa`](https://src.fedoraproject.org/rpms/espresso/blob/e7dd6efa3bb0bbdcc22815e433830db73a407ade/f/espresso-gcc11.patch)).

## Compiler error with boost::optional

Error message:
```
/usr/include/boost/serialization/optional.hpp:98:8: error: ‘version’ is not a class template
   98 | struct version<boost::optional<T> > {
```
or
```
/usr/include/boost/serialization/optional.hpp:98:8: error: explicit specialization of undeclared template struct ‘version'
/usr/include/boost/serialization/version.hpp:36:8: error: redefinition of ‘version'
```

ESPResSo 4.1.3 and 4.1.4 are hit by a bug in Boost 1.74.0. Apply the patch in [#3864 (comment)](https://github.com/espressomd/espresso/issues/3864#issuecomment-718515450).

## Cannot import io when building the Cython code

Error message: `Fatal Python error: Py_Initialize: can't initialize sys standard streams` ([#3149](https://github.com/espressomd/espresso/issues/3149)).

This is due to a faulty `PYTHONPATH` environment variable. This typically happens when writing the following statement in `~/.bashrc`:
```sh
export PYTHONPATH=$PYTHONPATH:$HOME/bin/python-modules
```

If `PYTHONPATH` was initially undefined or equal to the empty string, it is now equal to `:/home/user/bin/python-modules`. The colon symbol is used to separate folders. A leading colon means an empty string is part of the `PYTHONPATH` (the same holds for a trailing colon), which is interpreted as the current working directory.

Here is a one-liner to test for `$PYTHONPATH` before expanding it with a colon:
```sh
export PYTHONPATH="${PYTHONPATH:+$PYTHONPATH:}${HOME}/bin/python-modules"
```

Tested on Bash, Dash, C shell, Z shell.

## CMake cannot find ScaFaCoS

Follow the installation instructions in [`build-and-install-scafacos.sh`](https://github.com/espressomd/docker/blob/c0c36382aed8889d6db62ad1331e4d8c9dcfaeaf/docker/build-and-install-scafacos.sh). The `--enable-portable-binary` flag disables several architecture-specific optimizations.

This will install ScaFaCoS system-wide. To install it in a custom directory, add `--prefix=${HOME}/bin/scafacos` to the `./configure` command, remove the `ldconfig` command, and add the following to your `.bashrc` file after the installation:

```sh
export LD_LIBRARY_PATH="${LD_LIBRARY_PATH:+$LD_LIBRARY_PATH:}${HOME}/bin/scafacos/lib"
export PKG_CONFIG_PATH="${PKG_CONFIG_PATH:+$PKG_CONFIG_PATH:}${HOME}/bin/scafacos/lib/pkgconfig"
```