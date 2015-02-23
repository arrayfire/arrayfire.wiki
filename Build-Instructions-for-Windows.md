CMake GUI instructions for building arrayfire.

Before you proceed with the build, make sure the submodules are up to date. You can do that by running the following commands from the root of ArrayFire directory.

```
git submodule init
git submodule update
```

Overview:
* [Prerequisites](#prerequisites)
    * [General](#general)
    * [CPU](#cpu-backend)
    * [CUDA](#cuda-backend)
    * [OpenCL](#opencl-backend)
* [Building ArrayFire](#arrayfire-build-instructions)
    * [Common Steps](#common-steps)
    * [CPU](#cpu-backend-1)
    * [CUDA](#cuda-backend-1)
    * [OpenCL](#opencl-backend-1)
* [Build & Installation Instructions for Dependencies](#build--installation-instructions-for-dependencies)
    * [Boost](#boost-installation-instructions)
    * [cl[BLAS|FFT]](#build-instructions-for-clblasclfft)
    * [FFTW](#fftw-installation-instructions)
    * [FreeImage](#build-instructions-for-freeimage-3160)

# Prerequisites

## General
* Microsoft Visual Studio 2013 or later.
* cmake >= 2.8.9 (cmake)
* git >= 1.8
* svn >= 1.6 (subversion)
* FreeImage - This is optional and build and installation instructions are given below.

## CPU Backend
* cblas - Any cblas implementation should theoretically work fine. We have tested the following so far. If you have used an implementation that is not listed below, kindly inform us or update the wiki with all necessary details.
    * OpenBLAS - Building OpenBLAS would require the latest 64bit cygwin installation.
* FFTW 3.3.x

## CUDA Backend
* [CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit) >= 6.5
* [Boost](http://boost.org) >= 1.48

## OpenCL Backend
* An OpenCL SDK
  * [CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit) >= 6.5
  * [AMDAPPSDK](http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk/) >= 2.9
  * [Intel OpenCL SDK](https://software.intel.com/en-us/intel-opencl) >= 4.4
* [clBLAS](http://github.com/arrayfire/clBLAS)
* [clFFT](http://github.com/arrayfire/clFFT)
* [Boost.Compute](http://github.com/kylelutz/compute)
* [Boost](http://boost.org) >= 1.48

## Using ArrayFire without building
1. Download a ArrayFire pre-built archive from here: http://ci.arrayfire.org/job/arrayfire-windows/branch/devel/lastSuccessfulBuild/artifact/artifacts/
  1. Extract the files from step 2.
  2. Copy build/package to a suitable location. You can rename this folder ArrayFire or af_package or as suitable to you.
2. Download ArrayFire dependency DLLs from here: http://ci.arrayfire.org/userContent/arrayfire_deps.zip
  1. Copy all lib and dll files from this archive to ArrayFire/lib. (Note: the .lib file are optional to be copied)
3. Create an environment variable AF_PATH which contains the full path to the ArrayFire directory you created.
4. Edit the PATH environment variable and append "%AF_PATH%\lib;" to it.
5. We have created a sample Visual Studio 2013 project. You can download it from http://ci.arrayfire.org/userContent/ArrayFire_VS2013.zip
  a. You can use the solution configuration box to switch between CPU, CUDA and OpenCL backends.

####Notes:
* We assume that you are other dependencies such as CUDA and OpenCL installed along with Visual Studio 2013.
* The pre-build libraries use CUDA 6.5. It will not work with other versions of CUDA.
* To update ArrayFire, simply follow the step 1, expect you can just replace the files in the directory with the build/package directory you extract from the new archive.
* For any issues using the steps above, please post on our [Google Groups](https://groups.google.com/forum/#!forum/arrayfire-users) with the subject "
ArrayFire on Windows using CI Builds"

## ArrayFire Build Instructions
### Using pre-built dependencies:
The instructions below show how to build ArrayFire dependencies as well as ArrayFire. If you want to use pre-built versions of the dependencies, use the [ArrayFire Windows Scripts](https://github.com/shehzan10/arrayfire-windows-scripts). These scripts use command prompt / powershell tools to build ArrayFire and is recommended if building ArrayFire on unattended machines.

### Building all dependencies:
Few entries/variables corresponding to the dependency libraries need to be added and set using CMake GUI to successfully build arrayfire. Lets first look the common variables that need to be set for all backends (cpu, CUDA, OpenCL) followed by backend specific details.
### Common Steps
* FreeImage - this is an dependency that is common to all three backends but also optional. Install instructions for the FreeImage library can be found [here](#build--installation-instructions-for-dependencies).
    * `FREEIMAGE_FOUND` - Check this.
    * `FREEIMAGE_INCLUDE_PATH` - Set path to include folder.
    * `FREEIMAGE_LIBRARY` - Set path to freeimage lib file.
* Boost - Only Boost headers are required for CUDA and OpenCL backends. Build instructions for the Boost library (required for clBLAS and clFFT can be found [here](#build--installation-instructions-for-dependencies).
    1. Add a new entry(hit Add Entry button) and fill in the following details. 
	    * `Name` = BOOST_INCLUDEDIR
	    * `Type` = PATH 
	    * `value ` = \<path to boost headers\>
    2. (Optional) Add another new entry and fill in the following details.
	    * `Name` = BOOST_LIBRARYDIR
	    * `Type` = PATH 
	    * `value ` = \<path to boost 64 bit libraries for msvc-12.0\>
	
### CPU Backend
* FFTW - Add the following entries and set paths appropriately. Once the entry `FFTW_ROOT` is set and configure is clicked, cmake will automatically identify main double precision fftw library and set it to `FFTW_LIB` but will ask you to set `FFTWF_LIB` and `FFTWL_LIB` as well. Make sure to set all the three(double precision, single precision and long double) versions of FFTW libraries. Install instructions for the FFTW library can be found [here](#build--installation-instructions-for-dependencies).
    * `FFTW_INCLUDE_DIR`
    * `FFTW_ROOT`
* CBLAS - Build instructions for CBLAS on windows can be found [here](https://github.com/arrayfire/arrayfire/wiki/CBLAS-for-Windows). Set the following CMake variables to appropriate values.
    * `CBLAS_cblas_INCLUDE`
    * `CBLAS_cblas_LIBRARY`

### CUDA Backend
No Additional steps are required other than adding Boost and FreeImage entries.

### OpenCL Backend
No Additional steps are required other than adding Boost and FreeImage entries. Make sure the backend specific dependency libraries such as clBAS, clFFT, Boost/compute(compute is header only) are built and an OpenCL SDK is installed. Build & Install instructions for the dependency libraries can be found [here](#build--installation-instructions-for-dependencies).

# Build & Installation Instructions for Dependencies

## Boost Installation Instructions
Boost headers along with the built-in libraries are available for download from [here](http://sourceforge.net/projects/boost/files/boost-binaries/). Once you download the Visual Studio 2013 related installer, follow through the standard installation procedure using the installer and a make note of the installation path of boost. This path will be later used for building clBLAS, clFFT and arrayfire.

## Build Instructions for clBLAS/clFFT.
Clone the [clBLAS](https://github.com/arrayfire/clBLAS) and [clFFT](https://github.com/arrayfire/clFFT) repositories from github to the same location where [arrayfire](https://github.com/arrayfire/arrayfire) is cloned to.

1. Create directory named `build` under repository.
2. Open CMake GUI and set source directory to `<repo name>\src` and the build directory to the newly created `build` directory.
3. Make sure the check boxes `Grouped` and `Advanced` are checked and hit the `Configure` button.
4. Specify `Visual Studio 12 2013 Win64` as generator with `use default native compilers` selected. Now hit `Finish` button.
5. We can disable testing module since that is not our purpose. Expand the group named `BUILD` and uncheck `BUILD_TEST`.
6. (Optional) Add a new entry(hit Add Entry button) and fill in the following details. 
	* `Name` = BOOST_INCLUDEDIR
	* `Type` = PATH 
	* `value ` = \<path to boost headers\>
7. (Optional) Add another new entry and fill in the following details.
	* `Name` = BOOST_LIBRARYDIR
	* `Type` = PATH 
	* `value ` = \<path to boost 64 bit libraries for msvc-12.0\>
7. Hopefully, configuration ran smoothly and you can hit `Generate` button now.
8. Go to build directory and open the clBLAS.sln file and build the library.
Once everything is built, you should be able to find the built library under `buid/package/`.

## FFTW Installation Instructions
Pre-built binaries are available for windows for download from [here](http://www.fftw.org/install/windows.html). These binaries have only dlls and the definition files, so .lib files have to be created to work with Visual Studio Compilers. Below command needs to be executed from Visual Studio Command Prompt  to create the necessary lib files.

1. Launch Visual Studio Command Prompt and change working directory to where your def files are present.
2. Execute the command `lib.exe /machine:x64 /def:def_file_path` for each def file.
Once these commands are executed, you should have the fftw .lib files for all three precision configurations.

## Build Instructions for FreeImage 3.16.0
This section is optional. If you skip this section, the built ArrayFire library will not have imageio functions. To build FreeImage, you would need MFC classes for C++ installed. This package comes along with Visual Studio installation. We are mentioning it here specifically just so that you wouldn't uncheck this package during custom installation.

1. Open Visual Studio solution file(most latest version) with Visual Studio 2013 and proceed as indicated by the conversion wizard.
2. Add `#include <algorithm>` to the following cpp files.
    * ImfTiledMisc.cpp
    * ImfScanLineInputFile.cpp
    * ImfTiledOutputFile.cpp
    * ImfOutputFile.cpp
    * ImathMatrixAlgo.cpp
3. Build solution using RELEASE mode and once the build is finished, you can find the dll and lib files under `Dist` folder.
4. Move "FreeImage.h" to ${PROJECT_SOURCE_DIR}/extern/FreeImage and the release-version .dll files to ${PROJECT_SOURCE_DIR}/FreeImage.