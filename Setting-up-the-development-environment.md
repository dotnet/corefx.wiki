This page describes the necessary steps for setting up your development environment in order to be able to make contributions to the repository.

Before you proceed make sure that you review the prerequisites for .NET Core on [Windows](https://docs.microsoft.com/en-us/dotnet/articles/core/windows-prerequisites) or [MacOS](https://docs.microsoft.com/en-us/dotnet/articles/core/macos-prerequisites). 
## Installing the necessary workloads

If you have not installed Visual Studio yet, please do so by following the instructions provided in [Visual Studio Installer](https://docs.microsoft.com/en-us/visualstudio/install/install-visual-studio) 

* When doing a 'Workloads' based install, the following are the minimum requirements:
  * .NET Desktop Development
    * All Required Components
    * .NET Framework 4-4.6 Development Tools
  * Desktop Development with C++
    * All Required Components
    * VC++ 2017 v141 Toolset (x86, x64)
    * Windows 8.1 SDK and UCRT SDK
    * VC++ 2015.3 v140 Toolset (x86, x64)
* When doing an 'Individual Components' based install, the following are the minimum requirements:
  * C# and Visual Basic Roslyn Compilers
  * Static Analysis Tools
  * .NET Portable Library Targeting Pack
  * Windows 10 SDK or Windows 8.1 SDK
  * Visual Studio C++ Core Features
  * VC++ 2017 v141 Toolset (x86, x64)
  * MSBuild
  * .NET Framework 4.6 Targeting Pack
  * Windows Universal CRT SDK
  * VC++ 2015.3 v140 Toolset (x86, x64)

For environment specific requirements please refer to the following:
[Windows](https://github.com/dotnet/corefx/blob/master/Documentation/building/windows-instructions.md). 
[Linux](https://github.com/dotnet/corefx/blob/master/Documentation/building/unix-instructions.md).
[OSX](https://github.com/dotnet/corefx/blob/master/Documentation/building/unix-instructions.md).
[FreeBSD](https://github.com/dotnet/corefx/blob/master/Documentation/building/unix-instructions.md).

If you have already installed Visual Studio, modify the installed workloads by following the steps provided in [modify Visual Studio](https://docs.microsoft.com/en-us/visualstudio/install/modify-visual-studio).

[CMake](https://cmake.org/) is required to build the native libraries for Windows. To build these libraries cmake must be installed from the [CMake download page](https://cmake.org/download/#latest). During the installation select the option to add it to your path.

Once you have completed setting up the environment, proceed by [checking out the code repository](https://github.com/dotnet/corefx/wiki/Checking-out-the-code-repository).
