## Objective

The objective of this page is to give a complete guide on how to cross compile the open firmware on an X86 machine. You must first build Julian Brown's [VC4 Toolchain](https://github.com/itszor/vc4-toolchain) before you build the open firmware.


## Linux Distributions for Cross Compilation on X86

It is best practice to start with the suggested distributions.

**Suggested Linux Distributions**
* Ubuntu 16.04
* Debian 9

**Alternative Linux Distributions**
* Arch Linux

## Create a Project Folder

The name of this folder is not important, but creating a new project folder is good practice. 

`mkdir my_VC4_project_folder`

`cd my_VC4_project_folder` 


***


## Build Julian Brown's [VC4 Toolchain](https://github.com/itszor/vc4-toolchain)


### Install VC4 Toolchain Dependencies

**For Ubuntu 16.04 and Debian 9:**

`apt install gcc-6 g++-6 cmake texinfo libgmp-dev libmpc-dev libmpfr-dev flex bison`

**For Arch Linux:**

`pacman -S gcc-6 g++-6 cmake textinfo gmp libmpc libmpfr flex bison`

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
### Install an ARM Toolchain

There are numerous ways of accomplishing this based on your Linux distribution.

**For Ubuntu 16.04:**

```
add-apt-repository ppa:ubuntu-toolchain-r/test
apt-get update
apt-get install arm-gcc-none-eabi
```

**For Debian 9:**

```
apt-get update
apt-get install gcc-arm-none-eabi binutils-arm-none-eabi
```

**For Arch Linux:**

`pacman -S arm-none-eabi-{binutils,gcc,newlib,gdb}`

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



