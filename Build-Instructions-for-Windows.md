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
* Microsoft Visual Studio 2013 or later.
* cmake >= 3.0
* git >= 1.8 (Best to use Github for Windows)
* [XQuartz](http://xquartz.macosforge.org/landing/)

## CPU Backend
* A Blas library - MKL, OpenBLAS, Lapacke
* A FFTW Library - MKL, FFTW, ACML 6.1 iFortran
  * ACML is known to fail FFT tests
* Lapacke, FFTW are available in the ArrayFire dependencies archive linked above.

## CUDA Backend
* [CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit) >= 6.5
* [Boost](http://boost.org) >= 1.48 (headers only)
* Boost headers are available in the ArrayFire Dependencies archive linked above.

## OpenCL Backend
* An OpenCL SDK
  * [CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit) >= 6.5
  * [AMDAPPSDK](http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk/) >= 2.9
  * [Intel OpenCL SDK](https://software.intel.com/en-us/intel-opencl) >= 4.4
* [Boost](http://boost.org) >= 1.48
* A host side blas library - MKL, lapacke
* Requires clBLAS, clFFT and Boost.Compute too. But these are automatically downloaded and built by CMake. So no user actions are necessary.
* Boost headers, lapacke are available in the ArrayFire dependencies archive linked above.

## Backend Independent
* [FreeImage](http://freeimage.sourceforge.net/) >= 3.16
* Graphics
  * Forge - This is downloaded and built as an external project by CMake
  * [GLEW](http://glew.sourceforge.net) (>= 1.10)
  * [GLFW](http://www.glfw.org/) (>= 3.0.4)
* To turn of Graphics, set the BUILD_GRAPHICS option in cmake to OFF.
* FreeImage, GLFW, GLEW are available in the ArrayFire dependencies archive linked above.

# ArrayFire Build Instructions
1. Install Visual Studio, CMake, Git, CUDA, OpenCL etc.
2. Clone the [ArrayFire-Windows-Scripts](https://github.com/shehzan10/arrayfire-windows-scripts).
3. Follow the instruction in the ReadMe of the ArrayFire-Windows-Scripts.

Note: For any issues with the windows scripts, please open issues on the [ArrayFire-Windows-Scripts](https://github.com/shehzan10/arrayfire-windows-scripts) repository and not on the ArrayFire repository.

# After Build/Install
Our [Using ArrayFire on Microsoft Windows with Visual Studio](https://github.com/arrayfire/arrayfire/wiki/Using-ArrayFire-on-Microsoft-Windows-with-Visual-Studio) details how to setup a development environment with ArrayFire projects.