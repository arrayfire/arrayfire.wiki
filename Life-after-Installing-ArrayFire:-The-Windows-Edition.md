## Step 1: Adding ArrayFire to PATH for all users
The ArrayFire installer for Windows creates a user `PATH` variable containing `%AF_PATH%/lib;`. This is required so that Windows knows where to find the ArrayFire DLLs. This variable fixes the DLL finding only for the user that installs ArrayFire.

To allow DLL detection for all users, it needs to be added to the system `PATH` variable. For this, follow the steps:

1. Open Advanced System Settings:
  * Windows 8: Drag the Mouse pointer to the Right bottom corner of the screen, Right click, System. Then click Advance System Setting
  * Windows 7: Right click on Computer from Start Menu. Choose Properties. The click Advanced System Settings.
2. In _Advanced system settings_ window, click on _Advanced_ tab
3. Click on _Environment Variables_, then under **System Variables**, find `PATH`, and click on it.
4. In edit mode, append `%AF_PATH%/lib;`.
  * Note: Ensure there is a semicolon to separate. Example: `EXITINGS_PATHS;%AF_PATH%/lib`;

## Step 2: Run HelloWorld
Open Visual Studio 2013. Open the HelloWorld solution which is located at `AF_PATH/examples/helloworld/helloworld.sln`.
Using the Solution Platform dropdown, you can switch between CPU, CUDA and OpenCL. Using the Solution Configuration dropdown, you can switch between Release and Debug modes.
To run helloworld, select the platform/configuration of your choice, then build and run.

## Step 3: Creating your own Visual Studio Project
The are multiple options to do this depending on what the goal is.

If you wish to create a platform independent solution using ArrayFire, the best option is to simply copy the existing helloworld solution files and modify them to suit your needs. This will allow you to retain all the platform based settings that have been configured in the examples.

Adding ArrayFire to any project:

1. Add `$(AF_PATH)/include;` to _Project Properties -> C/C++ -> General -> Additional Include Directories_
2. Add `$(AF_PATH)/lib;` to _Project Properties -> Linker -> General -> Additional Library Directories_
3. Add `afcpu.lib` or `afcuda.lib` or `afopencl.lib` to _Project Properties -> Linker -> Input -> Additional Dependencies_ based on your preferred backend.
4. (Optional) You make choose to define `NOMINMAX`, `AF_<CPU/CUDA/OPENCL>` and/or `AF_<DEBUG/RELEASE>` in your projects. This can be added to _Project Properties -> C/C++ -> General -> Preprocessor-> Preprocessory definitions_. This is not required.

If you wish to create a project with ArrayFire that uses custom CPU and/or OpenCL code, or a project where you do not write any CUDA specific code, you can use a Visual Studio "Empty C/C++" project and add the steps above. Copy the helloworld file to this solution and ensure it works fine.

If you wish to write your own CUDA code, you will need to create a CUDA NVCC project in Visual Studio and then follow the steps listed above. CUDA code will not work using the examples as the examples are platform independent and use the Visual Studio CL compiler rather than NVCC.

For ArrayFire CUDA, add the following lines to _Project Properties -> Build Events -> Post Build Events_
```
echo copy "$(CUDA_PATH)\nvvm\bin\nvvm64*.dll" "$(OutDir)"
copy "$(CUDA_PATH)\nvvm\bin\nvvm64*.dll" "$(OutDir)"
```

Ensure that you use x64 based configurations.