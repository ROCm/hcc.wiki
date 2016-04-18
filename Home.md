## HCC is an Open Source, Optimizing C++ Compiler for Heterogeneous Compute ##

HCC supports heterogeneous offload to AMD APUs and discrete GPUs via HSA enabled runtimes and drivers.  It is an ISO compliant C++ 11/14 compiler.  It is based on Clang, the LLVM Compiler Infrastructure and the “libc++” C++ standard library.


## Accelerator Modes Supported ##

### HC (Heterogeneous Compute) C++ API ###
Inspired by C++ AMP and C++14, this is the default C++ compute API for the HCC compiler.  HC has some important differences from C++ AMP including removing the “restrict” keyword, supporting additional data types in kernels, providing more control over synchronization and data movement, and providing pointer-based memory allocation.  It is designed to expose cutting edge compute capabilities on Boltzmann and HSA devices to developers while offering the productivity and usability of C++.

### C++ AMP ###
Microsoft C++ AMP is a C++ accelerator API with support for GPU offload. This mode is compatible with Version 1.2 of the C++ AMP specification.

### C++ Parallel STL ###
HCC provides an initial implementation of the parallel algorithms described in the ISO C++ Extensions for Parallelism, which enables parallel acceleration for certain STL algorithms.

### OpenMP ###
HCC supports OpenMP 3.1 on CPU. The support for OpenMP 4.x accelerator offloading is currently in development.

## Install HCC ##

### Download HCC ###

- [hcc binary packages](https://bitbucket.org/multicoreware/hcc/downloads) : Ubuntu x86-64 debian package, or x86-64 .tar.gz tarballs are available.

### Install dependencies ###

You can install all prerequisites with the command below:
```
sudo apt-get install cmake git subversion g++ libstdc++-4.8-dev libdwarf-dev libelf-dev libtinfo-dev libc6-dev-i386 gcc-multilib llvm llvm-dev llvm-runtime libc++1 libc++-dev libc++abi1 libc++abi-dev re2c libncurses5-dev
```

### Install HCC ###

By default, HCC would be installed to /opt/hcc.

To install HCC, download hcc DEB files from links above, and then:
```
sudo dpkg -i hcc-<version>-Linux.deb
```

You can also choose to download hcc tar.gz files from links above, and then:

```
sudo tar zxvf hcc-<version>-Linux.tar.gz
```

### Setting up environment variables ###

Use the following command to set up environment variables needed for HCC and add it into PATH:

```
export HCC_HOME=/opt/hcc
export PATH=$HCC_HOME/bin:$PATH
```

### Setting up runtime libraries ###

HCC platform-specific runtimes are built as dynamic libraries.  Please change /etc/ld.so.conf to let dynamic libraries be locatable at runtime.

If you install deb files or tarballs, please add the following lines to /etc/ld.so.conf :
```
# HCC runtime libraries
/opt/hcc/lib
```

Please make sure OpenCL or HSA runtime libraries can be located by ld.so as well.  For example, your ld.so.conf might also need to include:
```
# OpenCL runtime (libOpenCL.so)
/opt/AMDAPP/lib/x86_64

# HSA runtime (libhsaruntime-64.so)
/opt/hsa/lib
```

Always remember to use: sudo ldconfig -v to reload ld.so cache.

****

## How to use HCC ##

Here's an example to build (compile + link) in 1-step:

To use C++ AMP mode:
```
# Assume HCC is installed and added to PATH
clang++ `clamp-config --cxxflags --ldflags` foo.cpp -o foo.out
```

To use HC mode:
```
# Assume HCC is installed and added to PATH
hcc `hcc-config --cxxflags --ldflags` foo.cpp -o foo.out
```
**Please notice HC is only available on HSA hardware at this moment. It doesn't support OpenCL. Only C++ AMP mode is supported on OpenCL.**

****

## API documentation ##

[API reference of HCC](http://whchung.bitbucket.org)

****

## More information ##

Please visit [Developer Information](Developer Information) for more detailed information.

