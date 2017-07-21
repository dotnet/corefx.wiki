This page describes the necessary steps for setting up your development environment on MacOS in order to be able to make contributions to the repository.

Before you proceed make sure that you review the prerequisites for .NET Core on [MacOS](https://docs.microsoft.com/en-us/dotnet/articles/core/macos-prerequisites).

## Supported macOS versions

* macOS 10.12 "Sierra"
* macOS 10.11 "El Capitan"

## .NET Core dependencies

### OpenSSL

.NET Core requires OpenSSL when running on macOS. An easy way to obtain OpenSSL is by using the [Homebrew ("brew")](https://brew.sh/) package manager for macOS. After installing *brew*, install OpenSSL by executing the following commands at a Terminal (command) prompt:

```Terminal
brew install openssl

# We need to make the runtime libraries discoverable, as well as make
# pkg-config be able to find the headers and current ABI version.
#
# Ensure the paths we will need exist
mkdir -p /usr/local/lib/pkgconfig

# The rest of these instructions assume a default Homebrew path of
# /usr/local/opt/<module>, with /usr/local being the answer to
# `brew --prefix`.
#
# Runtime dependencies
ln -s /usr/local/opt/openssl/lib/libcrypto.1.0.0.dylib /usr/local/lib/
ln -s /usr/local/opt/openssl/lib/libssl.1.0.0.dylib /usr/local/lib/

# Compile-time dependences (for pkg-config)
ln -s /usr/local/opt/openssl/lib/pkgconfig/libcrypto.pc /usr/local/lib/pkgconfig/
ln -s /usr/local/opt/openssl/lib/pkgconfig/libssl.pc /usr/local/lib/pkgconfig/
ln -s /usr/local/opt/openssl/lib/pkgconfig/openssl.pc /usr/local/lib/pkgconfig/

# Install pkg-config to prepare for the next step
brew install pkg-config

# Check pkg-config configuration
pkg-config --libs openssl
```
### CMake

[CMake](https://cmake.org/) is required to build the native libraries for MacOS. To build these libraries cmake must be installed from the [CMake download page](https://cmake.org/download/#latest). 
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