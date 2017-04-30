This page describes the process for compiling the repository and running tests.

Verify that you can build and execute tests.  

Follow the instructions building the repository as described on [this page].(https://github.com/dotnet/corefx/blob/master/Documentation/project-docs/developer-guide.md).  
If you want to get started quickly, from a Visual Studio command prompt, navigate to the project directory and follow the development process below:  

![](https://github.com/haralabidis/FirstTimeContributors/blob/master/Assets/5-VSCommand.png?raw=true)

### Clean
clean - Cleans up the binary output and optionally the working directory (-all)  

`It will look like C:\Users\Patrick\corefx>clean
`  
### Sync
sync - Pulls down external dependencies needed to build (i.e. build tools, xunit, coreclr, etc)  

`It will look like C:\Users\Patrick\corefx>sync
`  
### Build
build - Builds the shipping libraries in corefx.  

`It will look like C:\Users\Patrick\corefx>build
`  
### Build Tests
build-tests - Builds and runs the corefx tests.  

`It will look like C:\Users\Patrick\corefx>build-tests
`  

Most of these processes will take a bit of time, if they all succeed you are ready to start contributing!

Have a look at the [issues](https://github.com/dotnet/corefx/wiki/Issues) section for selecting and working on an issue.