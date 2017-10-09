Overview:
* [Prerequisites](#prerequisites)
    * [General](#general)
    * [CPU](#cpu-backend)
    * [CUDA](#cuda-backend)
    * [OpenCL](#opencl-backend)
    * [Backend Independent](#backend-independent)
* [Building ArrayFire](#arrayfire-build-instructions)
* [After Build/Install](#after-buildinstall)
    
# Prerequisites

All the backend specific prerequisites are available in the ArrayFire dependencies that can be downloaded [here](http://ci.arrayfire.org/userContent/Windows/arrayfire_deps.zip).

## General

* Microsoft Visual Studio 2015 or later
* `cmake` >= 3.5.1
* `git` >= 1.8 (Best to use Github for Windows)

## CPU Backend

* BLAS library (e.g. MKL, OpenBLAS, LAPACKE)
* FFTW Library (e.g MKL, FFTW, ACML 6.1 iFortran)
  * ACML is known to fail FFT tests
* LAPACKE, FFTW are available in the ArrayFire dependencies archive linked above.

## CUDA Backend

* [CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit) >= 7.0
* [Boost](http://boost.org) >= 1.51 (headers only) (1.61 preferred)
* Boost headers are available in the ArrayFire Dependencies archive linked above.
* Latest CUDA drivers. (Known issues with 37x drivers)

## OpenCL Backend

* OpenCL SDK
  * [CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit) >= 7.0
  * [AMDAPPSDK](http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk/) >= 2.9
  * [Intel OpenCL SDK](https://software.intel.com/en-us/intel-opencl) >= 4.4
* [Boost](http://boost.org) >= 1.48
* Host-side BLAS library (e.g. MKL, LAPACKE)
* Requires clBLAS, clFFT and Boost.Compute, too. However, these are automatically downloaded and built by CMake, so no user actions are necessary.
* Boost headers, LAPACKE are available in the ArrayFire dependencies archive linked above.

## Backend Independent

* [FreeImage](http://freeimage.sourceforge.net/) >= 3.16
* Graphics
  * Forge - Automatically downloaded and built as an external project by CMake
  * [glbinding](https://github.com/cginternals/glbinding) (>= 1.10)
  * [GLFW](http://www.glfw.org/) (>= 3.0.4)
* To disable graphics support, set the BUILD_GRAPHICS option in cmake to OFF.
* FreeImage and GLFW are available in the ArrayFire dependencies archive linked above.

# ArrayFire Build Instructions

1. Install Visual Studio, CMake, Git, CUDA, OpenCL etc.
2. Clone the [ArrayFire-Windows-Scripts](https://github.com/arrayfire/arrayfire-windows-scripts).
3. Follow the instruction in the ReadMe of the ArrayFire-Windows-Scripts.

NOTE: For any issues with the Windows scripts, please open issues on the [ArrayFire-Windows-Scripts](https://github.com/arrayfire/arrayfire-windows-scripts) repository and not on the ArrayFire repository.

# After Build/Install

Our [Using ArrayFire on Microsoft Windows with Visual Studio](https://github.com/arrayfire/arrayfire/wiki/Using-ArrayFire-on-Microsoft-Windows-with-Visual-Studio) details how to setup a development environment with ArrayFire projects.