# Setting Up

This page describes the necessary steps for setting up your environment in order to be able to make contributions to the repository.

## Installing the necessary workloads

If you have not installed Visual Studio yet, please do so by following the instructions provided here: [Visual Studio Installer](https://docs.microsoft.com/en-us/visualstudio/install/install-visual-studio) and install the required workloads as described in the [Developer Guide](https://github.com/dotnet/corefx/blob/master/Documentation/project-docs/developer-guide.md).

For environment specific requirements please refer to the following:
[Windows](https://github.com/dotnet/corefx/blob/master/Documentation/building/windows-instructions.md). 
[Linux](https://github.com/dotnet/corefx/blob/master/Documentation/building/unix-instructions.md).
[OSX](https://github.com/dotnet/corefx/blob/master/Documentation/building/unix-instructions.md).
[FreeBSD](https://github.com/dotnet/corefx/blob/master/Documentation/building/unix-instructions.md).

If you have already installed Visual Studio, modify the installed workloads by following the steps provided in [modify Visual Studio](https://docs.microsoft.com/en-us/visualstudio/install/modify-visual-studio).

[CMake](https://cmake.org/) is required to build the native libraries for Windows. To build these libraries cmake must be installed from the [CMake download page](https://cmake.org/download/#latest). During the installation select the option to add it to your path.

## Checking out the code

### Fork the repository
Once you have setup your environment it is time to check out the code.
From the projects [home page](https://github.com/dotnet/corefx) create a fork.
 
![](https://raw.githubusercontent.com/haralabidis/FirstTimeContributors/master/Assets/1-Fork.png)

This will create a fork of the repository in your personal Github account.
### Clone the repository

Navigate to the repository under your account, select Clone or download and copy the repository location.

![](https://raw.githubusercontent.com/haralabidis/FirstTimeContributors/master/Assets/2-Clone.png)

Open the command prompt, navigate to the location that you wish to clone the directory to and type the following command : **git clone "repository location copied above"**

It will look something like this:

![](https://raw.githubusercontent.com/haralabidis/FirstTimeContributors/master/Assets/3-Clone.png)

It will take a while to download but in the end you should see a success message like this:

![](https://raw.githubusercontent.com/haralabidis/FirstTimeContributors/master/Assets/4-Clone.png)

## Building and running tests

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

## Finding an issue and getting started

One the ways you can contribute is to find open issues and work on resolving them.
You can discover available issues by executing a query on the [issues section](https://github.com/dotnet/corefx/issues) of the project.

Below is a list of the labels that you can use in the query:

* issue - The item is an issue.
* open - The item is open and requires work.
* up-for-grabs - The item is available and can be selected.
* api-needs-work - The API requires work.
* easy - This should be an easy fix and is probable the best starting point for new contributors.
* test-enhancement - Tests are missing or need to be updated.

See below an example query for finding issues that are open, up for grabs, api needs work with no assignee. 

QUERY [is:issue is:open label:up-for-grabs no:assignee -label:api-needs-work](https://github.com/dotnet/corefx/issues?utf8=%E2%9C%93&q=is%3Aopen%20label%3Aup-for-grabs%20-label%3Aapi-needs-work%20no%3Aassignee)

If you don't feel comfortable with constructing and typing the query in the issues search box you can use GitHub's GUI.
Click on the labels dropdown in the issues page and select from the available labels.

![](https://raw.githubusercontent.com/haralabidis/FirstTimeContributors/master/Assets/7-IssueLabels.png)  

TODO  

It should include project guidelines.  

Branching and committing  

In progress 

## Testing the fix
TODO  
Instructions for writing tests.

## Raise a pull request
In progress. 