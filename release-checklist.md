
# Release checklist

* Create the release candidate
   * Create a new branch in a __fork__ of the espressomd/espresso repository
   * Cherry-pick commits with `git cherry-pick <commit>` and pull requests with `git cherry-pick -m 1 <branch>`
   * Open a draft PR of the release candidate against the espressomd/espresso branch of the last release, e.g. `4.0.2rc`, to help visualize the diff (major/minor releases: the PR will be merged into the python branch AND moved to its own branch, bugfix release: the PR will be merged into the minor release branch)

## May change repository

### For new-features releases:
* Update CI containers to recent version of libs and distributions
   + There should be CI for a current and a previous or LTS release
   + Still older distribution releases can be removed from CI
   + There should be containers for the current and previous CUDA version
* Check Python modules version in [`/requirements.txt`](https://github.com/espressomd/espresso/blob/python/requirements.txt)
* Check CMake version in [`/CMakeLists.txt`](https://github.com/espressomd/espresso/blob/python/CMakeLists.txt)
* Check contributors in [`/AUTHORS`](https://github.com/espressomd/espresso/blob/python/AUTHORS)
   + Relevant script: [`/maintainer/find_potentially_missing_authors.sh`](https://github.com/espressomd/espresso/blob/python/maintainer/find_potentially_missing_authors.sh)
   + The result has to be checked manually, since some people commit using different names/addresses
   + Update names of core developers if applicable
   
### For all releases
* Update [`/NEWS`](https://github.com/espressomd/espresso/blob/python/NEWS) file to include release notes for current release
* Spell and grammar check comments and docs
   + Relevant thread: [#2216](https://github.com/espressomd/espresso/pull/2216)
* Check and fix copyright headers
   + Update existing headers to include copyright for current year:
     [`/maintainer/update_header.sh`](https://github.com/espressomd/espresso/blob/python/maintainer/update_header.sh)
   + Header template for new headers: [`/maintainer/header_template.txt`](https://github.com/espressomd/espresso/blob/python/maintainer/header_template.txt)
   + Add headers to files that don't have one: [`/maintainer/add_missing_headers.sh`](https://github.com/espressomd/espresso/blob/python/maintainer/add_missing_headers.sh)
   + Relevant threads: [#2198](https://github.com/espressomd/espresso/pull/2198), [#1421](https://github.com/espressomd/espresso/issues/1421)
* Run CI jobs that are set to manual
   + Containers: `intel:18`, `ubuntu:arm64`, `ubuntu:armhf`, `ubuntu:i386`, `ubuntu:ppc64le`, `ubuntu:s390x`
   + Relevant thread: [#2401](https://github.com/espressomd/espresso/pull/2401)
* Push the release
   + Fetch the release candidate
   + Update version number from `X.Y-dev` to `X.Y.Z` in [`/CMakeLists.txt`](https://github.com/espressomd/espresso/blob/python/CMakeLists.txt) and `X.Y` in [`/src/config/version.hpp.in`](https://github.com/espressomd/espresso/blob/python/src/config/version.hpp.in)
   + Push to the relevant branch
   + In the CI of that branch, run all jobs
   + Workflow:
      - Major release: push to new branch "X.0"
        ```bash
        git checkout -b 4.0 4.0rc
        vi CMakeLists.txt
        vi src/config/version.hpp.in
        git add CMakeLists.txt src/config/version.hpp.in
        git commit -S -m 'Update version number'
        git verify-commit HEAD
        git push upstream 4.0
        ```
      + Minor release: push to new branch "X.Y"
        ```bash
        git checkout -b 4.1 4.1rc
        vi CMakeLists.txt
        vi src/config/version.hpp.in
        git add CMakeLists.txt src/config/version.hpp.in
        git commit -S -m 'Update version number'
        git verify-commit HEAD
        git push upstream 4.1
        ```
      + Bugfix release: push to old branch "X.Y"
        ```bash
        git checkout -b 4.1.2 4.1.2rc
        vi CMakeLists.txt
        git add CMakeLists.txt
        git commit -S -m 'Update version number'
        git verify-commit HEAD
        git fetch upstream 4.1
        git checkout 4.1
        git merge -S 4.1.2
        git verify-commit HEAD
        git push upstream
        ```
   + Relevant thread: [#2585](https://github.com/espressomd/espresso/pull/2585#issuecomment-487079922)
* Make tarball
   + Create tarball
     ```bash
     release="4.0.2"
     tarball="espresso-${release}.tar.gz"
     # fetch the bash script
     cd /work/jgrad/git
     mkdir git-archive-all
     git clone https://github.com/meitar/git-archive-all.sh.git git-archive-all
     # tar the release branch
     cd /work/jgrad/git/espresso-fork
     git fetch upstream ${release}
     git checkout ${release}
     bash ../git-archive-all/git-archive-all.sh --format tar.gz --prefix "espresso/" ${tarball}
     ```
   + Manually unpack tarball, configure with maxset and test installation + documentation
     ```bash
     tar xfz ${tarball}
     cd espresso
     mkdir build
     cd build
     cp ../maintainer/configs/maxset.hpp myconfig.hpp
     rm -rf /tmp/espresso-unit-tests
     cmake .. -DCMAKE_INSTALL_PREFIX=/tmp/espresso-unit-tests
     make -j`nproc`
     make -j`nproc` check_unit_tests
     make -j`nproc` check_python
     make -j`nproc` check_tutorials
     make -j`nproc` check_samples
     make -j`nproc` check_benchmarks
     make check_cmake_install
     make -j`nproc` sphinx
     make doxygen
     make -j1 tutorials_html
     ```
   + Sign tarball
     ```bash
     gpg --output ${tarball}.sig --detach-sig ${tarball}
     gpg --verify ${tarball}.sig ${tarball}
     ```
* For major and minor releases: in the PR of the release candidate, add a commit to update the version number from `X.Y-dev` to `X.Z-dev` in [`CMakeLists.txt`](https://github.com/espressomd/espresso/blob/python/CMakeLists.txt) and [`version.hpp.in`](https://github.com/espressomd/espresso/blob/python/src/config/version.hpp.in), then merge into the python branch
  ```bash
  git checkout 4.1rc
  vi CMakeLists.txt
  vi src/config/version.hpp.in
  git add CMakeLists.txt src/config/version.hpp.in
  git commit -S -m 'Update version number'
  git push
  ```

## No changes after this
* Tag release and upload tarball+signature using https://github.com/espressomd/espresso/releases
* Deploy static documentation to the website
   + Deploy Sphinx documentation to `/web/espresso/public_html/html/doc${release}`
     ```bash
     ssh -i ${HOME}/.ssh/espresso_rsa espresso@elk.icp.uni-stuttgart.de
     cd /home/espresso/public_html/html
     cp -r doc doc4.1.0
     # hide todo notes (using the default sh terminal, in bash use echo -e)
     echo '\ndiv.admonition-todo {\n    display: none;\n}' >> doc4.1.0/_static/basic.css
     ```
   + The private key can be found in the [CI/CD Settings](https://gitlab.icp.uni-stuttgart.de/espressomd/espresso/settings/ci_cd) under section Variables, save it to `${HOME}/.ssh/espresso_rsa` without read rights for other users (`chmod go-r ${HOME}/.ssh/espresso_rsa`)
   + Nothing to do for Jupyter and LaTeX tutorials, they are deployed automatically ([#3024](https://github.com/espressomd/espresso/pull/3024))
* Close the corresponding milestone ([milestones](https://github.com/espressomd/espresso/milestones))
* Update website using the CMS
   + in http://espressomd.org/wordpress/documentation
      - Update the latest release documentation
      - Update list of tutorials if anything changed
   + in http://espressomd.org/wordpress/download
      - Update the latest release download (tarball link, release notes and git clone command)
   + in http://espressomd.org/wordpress
      - Add release news post
      - Remove release posts of older versions
* Post release notes to the users mailing list (espressomd-users@nongnu.org)