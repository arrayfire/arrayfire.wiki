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

* Required: subversion, cmake
* Recommended: FreeImage

``` bash
$ brew install subversion cmake freeimage
```

### Compilers

You will have the smoothest building experience using the g++ compiler version 4.7 or 4.8. These are not hard requirements but using clang or other compiler will be be more challenging on OSX. This is because the CUDA toolkit currently requires the use of libstdc++ when using the clang++ compiler. On OSX this library is version 4.2 and will cause errors in some ArrayFire tests.  The CUDA toolkit also does not support g++ version 4.9. This should be addressed in future versions of the CUDA toolkit. If you only want to build the CPU or the OpenCL backends then you should not have any issues using clang or g++ 4.7 or later.

You can set the compiler in CMake by adding the `-DCMAKE_CXX_COMPILER=/usr/local/bin/g++-4.7 -DCMAKE_C_COMPILER=/usr/local/bin/gcc-4.7` flags to the `cmake` command in the [Building ArrayFire](#building-arrayfire) section.

### CPU Build Dependencies

* Required: fftw

``` bash
$ brew install fftw
```

### CUDA Build Dependencies

* Required: >=CUDA 6.0, Boost (shared_ptr component)
* Recommended: Latest version of CUDA (CUDA 6.5 at the time of writing)

#### Boost

``` bash
$ brew install boost
```

#### CUDA

Refer to [NVIDIA's website](https://developer.nvidia.com/cuda-downloads) to install CUDA.

### OpenCL Build Dependencies

Required:

* [clBLAS](https://github.com/arrayfire/clBLAS), [clFFT](https://github.com/arrayfire/clFFT), [Boost.Compute](https://github.com/kylelutz/compute), Boost, OpenCL Libraries from OpenCL Framework. 

clBLAS, clFFT and Boost.Compute are required to be at the same level as the arrayfire directory for automated cmake detection. ie `/path/to/dir/arrayfire`, `/path/to/dir/clBLAS`, `/path/to/dir/clFFT`, `/path/to/dir/compute`

#### Boost

``` bash
$ brew install boost
```

#### clBLAS

``` bash
$ cd /path/to/dir
$ git clone https://github.com/arrayfire/clBLAS.git
$ cd clBLAS
$ mkdir build && cd build
$ cmake ../src -DCMAKE_BUILD_TYPE=Release
$ make && make install # installs to build/package
```

#### clFFT

``` bash
$ cd /path/to/dir
$ git clone https://github.com/arrayfire/clFFT.git
$ cd clFFT
$ mkdir build && cd build
$ cmake ../src -DCMAKE_BUILD_TYPE=Release
$ make && make install # installs to build/package
```

#### Boost.Compute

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
| BUILD_TEST         | Builds Tests           | ON          |
| CMAKE_BUILD_TYPE   | Build type             | Debug       |

Commands:
``` bash
$ cd /path/to/dir/arrayfire
$ mkdir build && cd build
$ cmake .. -DCMAKE_BUILD_TYPE=Release -DBUILD_CUDA=ON -DBUILD_OPENCL=ON # Enables building all 3 backends
$ make -j8   # or number of threads of your choosing
```

### Installing ArrayFire

The default installation prefix is `/usr/local`. Thus, includes are installed to `/usr/local/include`, libs are installed to `/usr/local/lib`, tests and examples are installed to `/usr/local/arrayfire`.

To change the install prefix, use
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