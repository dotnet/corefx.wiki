This page describes the necessary steps for setting up your development environment in order to be able to make contributions to the repository.

Before you proceed make sure that you review the prerequisites for .NET Core on [Windows](https://docs.microsoft.com/en-us/dotnet/articles/core/windows-prerequisites) or [MacOS](https://docs.microsoft.com/en-us/dotnet/articles/core/macos-prerequisites). 
## Installing the necessary workloads

If you have not installed Visual Studio yet, please do so by following the instructions provided here: [Visual Studio Installer](https://docs.microsoft.com/en-us/visualstudio/install/install-visual-studio) and install the required workloads as described in the [Developer Guide](https://github.com/dotnet/corefx/blob/master/Documentation/project-docs/developer-guide.md).

For environment specific requirements please refer to the following:
[Windows](https://github.com/dotnet/corefx/blob/master/Documentation/building/windows-instructions.md). 
[Linux](https://github.com/dotnet/corefx/blob/master/Documentation/building/unix-instructions.md).
[OSX](https://github.com/dotnet/corefx/blob/master/Documentation/building/unix-instructions.md).
[FreeBSD](https://github.com/dotnet/corefx/blob/master/Documentation/building/unix-instructions.md).

If you have already installed Visual Studio, modify the installed workloads by following the steps provided in [modify Visual Studio](https://docs.microsoft.com/en-us/visualstudio/install/modify-visual-studio).

[CMake](https://cmake.org/) is required to build the native libraries for Windows. To build these libraries cmake must be installed from the [CMake download page](https://cmake.org/download/#latest). During the installation select the option to add it to your path.

Once you have completed setting up the environment, proceed by [cloning the code repository](Once you have completed setting up the environment, proceed by [checking out the code repository](https://github.com/dotnet/corefx/wiki/Checking-out-the-code-repository).
