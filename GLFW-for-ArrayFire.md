# Introduction

ArrayFire requires [GLFW](http://www.glfw.org/) (>=3.0.4) for Graphics support.

### !!!DO NOT USE GLFW 2 OR INSTALL IT FROM YOUR PACKAGE MANAGER!!!

This document show how you can install and/or build GLFW on the various distributions.

# Linux and OSX

Most new Linux distributions have GLFW in the package manager. Some common package names are:
* libglfw3-dev (Ubuntu and debian system)
* glfw-devel (Fedora)
* glfw (Arch)

Some of the older Linux distributions do not ship with GLFW 3.x. The solution to this is to use 3rd party package manager repositories to install GLFW or build it as shown below. You can search the internet for repositories with GLFW 3 that support your distribution.

## Building GLFW

GLFW on Linux depends on X.Org Server and GLU (OpenGL Utility Library) packages. To build GFLW, you will also need `gcc` and `cmake`.

For **Debian** based systems:
```bash
sudo apt-get install build-essential cmake cmake-curses-gui xorg-dev libglu1-mesa-dev
```

For **Redhat / Centos** systems:
```bash
sudo yum install gcc gcc-c++ cmake xorg-x11-server-devel xorg-x11-server-utils libXrandr-devel xorg-x11-server-utils libXi-devel
```

Once the dependencies are installed, glfw3 can be built using the following commands:
```bash
wget https://github.com/glfw/glfw/archive/3.0.4.zip -O glfw-3.0.4.zip
unzip glfw-3.0.4.zip
cd glfw-3.0.4
mkdir build
cd build
cmake .. -DBUILD_SHARED_LIBS=ON
make -j8
sudo make install
```

After you are done installing, please make sure you add the following to the end of your bash config file. 

```
export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
```
# Windows

It is highly recommended to simply download the GLFW 64-bit binaries for Windows from the [GLFW website](http://www.glfw.org/download.html).