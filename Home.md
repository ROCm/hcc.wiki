## HCC is an Open Source, Optimizing C++ Compiler for Heterogeneous Compute ##

HCC supports heterogeneous offload to AMD APUs and discrete GPUs via HSA enabled runtimes and drivers.  It is an ISO compliant C++ 11/14 compiler.  It is based on Clang, the LLVM Compiler Infrastructure and the “libc++” C++ standard library.

## Accelerator Modes Supported ##

### [HC (Heterogeneous Compute) C++ API](https://scchan.github.io/hcc) ###
Inspired by C++ AMP and C++14, this is the default C++ compute API for the HCC compiler.  HC has some important differences from C++ AMP including removing the “restrict” keyword, supporting additional data types in kernels, providing more control over synchronization and data movement, and providing pointer-based memory allocation.  It is designed to expose cutting edge compute capabilities on Boltzmann and HSA devices to developers while offering the productivity and usability of C++.

### [HIP](https://gpuopen-professionalcompute-tools.github.io/HIP/) ###
HIP provides a set of tools and API for converting CUDA applications into a portable C++ API.  An application using the HIP API could be compiled by hcc to target AMD GPUs.  Please refer to [HIP](https://github.com/GPUOpen-ProfessionalCompute-Tools/HIP)'s repository for more information.

### [C++ AMP](http://download.microsoft.com/download/2/2/9/22972859-15C2-4D96-97AE-93344241D56C/CppAMPOpenSpecificationV12.pdf) ###
Microsoft C++ AMP is a C++ accelerator API with support for GPU offload. This mode is compatible with Version 1.2 of the C++ AMP specification.

### [C++ Parallel STL](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n3960.pdf) ###
HCC provides an initial implementation of the parallel algorithms described in the ISO C++ Extensions for Parallelism, which enables parallel acceleration for certain STL algorithms.

### OpenMP ###
HCC supports [OpenMP 3.1](http://www.openmp.org/wp-content/uploads/OpenMP3.1.pdf) on CPU. The support for [OpenMP 4.x](http://www.openmp.org/wp-content/uploads/openmp-4.5.pdf) accelerator offloading is currently in development.

## Platform Requirements ##

Accelerated applications could be run on Radeon discrete GPUs from the Fiji family (AMD R9 Nano, R9 Fury, R9 Fury X, FirePro S9300 x2, Polaris 10, Polaris 11) paired with an Intel Haswell CPU or newer.  HCC would work with AMD HSA APUs (Kaveri, Carrizo); however, they are not our main support platform and some of the more advanced compute capabilities may not be available on the APUs.   

HCC currently only works on Linux and with the open source ROCK kernel driver and the ROCR runtime (see Installation for details).  It will not work with the closed source AMD graphics driver.

## Compiler Backends ##

This backend compiles GPU kernels into native GCN ISA, which could be directly execute on the GPU hardware.  It's being actively developed by the Radeon Technology Group in LLVM. 

## Installation ##

#### Prerequisites ####

Before continuing with the installation, please make sure any previously installed hcc compiler has been removed from on your system.  
Install [ROCm](https://github.com/RadeonOpenCompute/ROCm) and make sure it works correctly.

### Ubuntu ###

#### Ubuntu 14.04 ####

Support for 14.04 has been deprecated.  

#### Ubuntu 16.04 ####

Follow the instruction [here](https://github.com/RadeonOpenCompute/ROCm) to setup the ROCm apt repository and install the rocm or the rocm-dev meta-package.  

### Fedora 24 ###

Follow the instruction [here](https://github.com/RadeonOpenCompute/ROCm) to setup the ROCm apt repository and install the rocm or the rocm-dev meta-package.  

### RHEL 7.4/CentOS 7 ###

Currently, HCC support for RHEL 7.4 and CentOS 7 is experimental and the compiler has to be built from source.

#### Updating OS and installing kernel headers ####
The CentOS/RHEL version must be updated to the latest kernel version for the installation of the drivers to succeed. Make sure the system is at the latest version by executing the following commands:
```
sudo yum update
sudo reboot
```
After the system update, install the latest kernel headers:
```
sudo yum install kernel-headers
```
#### Installing DKMS support ####
The DKMS driver requires several components so it properly builds the modules on the system. Install the following:
```
sudo yum install epel-release
sudo yum install  kernel-devel-uname-r = 'uname -r'
```
#### Configuring the ROCm repository server ####
To  configure a system to use the CentOS/RHEL ROCm rpm repository create the file /etc/yum.repos.d/rocm.repo with the following contents:
```
[remote]

name=ROCm Repo
baseurl=http://compute-artifactory.amd.com/artifactory/list/rocm-release-1.6-CentOS-rpm/
enabled=1
gpgcheck=0
```
Then, execute the following command:
```
sudo yum clean all
```
#### Installing the drivers ####
The drivers are built and installed using the amdgpu-pro-dkms packages, that will build the amdgpu and amdkfd kernel modules that are compatible with the system and add them to the system's kernel objects. Installing the drivers is done by simply installing the amdgpu-pro-dkms package using the yum command line:
```
sudo yum install amdgpu-pro-dkms
```
This command will install the amdgpu-pro-core package as a dependency, build the drivers and add them to the system's kernel object driver database.
#### Installing ROCm packages ####
The ROCm packages, including firmware, are installed using the standard install command for rocm:
```
sudo yum install rocm
```
#### Installing C++ and C++ ABI packages to support HCC ####
The HCC compiler requires specific C++ headers and binaries to be able to run. These binaries are not available on the CentOS/RHEL repositories, so they must be installed using release builds following these instructions:
1) Install Subversion, Clang and llvm-devel
```
sudo yum install svn clang llvm-devel cmake3
```
2) Build libcxx without libcxxabi
```
svn co http://llvm.org/svn/llvm-project/libcxx/branches/release_50/ libcxx
cd libcxx
mkdir build; cd build
# Specifying CMAKE_BUILD_TYPE to Release shall generate performance optimized code.
cmake3 -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ ..
sudo make install
cd ..; rm tmp -rf; cd ..
```
3) Build libcxxabi with libc++
```
svn co http://llvm.org/svn/llvm-project/libcxxabi/branches/release_50/ libcxxabi
cd libcxxabi
mkdir build; cd build
cmake3 -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DLIBCXXABI_LIBCXX_INCLUDES=../../libcxx/include ..
sudo make install
cd ../..
```
4) Build libcxx with libcxxabi
```
cd libcxx
mkdir build; cd build
# This time, we want to compile libcxx with libcxxabi, so specify LIBCXX_CXX_ABI=libcxxabi and the path to libcxxabi headers LIBCXX_LIBCXXABI_INCLUDE_PATHS.
cmake3 -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DLIBCXX_CXX_ABI=libcxxabi -DLIBCXX_CXX_ABI_INCLUDE_PATHS=../../libcxxabi/include ..
sudo make install
```
These two packages are required for compiling and running HCC supported programs, including HIP programs.

### openSUSE Leap 42.3 ###

Currently, HCC support for openSUSE is experimental and the compiler has to be built from source.

### Building HCC from Source ###

First, install the build dependencies:

```
# Ubuntu 14.04
sudo apt-get install git cmake make g++  g++-multilib gcc-multilib libc++-dev \
libc++1 libc++abi-dev libc++abi1 python findutils libelf1 libpci3 file \
debianutils libunwind8-dev hsa-rocr-dev hsa-ext-rocr-dev hsakmt-roct-dev \
pkg-config rocm-utils
```

```
# Ubuntu 16.04
sudo apt-get install git cmake make g++  g++-multilib gcc-multilib python \
findutils libelf1 libpci3 file debianutils libunwind-dev hsa-rocr-dev \
hsa-ext-rocr-dev hsakmt-roct-dev pkg-config rocm-utils
```

```
# Fedora 24
sudo dnf install git cmake make gcc-c++ python findutils elfutils-libelf \
pciutils-libs file pth rpm-build libunwind-devel hsa-rocr-dev hsa-ext-rocr-dev \
hsakmt-roct-dev pkgconfig rocm-utils
```

```
# CentOS 7
sudo yum install git cmake3 make gcc-c++ python findutils elfutils-libelf \
pciutils-libs file pth rpm-build libunwind-devel redhat-lsb-core libcxx-devel \
hsa-rocr-dev hsa-ext-rocr-dev hsakmt-roct-dev pkgconfig rocm-utils
```

```
# openSUSE Leap 42.3
sudo zypper install git cmake make gcc-c++ python python-xml findutils elfutils \
pciutils-devel file rpm-build libunwind-devel pkg-config libpth-devel

# install libc++ from OSB
sudo zypper addrepo \
-f http://download.opensuse.org/repositories/devel:/tools:/compiler/openSUSE_Leap_42.3/ devel_tools_compiler
sudo zypper update
sudo zypper install libc++-devel
```

Clone the HCC source tree:

```
# automatically fetches all submodules
git clone --recursive -b clang_tot_upgrade \
https://github.com/RadeonOpenCompute/hcc.git
```

Create a build directory and run `cmake` to configure the build:
```
mkdir build; cd build
cmake ../hcc
```

Compile HCC:
```
make -j
```

Run the unit tests:
```
make test
```

Create an installer package (DEB or RPM file)
```
make package
```

## How to use HCC ##

Here's a [simple saxpy example](https://gist.github.com/scchan/540d410456e3e2682dbf018d3c179008) written with the hc API.

#### Compiling Your First HCC Program ####
To compile and link in a single step:
```
# Assume HCC is installed and added to PATH
# Notice the the hcc-config command is between two backticks 
hcc `hcc-config --cxxflags --ldflags` saxpy.cpp -o saxpy
```
To build with separate compile and link steps:
```
# Assume HCC is installed and added to PATH
# Notice the the hcc-config command is between two backticks 
hcc `hcc-config --cxxflags` saxpy.cpp -c -o saxpy.cpp.o
hcc `hcc-config --ldflags` saxpy.cpp.o -o saxpy
```

#### Compiling for Different GPU Architectures ####

By default, HCC would auto-detect all the GPUs available it's running on and set the correct GPU architectures. 
 Users could use the `--amdgpu-target=<GCN Version>` option to compile for a specific architecture and to disable the auto-detection.  The following table shows the different versions currently supported by HCC.

There exists an environment variable `HCC_AMDGPU_TARGET` to override the default GPU architecture globally for HCC; however, the usage of this environment variable is NOT recommended as it is unsupported and it will be deprecated in a future release.

|GCN Version | GPU/APU Family | Examples of Radeon GPU |
|---| --- | --- |
| gfx701 | GFX7 | FirePro W8100, FirePro W9100, Radeon R9 290, Radeon R9 390 |
| gfx801 | Carrizo APU | FX-8800P | 
| gfx803 | GFX8 | R9 Fury, R9 Fury X, R9 Nano, FirePro S9300 x2, Radeon RX 480, Radeon RX 470, Radeon RX 460 |
| gfx900 | GFX9 | Vega10 |

****

## API documentation ##

[API reference of HCC](https://scchan.github.io/hcc)

****
