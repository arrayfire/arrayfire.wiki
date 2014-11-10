The hierarchy of __**arrayfire**__ source files is as described below

```
./
├── common - CMake Find scripts for ArrayFire dependencies.
├── examples - Code examples using ArrayFire.
├── include - Library Headers
│   └── af
├── src
│   ├── array - CPP wrappers for C-API, in general this would be a frontend.
│   └── backend
│       ├── cpu - Mostly sequential algorithms.
│       │   └── TNJ - cpu backend JIT (TNJ - Totally Not JIT) implementation.
│       ├── cuda
│       │   ├── JIT - cuda backend JIT source files
│       │   ├── kernel - cuda kernel files(.cl) and wrapper functions
│       │   └── ptx - PTX files for CUDA Math functions.
│       ├── opencl
│       │   ├── JIT - OpenCL backend JIT source files
│       │   └── kernel - opencl kernel files(.cl) and wrapper functions
│       └── template - skeleton structure for adding new backend
└── test - Unit test source files
    └── data - Unit tests data, it is a git submodule.
```

The typical execution flow for any specific function in __**arrayfire**__ library would take the below route.

                             <src/backend/function_name.cpp>
                                        |
                                       \|/
            ---------------------------------------------------------
            |                           |                           |
           \|/                         \|/                         \|/
    <src/backend/cpu/*.cpp>     <src/backend/cuda/*.cpp>    <src/backend/opencl/*.cpp>
                                        |                                    |
                                       \|/                                  \|/
                             <src/backend/cuda/kernel/*.cu> <src/backend/opencl/kernel/*.cl>
