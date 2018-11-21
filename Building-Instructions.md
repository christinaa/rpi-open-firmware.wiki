# Building Instructions

The objective of this page is to give a complete guide on how to cross compile the open firmware on an X86 machine. You must first build Julian Brown's [VC4 Toolchain](https://github.com/itszor/vc4-toolchain) before you build the open firmware.


## Suggested Linux Distributions for Cross Compilation on X86
* Ubuntu 16.04
* Debian 9

## Create a Project Folder

The name of this folder is not important, but creating a new project folder is good practice. 

`mkdir my_VC4_project_folder`

`cd my_VC4_project_folder` 


***


## Build Julian Brown's [VC4 Toolchain](https://github.com/itszor/vc4-toolchain)

### Install an ARM Toolchain

There are numerous ways of accomplishing this based on your Linux distribution. Adding the repository below worked for Ubuntu 16.04. 

`add-apt-repository ppa:ubuntu-toolchain-r/test`

`apt-get update`

### Install VC4 Toolchain Dependencies

`apt install gcc-6 g++-6 cmake texinfo libgmp-dev libmpc-dev libmpfr-dev flex bison`

### Clone the VC4 Toolchain Repository

`git clone --recursive https://github.com/puppeh/vc4-toolchain.git`

`cd vc4-toolchain/`

### Modify build-all.sh

CGEN is not necessary to build the open firmware. You need to comment out line 10. Just put # before the line.

`nano +10 build-all.sh`

### Compile the VC4 Toolchain

`export CXX=g++-6`

`./build-all.sh 2>&1 | tee build.log`

This will give you a vc4-targeted toolchain in `$(pwd)/prefix/bin`. Compilers for both C and C++ should have been built.


***

## Build rpi-open-firmware

Change directory to the root of your project folder and then clone the repository.

`cd ..`

`git clone https://github.com/christinaa/rpi-open-firmware`

`cd rpi-open-firmware/`

Add the VC4 toolchain to your path, this all depends on what directory you built the toolchain.

`export PATH=$PATH:~/my_VC4_project_folder/vc4-toolchain/prefix/bin`

Now build the bootcode.bin.

`./buildall.sh`

You should now have a new bootcode.bin within the `build/` directory.



