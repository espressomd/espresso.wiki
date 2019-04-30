
# Release checklist

* Create the release candidate
   * Create a new branch in a fork of the espressomd/espresso repository
   * Cherry-pick commits with `git cherry-pick <commit>` and pull requests with `git cherry-pick -m 1 <branch>`
   * Open a PR against the espressomd/espresso branch of the last release, using `WIP` in the title, e.g. `WIP: 4.0.2rc`

## May change repository

### For new-features releases:
* Update CI containers to recent version of libs and distributions
   + There should be CI for a current and a previous or LTS release
   + Still older distribution releases can be removed from CI
   + There should be containers for the current and previous CUDA version
* Check Python modules version in [`/requirements.txt`](https://github.com/espressomd/espresso/blob/python/requirements.txt)
* Check CMake version in [`/CMakeLists.txt`](https://github.com/espressomd/espresso/blob/python/CMakeLists.txt)
* Check contributors in [`/AUTHORS`](https://github.com/espressomd/espresso/blob/python/AUTHORS)
   + Relevant script: [`/maintainer/find_potentially_missing_authors`](https://github.com/espressomd/espresso/blob/python/maintainer/find_potentially_missing_authors)
   + The result has to be checked manually, since some people commit using different names/addresses
   + Update names of core developers if applicable
   
### For all releases
* Update [`/NEWS`](https://github.com/espressomd/espresso/blob/python/NEWS) file to include release notes for current release
* Check tutorials and samples
   + Manually run the scripts in [`/samples/`](https://github.com/espressomd/espresso/tree/python/samples)
   + Manually run the tutorials in [`/doc/tutorials/`](https://github.com/espressomd/espresso/tree/python/doc/tutorials) using IPython
* Spell and grammar check comments and docs
   + Relevant thread: [#2216](https://github.com/espressomd/espresso/pull/2216)
* Check and fix copyright headers
   + Update existing headers to include copyright for current year:
     [`/maintainer/update_header.sh`](https://github.com/espressomd/espresso/blob/python/maintainer/update_header.sh).
     Edit the current year in the sed-expression
   + Header template for new headers: [`/maintainer/header_template.txt`](https://github.com/espressomd/espresso/blob/python/maintainer/header_template.txt)
   + Add headers to files that don't have one: [`/maintainer/add_missing_headers`](https://github.com/espressomd/espresso/blob/python/maintainer/add_missing_headers)
   + Relevant threads: [#2198](https://github.com/espressomd/espresso/pull/2198), [#1421](https://github.com/espressomd/espresso/issues/1421)
* Test builds on i386 and some big-endian architectures
   + Containers: `ubuntu:arm64`, `ubuntu:armhf`, `ubuntu:i386`, `ubuntu:ppc64le`, `ubuntu:s390x`
   + Relevant thread: [#2401](https://github.com/espressomd/espresso/pull/2401)
* Push the release candidate
   + Major release: push to new branch "X.0"
     ```bash
     git checkout 4.0rc
     git push upstream 4.0rc:4.0
     ```
   + Minor release: push to new branch "X.Y"
     ```bash
     git checkout 4.1rc
     git push upstream 4.1rc:4.1
     ```
   + Bugfix release: push to old branch "X.Y"
     ```bash
     git fetch upstream 4.1
     git checkout 4.1
     git merge 4.1.2rc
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
     git fetch upstream release-${release}
     git checkout release-${release}
     bash ../git-archive-all/git-archive-all.sh --format tar.gz --prefix "espresso/" ${tarball}
     ```
   + Manually unpack tarball, configure with maxset and test installation
     ```bash
     tar xfz ${tarball}
     cd espresso
     mkdir build
     cd build
     cp ../maintainer/configs/maxset.hpp myconfig.hpp
     cmake ..
     make -j`nproc`
     make -j`nproc` check
     make check_cmake_install
     ```
   + Build documentation
     ```bash
     make -j`nproc` sphinx
     make doxygen
     make tutorials_html
     make tutorials_python
     ```
   + Sign tarball
     ```bash
     gpg --output ${tarball}.sig --detach-sig ${tarball}
     gpg --verify ${tarball}.sig ${tarball}
     ```
* Check base version in `src/version.hpp.in`

## No changes after this
* Tag release and upload tarball+signature using https://github.com/espressomd/espresso/releases
* Deploy static documentation to the website
   + Build and deploy Sphinx documentation to `/web/espresso/public_html/html/doc${release}/` (note the trailing slash)
     ```bash
     rsync -avz --delete -e "ssh -i ${HOME}/.ssh/espresso_rsa" doc/sphinx/html/ \
         espresso@elk.icp.uni-stuttgart.de:/home/espresso/public_html/html/doc${release}/
     ```
   + Run, save and deploy IPython notebooks to `/web/espresso/public_html/html/tutorials_html/` (note the trailing slash)
     ```bash
     rsync -avz --delete -e "ssh -i ${HOME}/.ssh/espresso_rsa" doc/tutorials/08-visualization/ \
         espresso@elk.icp.uni-stuttgart.de:/home/espresso/public_html/html/tutorials_html/08-visualization/
     ```
   + The private key can be found in the [CI/CD Settings](https://gitlab.icp.uni-stuttgart.de/espressomd/espresso/settings/ci_cd) under section Variables, save it to `${HOME}/.ssh/espresso_rsa` without read rights (`chmod go-r ${HOME}/.ssh/espresso_rsa`)
* Update website using the CMS
   + in http://espressomd.org/wordpress/documentation
      - Update the latest release documentation
      - Update list of tutorials if anything changed
   + in http://espressomd.org/wordpress/download
      - Update the latest release download (tarball link, release notes and git clone command)
   + in http://espressomd.org/wordpress/
      - Add release news post
      - Remove release posts of older versions
* Post release notes to the users mailing list (`espressomd-users@nongnu.org`)