This page describes the necessary steps for setting up your development environment on MacOS in order to be able to make contributions to the repository.

Before you proceed make sure that you review the prerequisites for .NET Core on [MacOS](https://docs.microsoft.com/en-us/dotnet/articles/core/macos-prerequisites).

## Supported macOS versions

* macOS 10.12 "Sierra"

1.x version can also be build on 10.11 "El Capitan".
It is not possible to build corefx 2.0 on 10.11 because it is lacking some mandatory crypto support.
 
## .NET Core dependencies

### XCode
There are probably other ways how to get llvm compiler but installing XCode is easiest way.
There is no need for GUI but it also brings all needed headers and dependencies.
Go to "App Store" and install XCode from there.  

### OpenSSL

.NET Core requires OpenSSL when running on macOS. An easy way to obtain OpenSSL is by using the [Homebrew ("brew")](https://brew.sh/) package manager for macOS. After installing *brew*, install OpenSSL and brew install pkg-config by executing the following commands at a Terminal (command) prompt:

```Terminal
brew install pkg-config
brew install openssl

mkdir -p /usr/local/lib/pkgconfig

ln -s /usr/local/opt/openssl/lib/libcrypto.1.0.0.dylib /usr/local/lib/
ln -s /usr/local/opt/openssl/lib/libssl.1.0.0.dylib /usr/local/lib/

ln -s /usr/local/opt/openssl/lib/pkgconfig/libcrypto.pc /usr/local/lib/pkgconfig/
ln -s /usr/local/opt/openssl/lib/pkgconfig/libssl.pc /usr/local/lib/pkgconfig/
ln -s /usr/local/opt/openssl/lib/pkgconfig/openssl.pc /usr/local/lib/pkgconfig/
```

### CMake
[CMake](https://cmake.org/) is required to build the native libraries for MacOS. 
Easiest way to get cmake is also via Brew package manager

```
brew install cmake
```

Alternatively you can install it directly from the [CMake download page](https://cmake.org/download/#latest). 
When the installation is complete you need to add CMake to your path by executing the following on a terminal: 
```Terminal
sudo mkdir -p /usr/local/bin
sudo /Applications/CMake.app/Contents/bin/cmake-gui --install=/usr/local/bin
```
Alternatively you can follow the steps provided on CMake: 
From the "Tools" menu select "How to Install For Command Line Use".

### .NET Core

Download and install the .NET Core SDK from [.NET Downloads](https://www.microsoft.com/net/download/core). 


## Visual Studio for Mac
You can use [Visual Studio for Mac](https://www.visualstudio.com/vs/visual-studio-mac/) as your development IDE.

## Installing the necessary workloads

TODO

Once you have completed setting up the environment, proceed by [checking out the code repository](https://github.com/dotnet/corefx/wiki/Checking-out-the-code-repository).