# Getting ArrayFire

## Binaries and Installers

ArrayFire binaries and installers can be downloaded from http://arrayfire.com/download.

The binaries are built with `CUDA 11.*` for the CUDA backend.

## Source

Clone ArrayFire using the `--recursive` flag in order to pull necessary submodules for the project:

``` bash
$ git clone --recursive https://github.com/arrayfire/arrayfire.git
```

Otherwise, submodules may also be pulled by running the following from the ArrayFire repository:

```bash
$ git submodule init
$ git submodule update
```

# Building ArrayFire from Source

For general usage of ArrayFire, we recommend [the installer binaries](http://arrayfire.com/download). However, if you wish to develop on ArrayFire, you will need to build the source code. We have build instructions for Windows, Linux, and OSX:

* [Windows](https://github.com/arrayfire/arrayfire/wiki/Build-Instructions-for-Windows)
* [Linux](https://github.com/arrayfire/arrayfire/wiki/Build-Instructions-for-Linux)
* [OSX](https://github.com/arrayfire/arrayfire/wiki/Build-Instructions-for-OSX)

# Using ArrayFire

* [Windows (Microsoft Visual Studio)](Using-ArrayFire-on-Microsoft-Windows-with-Visual-Studio)
* [Linux (CMake / Makefiles)](Using-ArrayFire-on-Linux)

# Adding Unit Tests to ArrayFire

ArrayFire uses the Google Test framework. Follow the [unit test guidelines](https://github.com/arrayfire/arrayfire/wiki/Writing-Unit-Tests) to contribute unit tests.

# Directory Structure

Use this link to understand the [ArrayFire directory structure](https://github.com/arrayfire/arrayfire/wiki/Directory-Structure).

# Known Issues

The list of currently known issues/bugs and their corresponding status can be found [here](https://github.com/arrayfire/arrayfire/wiki/Known-Issues).