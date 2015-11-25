# GCC

Apitrace will start requiring GCC 4.9 or higher for complete C++11 support,
including [regular expressions](https://github.com/apitrace/apitrace/issues/370).


## Obtaining GCC 4.9

* Debian:

  * Included with Jessie or later

  * See https://packages.debian.org/search?keywords=gcc-4.9&searchon=names&exact=1&suite=all&section=all

* Ubuntu:

  * Included in Ubuntu 15.04 or later

  * See http://packages.ubuntu.com/search?keywords=gcc-4.9&searchon=names&exact=1&suite=all&section=all

* Fedora:

  * Included in Fedora 21 or later

  * See https://apps.fedoraproject.org/packages/gcc

* RHEL/CentOS 6/7:

  * Available via [Devtoolset-3 software collection](https://www.softwarecollections.org/en/scls/rhscl/devtoolset-3/)

  * Pass `-DENABLE_STATIC_EXE=ON` to CMake to statically link `libstdc++` into all executables


## Building with older GCC

Alternatively, if you want to build with GCC 4.7 or 4.8 and don't care for the
latest and greatest bugfixes and enhancements, use an
[older release](https://github.com/apitrace/apitrace/releases/tag/7.1).
