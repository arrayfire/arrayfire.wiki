The instructions are based on Ubuntu 14.04. Change the packages and package manager to the distro of your choice.

Overview:
* [Installing dependencies](#installing-dependencies)
    * [General dependencies](#general-dependencies)
    * [CPU backend dependencies](#cpu-build-dependencies)
    * [CUDA backend dependencies](#cuda-build-dependencies)
    * [OpenCL backend dependencies](#opencl-build-dependencies)
    * [Graphics support](#arrayfire-graphics-library)
* [Getting ArrayFire](#getting-arrayfire)
* [Building ArrayFire](#building-arrayfire)
    * [Installing ArrayFire](#installing-arrayfire)
    * [Running Tests and Examples](#running-tests-and-examples)
* [CPack packaging](#packaging)

## Installing Dependencies
### General Dependencies
* Required: gcc (>=4.7), g++, git (>=1.8), make, cmake
* Recommended: FreeImage (version 3), cmake-curses-gui
* The following packages are required for the graphics to be enabled:
    * GLFW >= 3.1 (build instructions available [here](https://github.com/arrayfire/arrayfire/wiki/GLFW-for-ArrayFire).
      3rd party maintained [packages](https://launchpad.net/~keithw/+archive/ubuntu/glfw3) are also available).
    * ArrayFire also requires [Forge](https://github.com/arrayfire/forge) and [glbinding](https://github.com/cginternals/glbinding)
      but these will automatically be checked out during the compilation stage.

``` bash
sudo apt-get install -y build-essential git cmake libfreeimage-dev
sudo apt-get install -y cmake-curses-gui
```

### CPU backend dependencies
* Required: BLAS and LAPACK C++ libraries (e.g. openblas, atlas or cblas with lapacke)
* Required: libfftw3

``` bash
# Using OpenBLAS
sudo apt-get install libopenblas-dev libfftw3-dev liblapacke-dev
 # Using ATLAS
sudo apt-get install libatlas3gf-base libatlas-dev libfftw3-dev liblapacke-dev
```
Note: On Ubuntu 16.04, change libatlas3g-base to libatlas3-base

### CUDA backend dependencies

* Required: CUDA 7.5 or later
* Recommended: Latest version of CUDA (v9.1 at the time of writing)

#### Installing CUDA
Download the latest [CUDA toolkit](https://developer.nvidia.com/cuda-downloads).
You want to download the network installer deb file for your particular ubuntu version. Install CUDA using
```
$ sudo dpkg -i cuda-repo-*amd64.deb
$ sudo apt-get update
$ sudo apt-get install cuda
```

### OpenCL backend dependencies
Required:
* Boost (>= 1.48. Latest recommended)
* An OpenCL SDK which may be one of the following
    * [NVIDIA CUDA](https://developer.nvidia.com/cuda-downloads), see instructions above
    * [AMD APP SDK](http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk/)
    * [Intel OpenCL SDK](https://software.intel.com/en-us/intel-opencl)

On 64-bit installs, AMDAPPSDK-3.0 installs with a [broken symbolic link](https://github.com/arrayfire/arrayfire/issues/292) which can be fixed by going to `$AMDAPPSDKROOT/lib/x86_64/`and executing:
```bash
sudo ln -sf sdk/libOpenCL.so.1 libOpenCL.so
```

For all the above, ensure that you install the common opencl-headers package prior to building the OpenCL back-end:

``` bash
sudo apt-get install opencl-headers
```

Install boost: 
``` bash
sudo apt-get install libboost-all-dev
```

Please note that ArrayFire also requires [clBLAS](https://github.com/arrayfire/clBLAS), 
[clFFT](https://github.com/arrayfire/clFFT) and [Boost.Compute](https://github.com/kylelutz/compute)
but these will automatically be checked out during the compilation stage.

## ArrayFire graphics library
Required:

* libglfw-dev (>=3.1.4)
* libfontconfig1-dev
* libglm-dev

```
sudo apt-get install libglfw3-dev libfontconfig1-dev libglm-dev
```

NOTE: If your system does not have `libglfw3`, on debian / ubuntu based systems you can install it to a system directory or use the following `ppa`

```
sudo apt-add-repository ppa:keithw/glfw3
sudo apt-get update
sudo apt-get install libglfw3
```

For other distributions / OS you can [build it from source](https://github.com/arrayfire/arrayfire/wiki/GLFW-for-ArrayFire).

## Getting ArrayFire

To build ArrayFire, first clone the repository with the `--recursive` flag in order to grab the necessary submodules for the project:

```
git clone --recursive https://github.com/arrayfire/arrayfire.git
```

In order to build ArrayFire you must first check out the ArrayFire source and ensure that the submodules are up to date. You can do these steps using the following commands:

## Building ArrayFire

CMake Options:

| Options               | Descrition               | Default        |
| --------------------- | ------------------------ | -----------    |
| AF_BUILD_CPU          | Enable CPU backend       | ON             |
| AF_BUILD_CUDA         | Enable CUDA backend      | ON <sup>1</sup> |
| AF_BUILD_OPENCL       | Enable OpenCL backend    | ON <sup>2</sup> |
| AF_BUILD_EXAMPLES     | Build examples           | ON             |
| BUILD_TESTING         | Build tests              | ON             |
| CMAKE_BUILD_TYPE      | Set build type           | Release        |

- <sup>1</sup> If CUDA toolkit is found.
- <sup>2</sup> If OpenCL libraries are found.

Commands:
``` bash
cd /path/to/dir/arrayfire
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j8   # or number of threads of your choosing
```

### Installing ArrayFire

The default installation prefix is `/usr/local`. That is, includes are installed to `/usr/local/include`, libs are installed to `/usr/local/lib`, tests and examples are installed to `/usr/local/arrayfire`.

To change the install prefix use 
``` bash
cmake .. -DCMAKE_INSTALL_PREFIX=/path/to/install/dir
```

**NOTE:** If the default `gcc` on your machine is gcc > 7.3.1 and you want to use CUDA, you will have to run cmake by using an older gcc.

For example on archlinux, you'd have to install gcc5 from the repositories and then run the followinng commad.

``` bash
CC=/usr/bin/gcc5 CXX=/usr/bin/g++5 cmake .. -DCMAKE_INSTALL_PREFIX=/path/to/install/dir
```

Then run `make install` (sudo is installing to system directories).

### Running Tests and Examples

Run tests:
``` bash
cd /path/to/dir/arrayfire/build
# Choose you preferred command
make test                      # runs all test
ctest                          # runs all test
ctest -R substring             # runs all tests that match the substring
CTEST_OUTPUT_ON_FAILURE ctest  # runs tests while printing output only if a test fails
./test/testname_backend        # runs single test with output
```

Run examples:
``` bash
cd /path/to/dir/arrayfire/build
./examples/directory/example_backend
```

## Packaging

The ArrayFire source code also includes support for CPack, an automatic package
script from CMake. On Linux, CPack will build a self-extracting `.sh` installers.
We provide an option to enable building RPM and DEB packages as well. To enable these, use
```
cmake .. -DCREATE_DEB=ON -DCREATE_RPM=ON
```

For RPM, the `rpm` package is required.

```
sudo apt-get install rpm
```

To make packages, simply issue the `make package` command after compilation is complete.
The RPM, DEB, tar.gz, and .sh files will be built in the `build` directory.
