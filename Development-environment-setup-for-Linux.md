This page describes the necessary steps for setting up your development environment on Linux in order to be able to make contributions to the repository.

Before you proceed make sure that you review the prerequisites for .NET Core on [Linux](https://www.microsoft.com/net/core#linuxubuntu).

## Required Software

First of all you will need recent x86_64 Linux distribution. 
You can find distro specific instructions bellow.
32bit is supported only via community support. 
It is also possible cross-compile for ARM.

## Packages

There are some packages typical distributions do not have by default. corefx needs recent version of clang/llvm, cmake, openssl, curl, libunwind and libicu. The versions may differ between different distributions and versions so if you distributions is not on the list, install recent versions. Also note, that the dependent libraries needs -development versions so appropriate header files can be found.  


## Distro specific instructions

### Ubuntu 
#### Ubuntu 17.04
```
apt-get install git clang-3.5 cmake make libc6-dev libssl-dev libkrb5-dev libcurl4-openssl-dev zlib1g-dev libicu57 libunwind8 curl
```

#### Ubuntu 16.10

```
apt-get install git clang-3.5 cmake make libc6-dev libssl-dev libkrb5-dev libcurl4-openssl-dev zlib1g-dev libicu57 libunwind8 curl
```
#### Ubuntu 16.04

```
apt-get install git clang-3.5 cmake make libc6-dev libssl-dev libkrb5-dev libcurl4-openssl-dev zlib1g-dev libicu55 libunwind8 curl
```
#### Ubuntu 14.04

```
apt-get install git clang-3.5 cmake make libc6-dev libssl-dev libkrb5-dev libcurl4-openssl-dev zlib1g-dev libunwind8 libicu52 curl
```
 