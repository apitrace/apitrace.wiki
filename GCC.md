# GCC

Apitrace will start requiring GCC 4.9 or higher for [more complete C++11 support](https://gcc.gnu.org/projects/cxx0x.html), including [regular expressions](https://github.com/apitrace/apitrace/issues/370).


## Obtaining GCC 4.9

### Debian

* Included with [Jessie or later](https://packages.debian.org/search?keywords=gcc-4.9&searchon=names&exact=1&suite=all&section=all)

### Ubuntu

* Included in [Ubuntu 15.04 or later](http://packages.ubuntu.com/search?keywords=gcc-4.9&searchon=names&exact=1&suite=all&section=all)

* For Trusty use [ubuntu-toolchain-r/test PPA](https://launchpad.net/~ubuntu-toolchain-r/+archive/ubuntu/test):

        sudo add-apt-repository ppa:ubuntu-toolchain-r/test
        sudo apt-get update
        sudo apt-get install gcc-4.9 g++-4.9
        cmake -DCMAKE_C_COMPILER=gcc-4.9 -DCMAKE_CXX_COMPILER=g++-4.9 ...

### Fedora

* Included in [Fedora 21 or later](https://apps.fedoraproject.org/packages/gcc)

### RHEL/CentOS

* Available for RHEL/Centos 6/7 through the [Devtoolset-3 software collection](https://www.softwarecollections.org/en/scls/rhscl/devtoolset-3/)

* Pass `-DENABLE_STATIC_EXE=ON` to CMake to statically link `libstdc++` into all executables

* For RHEL/CentOS 6 you can also use [this Docker image](https://github.com/apitrace/docker-centos6)

## Building with older GCC

Alternatively, if you want to build with GCC 4.7 or 4.8 and don't care for the
latest and greatest bugfixes and enhancements, use an
[older release](https://github.com/apitrace/apitrace/releases/tag/7.1).
