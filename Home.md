## HCC is an Open Source, Optimizing C++ Compiler for Heterogeneous Compute ##

HCC supports heterogeneous offload to AMD APUs and discrete GPUs via HSA enabled runtimes and drivers.  It is an ISO compliant C++ 11/14 compiler.  It is based on Clang, the LLVM Compiler Infrastructure and the “libc++” C++ standard library.

## Accelerator Modes Supported ##

### HC (Heterogeneous Compute) C++ API ###
Inspired by C++ AMP and C++14, this is the default C++ compute API for the HCC compiler.  HC has some important differences from C++ AMP including removing the “restrict” keyword, supporting additional data types in kernels, providing more control over synchronization and data movement, and providing pointer-based memory allocation.  It is designed to expose cutting edge compute capabilities on Boltzmann and HSA devices to developers while offering the productivity and usability of C++.

### HIP ###
HIP provides a set of tools and API for converting CUDA applications into a portable C++ API.  An application using the HIP API could be compiled by hcc to target AMD GPUs.  Please refer to [HIP](https://github.com/GPUOpen-ProfessionalCompute-Tools/HIP)'s repository for more information.

### C++ AMP ###
Microsoft C++ AMP is a C++ accelerator API with support for GPU offload. This mode is compatible with Version 1.2 of the C++ AMP specification.

### C++ Parallel STL ###
HCC provides an initial implementation of the parallel algorithms described in the ISO C++ Extensions for Parallelism, which enables parallel acceleration for certain STL algorithms.

### OpenMP ###
HCC supports OpenMP 3.1 on CPU. The support for OpenMP 4.x accelerator offloading is currently in development.

## Platform Requirements ##

Accelerated applications could be run on Radeon discrete GPUs from the Fiji family (AMD R9 Nano, R9 Fury, R9 Fury X, FirePro S9300 x2) paired with an Intel Haswell CPU or newer. 

## Install HCC ##

### Download HCC ###
coming soon

### Install dependencies ###

You can install all prerequisites with the command below:
```
sudo apt-get install cmake git subversion g++ libstdc++-4.8-dev libdwarf-dev libelf-dev libtinfo-dev libc6-dev-i386 gcc-multilib llvm llvm-dev llvm-runtime libc++1 libc++-dev libc++abi1 libc++abi-dev re2c libncurses5-dev
```

### Install HCC ###
coming soon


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

****

## API documentation ##

[API reference of HCC](http://whchung.bitbucket.org)

****

## More information ##

Please visit [Developer Information](Developer Information) for more detailed information.

