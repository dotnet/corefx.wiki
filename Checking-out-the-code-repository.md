This page describes the required steps for checking out the code repository.

### Quick Reference

#### Typical workflow

1. [MS Internal] `\\fxcore\fxkit\install.cmd [<install_dir>]` - Downloads git.exe and friends.
    * TODO: Figure out public alternative, or publish the tooling repo.
2. `git clone corefx` - Creates CoreFX repo copy in local dir 'corefx' (300 MB).
3. `git remote add upstream dotnet` - Creates connection with https://github.com/dotnet/corefx. Powers `git get` custom command in FxKit.

#### Tips & tricks

* Git clone directory can be moved around (between disks/machines) without any harm.
* [MS Internal] FxKit is a git repo (it can be moved around).

## Fork the repository

Once you have setup your environment it is time to check out the code.
From the projects [home page](https://github.com/dotnet/corefx) create a fork.

Note: It is one-time operation per user, no need to repeat it per computer.
 
![](https://raw.githubusercontent.com/haralabidis/FirstTimeContributors/master/Assets/1-Fork.png)

This will create a fork of the repository in your personal Github account.

## Clone the repository

Navigate to the repository under your account, select Clone or download and copy the repository location.

![](https://raw.githubusercontent.com/haralabidis/FirstTimeContributors/master/Assets/2-Clone.png)

Open the command prompt, navigate to the location that you wish to clone the directory to and type the following command : **git clone "repository location copied above"**

It will look something like this:

![](https://raw.githubusercontent.com/haralabidis/FirstTimeContributors/master/Assets/3-Clone.png)

It will take a while to download but in the end you should see a success message like this:

![](https://raw.githubusercontent.com/haralabidis/FirstTimeContributors/master/Assets/4-Clone.png)

Once you have successfully cloned the repository, verify that you can [build and run tests](https://github.com/dotnet/corefx/wiki/Build-and-run-tests).