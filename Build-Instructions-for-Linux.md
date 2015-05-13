The instructions are based on Ubuntu 14.04. Change the packages and package manager to the distro of your choice.

Overview:
* [Installing dependencies](#installing-dependencies)
    * [General dependencies](#general-dependencies)
    * [CPU Build dependencies](#cpu-build-dependencies)
    * [CUDA Build dependencies](#cuda-build-dependencies)
    * [OpenCL Build dependencies](#opencl-build-dependencies)
* [Getting ArrayFire](#getting-arrayfire)
* [Building ArrayFire](#building-arrayfire)
    * [Installing ArrayFire](#installing-arrayfire)
    * [Running Tests and Examples](#running-tests-and-examples)

## Installing Dependencies

### General Dependencies

* Required: gcc (>=4.7), g++, git (>=1.8), subversion, make, cmake
* Recommended: lapack (>= 3.5)
* Recommended: FreeImage (version 3), cmake-curses-gui
* The following packages are required for the graphics to be enabled in the graphics branch
    * libglew-dev (>=1.8)
    * GLFW >= 3.0 (build instructions available [here](http://stackoverflow.com/questions/17768008/how-to-build-install-glfw-3-and-use-it-in-a-linux-project). 3rd party maintained [packages](https://launchpad.net/~keithw/+archive/ubuntu/glfw3) are also available)

``` bash
sudo apt-get install -y build-essential git subversion cmake libfreeimage-dev
sudo apt-get install -y cmake-curses-gui
```

### CPU Build Dependencies

* Required: BLAS and LAPACK libraries (e.g. atlas or cblas with lapack)
* Required: libfftw3

``` bash
$ sudo apt-get install libatlas3gf-base libatlas-dev libfftw3-dev liblapack-dev
```

### CUDA Build Dependencies

* Required: CUDA 6.0 and up, Boost (shared_ptr component)
* Recommended: Latest version of CUDA (CUDA 6.5 at the time of writing)

Installation:

Boost: `sudo apt-get install libboost-all-dev`
You can choose to install individual components if you wish.

You can install CUDA using either the deb package in apt-get, the deb package from [NVIDIA's website](https://developer.nvidia.com/cuda-downloads) or the run file from NVIDIA's website.

Note: The run files on NVIDIA's website are designed to run across multiple distributions. So even if your distribution or version is not listed, you can download the closest cousin and run it.

* We build and test with CUDA 6.5. ArrayFire is compatible with CUDA 6.0 as well.

### OpenCL Build Dependencies

Required: 
* [clBLAS](https://github.com/arrayfire/clBLAS)
* [clFFT](https://github.com/arrayfire/clFFT)
* [Boost.Compute](https://github.com/kylelutz/compute)
* Boost (>= 1.48. Latest recommended)
* An OpenCL SDK
    * [NVIDIA CUDA](https://developer.nvidia.com/cuda-downloads)
    * [AMD APP SDK](http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk/)
    * [Intel OpenCL SDK](https://software.intel.com/en-us/intel-opencl)

clBLAS, clFFT and Boost.Compute are required to be at the same level as the arrayfire directory for automated cmake detection. ie `/path/to/dir/arrayfire`, `/path/to/dir/clBLAS`, `/path/to/dir/clFFT`, `/path/to/dir/compute`

Install boost: 
``` bash
sudo apt-get install libboost-all-dev
```

Commands for clBLAS and clFFT (replace clBLAS with clFFT for clFFT):
``` bash
cd /path/to/dir
git clone https://github.com/arrayfire/clBLAS.git
cd clBLAS
mkdir build && cd build
cmake ../src -DCMAKE_BUILD_TYPE=Release
make && make install # installs to build/package
```

Commands for Boost.Compute
```bash
cd /path/to/dir
git clone https://github.com/kylelutz/compute.git
```
Boost.Compute is a header only library and is not required to be installed on the system paths.

## Getting ArrayFire

In order to compile ArrayFire you must first check out the ArrayFire source and ensure that the submodules are up to date. You can do these steps using the following commands:

```
git clone https://github.com/arrayfire/arrayfire.git
cd arrayfire
git submodule init
git submodule update
```

## Building ArrayFire

CMake Options:

| Options            | Descrition             | Default     | 
| ------------------ | ---------------------- | ----------- |
| BUILD_CPU          | Enable CPU Build       | ON          |
| BUILD_CUDA         | Enable CUDA Build      | OFF         |
| BUILD_OPENCL       | Enable OpenCL Build    | OFF         |
| BUILD_EXAMPLES     | Builds Examples        | ON          |
| BUILD_TEST        | Builds Tests           | ON          |
| CMAKE_BUILD_TYPE   | Build type             | Debug       |

Commands:
``` bash
cd /path/to/dir/arrayfire
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DBUILD_CUDA=ON -DBUILD_OPENCL=ON # Enables building all 3 backends
make -j8   # or number of threads of your choosing
```

### Installing ArrayFire

The default installation prefix is /usr/local. That is, includes are installed to `/usr/local/include`, libs are installed to `/usr/local/lib`, tests and examples are installed to `/usr/local/arrayfire`.

To change the install prefix use 
``` bash
cmake .. -DCMAKE_INSTALL_PREFIX=/path/to/install/dir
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