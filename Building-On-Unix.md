# Building CoreFx on Ubuntu
## Build Instructions
CoreFx can be built using the cross-platform branch of MSBuild on top of current CI builds of Mono.
### Installing Mono
_Instructions are taken from http://www.mono-project.com/docs/getting-started/install/linux/ and http://www.mono-project.com/docs/getting-started/install/linux/ci-packages/._

Add Mono key and package sources.
```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
echo "deb http://download.mono-project.com/repo/debian wheezy main" | sudo tee /etc/apt/sources.list.d/mono-xamarin.list
echo "deb http://jenkins.mono-project.com/repo/debian sid main" | sudo tee /etc/apt/sources.list.d/mono-jenkins.list
sudo apt-get update
```
Install a recent Mono build and the PCL reference assemblies. (_This instruction installs latest. To see available Mono builds, use `apt-cache search mono-snapshot`_)
```
sudo apt-get install mono-snapshot-latest referenceassemblies-pcl
```
Switch to the mono snapshot build and symlink the PCL reference assemblies into the snapshot build folder.
```
. mono-snapshot mono
sudo ln -s /usr/lib/mono/xbuild-frameworks/.NETPortable/ $MONO_PREFIX/lib/mono/xbuild-frameworks/
```
### Building xplat MSBuild
Clone MSBuild, install dependencies, then build. (This step will be replaced by a package dependency soon)
```
git clone https://github.com/microsoft/msbuild.git
git checkout xplat
sudo apt-get install curl perl
perl build.pl
```
### Building CoreFx
Clone CoreFx if you haven't already, and set the following workaround.
```
git clone https://github.com/dotnet/corefx.git
export MONO29679=1
```
Build, changing the paths to match where you've cloned MSBuild/CoreFx.
```
mono ~/repos/msbuild/bin/Unix/Debug-MONO/MSBuild.exe -t:Build -fl "-flp:LogFile=msbuild-corefx.log;V=diag;" -p:Configuration=Linux_Debug -p:UseRoslynCompiler=true ~/repos/corefx/build.proj
``` 
## Known Issues