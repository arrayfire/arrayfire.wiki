We plan to provide ArrayFire packages for as many Linux distributions as possible. As of today, we made this possible for Ubuntu only.

Given below is the outline of this document for quick navigation.
* [ArrayFire Packages](#arrayfire-packages)
* [Ubuntu](#ubuntu)
    * [Focal Fossa (20.04)](#focal-fossa-2004)
        - [Installing on an existing 20.04](#installing-on-an-existing-2004)
        - [Installing on a Docker 20.04 Image](#installing-on-a-docker-2004-image)
    * [Bionic Beaver (18.04)](#bionic-beaver-1804)
        - [Installing on an existing 18.04](#installing-on-an-existing-1804)
        - [Installing on a Docker 18.04 Image](#installing-on-a-docker-1804-image)

# ArrayFire Packages

- Development Packages
    - `arrayfire-dev` - Development files for all backends of ArrayFire
    - `arrayfire-cpu3-dev` - ArrayFire CPU backend development files
    - `arrayfire-cuda3-dev` - ArrayFire CUDA backend development files
    - `arrayfire-opencl3-dev` - ArrayFire OpenCL backend development files
    - `arrayfire-unified3-dev` - ArrayFire Unified backend development files
    - `arrayfire-headers` - ArrayFire C/C++ Header files
    - `arrayfire-cmake` - Configuration files for using ArrayFire via CMake
    - `arrayfire-doc` - ArrayFire Doxygen Documentation
    - `arrayfire-examples` - ArrayFire Samples C++ source files

- Runtime Packages
    - `arrayfire` - ArrayFire runtime for all backends
    - `arrayfire-cpu3-mkl` - ArrayFire CPU backend shared libraries using Intel MKL
    - `arrayfire-cpu3-openblas` - ArrayFire CPU backend shared libraries using OpenBLAS
    - `arrayfire-cuda3-cuda-10-2` - ArrayFire CUDA backend shared libraries built using CUDA 10.1
    - `arrayfire-cuda3-cuda-11-1` - ArrayFire CUDA backend shared libraries built using CUDA 11.1
    - `arrayfire-opencl3-mkl` - ArrayFire OpenCL backend shared libraries using Intel MKL for CPU fallback routines
    - `arrayfire-opencl3-openblas` - ArrayFire OpenCL backend shared libraries using OpenBLAS for CPU fallback routines
    - `arrayfire-unified3` - ArrayFire Unified backend shared libraries. Requires other runtime backends to function.

> ℹ️ All installation and associated commands need `sudo` privileges if they modify system files.

# Ubuntu

Adding ArrayFire Ubuntu repository public key is common for all versions.
```bash
apt-key adv --fetch-key https://repo.arrayfire.com/GPG-PUB-KEY-ARRAYFIRE-2020.PUB
```
Note that to do the above on docker style setup, you may need to install some additional packages. Please look at the following respective sections for related instructions.
- [Installing on a Docker 20.04 Image](#installing-on-a-docker-2004-image)
- [Installing on a Docker 18.04 Image](#installing-on-a-docker-1804-image)

Another important note for docker style setup is that depending on the use case for ArrayFire you may have to install other packages such as `build-essential`, `cmake`, `cmake-curses-gui` etc.

## Focal Fossa (20.04)
### Installing on an existing 20.04
For an existing development system, that has the essential packages preinstalled, the following commands are sufficient.
```bash
echo "deb [arch=amd64] https://repo.arrayfire.com/ubuntu focal main" | tee /etc/apt/sources.list.d/arrayfire.list
```

To install CUDA backend packages or  an all-backends package such as `arrayfire`, you need to have NVIDIA provided CUDA Ubuntu repository added to your apt sources list. If you don't have it added already, please add it using the below commands.
```bash
pushd /tmp
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/cuda-ubuntu2004.pin
mv cuda-ubuntu2004.pin /etc/apt/preferences.d/cuda-repository-pin-600
apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/7fa2af80.pub
add-apt-repository "deb https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/ /"
apt update -y
popd
```

### Installing on a Docker 20.04 Image
For docker style setup, please use the following atop a clean Ubuntu image. Kindly remove any unnecessary steps depending on your use case.
```bash
apt update
apt install -y gnupg2 ca-certificates apt-utils software-properties-common wget
apt-key adv --fetch-key https://repo.arrayfire.com/GPG-PUB-KEY-ARRAYFIRE-2020.PUB
echo "deb [arch=amd64] https://repo.arrayfire.com/ubuntu focal main" | tee /etc/apt/sources.list.d/arrayfire.list
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/cuda-ubuntu2004.pin
mv cuda-ubuntu2004.pin /etc/apt/preferences.d/cuda-repository-pin-600
apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/7fa2af80.pub
add-apt-repository "deb https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/ /"
apt update -y
```

## Bionic Beaver (18.04)

### Installing on an existing 18.04
For an existing development system, that has the essential packages preinstalled, the following commands are sufficient.
```bash
echo "deb [arch=amd64] https://repo.arrayfire.com/ubuntu bionic main" | tee /etc/apt/sources.list.d/arrayfire.list
```

To install CUDA backend packages or an all-backends package such as `arrayfire`, you need to have NVIDIA provided CUDA Ubuntu repository added to your apt sources list. If you don't have it added already, please add it using the below commands.
```bash
pushd /tmp
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/cuda-ubuntu1804.pin
mv cuda-ubuntu1804.pin /etc/apt/preferences.d/cuda-repository-pin-600
apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/7fa2af80.pub
add-apt-repository "deb https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/ /"
apt update -y
popd
```

### Installing on a Docker 18.04 Image
For docker style setup, please use the following atop a clean Ubuntu image. Kindly remove any unnecessary steps depending on your use case.
```bash
apt update
apt install -y gnupg2 ca-certificates apt-utils software-properties-common wget
apt-key adv --fetch-key https://repo.arrayfire.com/GPG-PUB-KEY-ARRAYFIRE-2020.PUB
echo "deb [arch=amd64] https://repo.arrayfire.com/ubuntu bionic main" | tee /etc/apt/sources.list.d/arrayfire.list
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/cuda-ubuntu1804.pin
mv cuda-ubuntu1804.pin /etc/apt/preferences.d/cuda-repository-pin-600
apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/7fa2af80.pub
add-apt-repository "deb https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/ /"
apt update -y
```