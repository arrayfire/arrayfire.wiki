These are the build steps to compile ArrayFire from source on OSX. We use [Homebrew](http://brew.sh/) to install dependencies.

Before you proceed with the build, make sure the submodules are up to date. You can do that by running the following commands from the root of ArrayFire directory.

```
git submodule init
git submodule update
```

Overview:
* [Getting ArrayFire](#getting-arrayfire)
* [Installing dependencies](#installing-dependencies)
    * [General dependencies](#general-dependencies)
    * [CPU Build dependencies](#cpu-build-dependencies)
    * [CUDA Build dependencies](#cuda-build-dependencies)
    * [OpenCL Build dependencies](#opencl-build-dependencies)
* [Building ArrayFire](#building-arrayfire)
    * [Installing ArrayFire](#installing-arrayfire)
    * [Running Tests and Examples](#running-tests-and-examples)

## Installing Dependencies

### General Dependencies

* Required: clang++, git, subversion, make, cmake
* Recommended: FreeImage

``` bash
$ brew install git subversion cmake freeimage
```

### CPU Build Dependencies

* Required: Accelerate Framework, fftw

``` bash
$ brew install fftw
```

### CUDA Build Dependencies

* Required: CUDA 6.0 and up, Boost (shared_ptr component)
* Recommended: Latest version of CUDA (CUDA 6.5 at the time of writing)

Installation:

Boost:
``` bash
$ brew install boost
```
You can choose to install individual components if you wish.

You can install CUDA using the pkg file from [NVIDIA's website](https://developer.nvidia.com/cuda-downloads).

* We build and test with CUDA 6.5. ArrayFire is compatible with CUDA 6.0 as well.

### OpenCL Build Dependencies

Required:

* [clBLAS](https://github.com/arrayfire/clBLAS)
* [clFFT](https://github.com/arrayfire/clFFT)
* [Boost.Compute](https://github.com/kylelutz/compute)
* Boost
* OpenCL Libraries from OpenCL Framework

clBLAS, clFFT and Boost.Compute are required to be at the same level as the arrayfire directory for automated cmake detection. ie `/path/to/dir/arrayfire`, `/path/to/dir/clBLAS`, `/path/to/dir/clFFT`, `/path/to/dir/compute`

Install boost: `brew install boost`

Commands for clBLAS and clFFT (replace clBLAS with clFFT for clFFT):
``` bash
$ cd /path/to/dir
$ git clone https://github.com/arrayfire/clBLAS.git
$ cd clBLAS
$ mkdir build && cd build
$ cmake ../src -DCMAKE_BUILD_TYPE=Release
$ make && make install # installs to build/package
```

Commands for Boost.Compute
``` bash
$ cd /path/to/dir
$ git clone https://github.com/kylelutz/compute.git
```
Boost.Compute is a header only library and is not required to be installed on the system paths.

## Building ArrayFire

Configure CMake options via `ccmake .`

| Options            | Descrition             | Default     | 
| ------------------ | ---------------------- | ----------- |
| BUILD_CPU          | Enable CPU Build       | ON          |
| BUILD_CUDA         | Enable CUDA Build      | OFF         |
| BUILD_OPENCL       | Enable OpenCL Build    | OFF         |
| BUILD_EXAMPLES     | Builds Examples        | ON          |
| BUILD_TESTS        | Builds Tests           | ON          |
| CMAKE_BUILD_TYPE   | Build type             | Debug       |

Commands:
``` bash
$ cd /path/to/dir/arrayfire
$ mkdir build && cd build
$ cmake .. -DCMAKE_BUILD_TYPE=Release -DBUILD_CUDA=ON -DBUILD_OPENCL=ON # Enables building all 3 backends
$ make -j8   # or number of threads of your choosing
```

### Installing ArrayFire

The default installation prefix is /usr/local. That is, includes are installed to `/usr/local/include`, libs are installed to `/usr/local/lib`, tests and examples are installed to `/usr/local/arrayfire`.

To change the install prefix use 
``` bash
$ cmake .. -DCMAKE_INSTALL_PREFIX=/path/to/install/dir
```

Then run `make install` (sudo is installing to system directories).

### Running Tests and Examples

Run tests:

``` bash
$ cd /path/to/dir/arrayfire/build
$ # Choose you preferred command
$ make test                      # runs all test
$ ctest                          # runs all test
$ ctest -R substring             # runs all tests that match the substring
$ CTEST_OUTPUT_ON_FAILURE ctest  # runs tests while printing output only if a test fails
$ ./test/testname_backend        # runs single test with output
```

Run examples:
``` bash
$ cd /path/to/dir/arrayfire/build
$ ./examples/example_backend
```