In quarterly [[Meetings of the Maintainers]], we review the following roadmap setting a high-level direction for future work. The suggested version numbers and features are not binding and often change. The information is updated once per quarter.

# v3.8.2
* Continuous delivery
  * Support more distro packages
    * 20.04 [4-8 hours]
    * Based on Debian [2 hours]
    * Cent OS 7/8[16 hours]
    * Perhaps Amazon Linux AMI (or more cloud providers) if it gives better experience for users compared to using sh files
  * Python CI [16 hours]
* Memory corruption issues with af_get_device_ptr() when not followed by sync() bug[4 hours]
* Debugging/Diagnostic functions [2 hours]

# v3.9
* Non-linear interp [40 hours]
  * https://numpy.org/doc/stable/reference/generated/numpy.interp.html
* intl/uintl versions of select/replace to fix accuracy issues [1 hour]
  * https://github.com/arrayfire/arrayfire/pull/3115
* Stream function/Input streaming [80 hours]
* Random Shuffle
  * https://numpy.org/doc/stable/reference/random/generated/numpy.random.permutation.html

# V3.10
* oneAPI support [320 hours]
* Hardware abstraction Layer
* Custom kernels using SYCL/OpenCL

# v4.0
* TBD


# Brainstorming List
Items from the list below are mapped to the 

## Features

No API Changes

* JIT CPU
* Hardware abstraction layer
* Multi-GPU
* Random Shuffle
  * https://numpy.org/doc/stable/reference/random/generated/numpy.random.permutation.html
* Timeline Support for multiple backends
* CPU Optimization/Parallelism
* OpenCL targeting multiple devices(CPU specific kernels)
* Multiple backend interoperability
* Pan ArrayFire support to accept an existing array as output
* Data frames?
* Strings? String operations on af::array
* Support only float/double for pow
* Simpler graphics API

API Breaking Changes

* ND Arrays? Is there interest that should be answered prior to implementation?
* Drop unnecessary type support for existing API for example, drop unused types from image processing.
* Char -> bool types
* Merge index and index_gen
* Merge assign and assign_gen


## Maintenance
* Add additional hardware to CI
* benchmarking regressions

## Bug Fixes
* [BUG] LAPACKE Error when using solve on OpenCL backend bug
* test_svd_dense_opencl fails on Ubuntu 20.04 LTS using NVIDIA OpenCL on AWS g3s.xlarge instance bug
* test_array_cpu hangs on Ubuntu 20.04 LTS using NVIDA OpenCL bug
* Failed tests when compiling on AWS c6gd.2xlarge Instance bug
* [BUG] Unable to use forge/windows in arrayfire (MacOS Big Sur) bug
* [BUG] matmul nondeterministic result on CPU backend with gomp bug dependency
* [Perf] OpenCL performance issue with sparse matmul bug OpenCL perf
* arrayfire warning - exceptions over dll boundary bug
* 3D scatter-plot has too small extent bug dependency graphics
* No AF_ERR_NO_MEM error when afopencl array creation fails bug OpenCL
* Indexing an array using another array containing negative integers indexes wrong elements bug
* in v3.6.4 c2r FFT changes the value of the input bug CUDA dependency known issue
* Batched gemv very slow bug CUDA perf
* Swapped coordinates in FAST detector (OpenCL) bug
* Matmul throws CL_MEM_OBJECT_ALLOCATION_FAILURE on OpenCL bug OpenCL
* Sparse-dense matmul with AF_MAT_TRANS very slow in OpenCL on Nvidia card bug OpenCL perf
* Harris: OpenCL backend does not detect all features that CPU and CUDA does bug CPU
* ORB: CPU backend does not detect all features that CUDA and OpenCL does bug CPU
* OpenCL HelloWorld examples produce Segfault without display bug installer OpenCL
* canny_cuda test fails on Tegra TX2, AF 3.5.1 bug CUDA
* Internal error:998 after calling scan in multiple tests within OpenCL application bug OpenCL
* BUG: access to deleted memory in array_proxy index bug
* CUDA-Aware MPI with device<>()-pointer needs af::sync() bug CUDA-
* Errors when CUDA-MPS is active bug CUDA
* OpenCL-OpenGL broken on Windows AMD GPUs bug OpenCL Windows
* gfor example doesn't work bug
* Test failure on AMD APU with Open Source drivers bug

## Documentation
* Internals: jit, memory manager, af::proxy
* Better API documentation?
* New examples?
