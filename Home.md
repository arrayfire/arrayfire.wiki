Welcome to the **ArrayFire** wiki!

### Getting ArrayFire

#### Binaries and Installers

ArrayFire binaries and installers can be downloaded from http://arrayfire.com/download/.

These binaries are built with CUDA 10.* for the CUDA backend.

#### Source

Clone ArrayFire using the `--recursive` flag in order to pull necessary submodules for the project:

``` bash
$ git clone --recursive https://github.com/arrayfire/arrayfire.git
```

Otherwise, submodules may also be pulled by running the following from the arrayfire repository:

```bash
$ git submodule init
$ git submodule update
```

### Build Instructions

For general usage of ArrayFire, we recommend the installer binaries. However, if you wish to dev on ArrayFire, you will need to build the source code. We have build instructions for Windows, Linux, and OSX:

* [Windows](https://github.com/arrayfire/arrayfire/wiki/Build-Instructions-for-Windows)
* [Linux](https://github.com/arrayfire/arrayfire/wiki/Build-Instructions-for-Linux)
* [OSX](https://github.com/arrayfire/arrayfire/wiki/Build-Instructions-for-OSX)

### Using ArrayFire

* [Windows (Microsoft Visual Studio)](Using-ArrayFire-on-Microsoft-Windows-with-Visual-Studio)
* [Linux (CMake / Makefiles)](Using-ArrayFire-on-Linux)

### Adding unit tests to ArrayFire

ArrayFire uses the Google Test framework. For adding unit tests, we recommend visiting our [guideline](https://github.com/arrayfire/arrayfire/wiki/Writing-Unit-Tests) to writing unit tests for ArrayFire.

### Directory Structure

You can find the layout of the ArrayFire directory structure over [here](https://github.com/arrayfire/arrayfire/wiki/Directory-Structure).

### Known Issues

The list of currently known issues/bugs and their corresponding status can be found [here](https://github.com/arrayfire/arrayfire/wiki/Known-Issues).