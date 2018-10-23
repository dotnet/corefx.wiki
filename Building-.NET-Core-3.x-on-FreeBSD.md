Updated instructions how to build .NetCore on FreeBSD. 
This sort of depends on instructions posted here: https://github.com/dotnet/corefx/wiki/Building-.NET-Core--2.x-on-FreeBSD/

Previous instructions used bootstrap script to create SDK runnable on FreeBSD. 
Instructions posted bellow assume that runnable SDK for FreeBSD is available and the steps use https://github.com/dotnet/source-build/ to produce SDK from current sources. 

Instructions were tested on plain FreeBSD 11.2 Azure image

## Prerequisites
This needs to be done once on fresh system.

```sudo pkg install cmake git icu libunwind bash python2 krb5 lttng-ust llvm60```

some scripts still assume /bin/bash exists. To workaround it for now do:
```
sudo ln -s /usr/local/bin/bash /bin/bash

# get bootstrap cli
curl  https://jfree.blob.core.windows.net/freebsd/dotnet.tar -O /tmp/dotnet.tar
```


## Getting sources
master of source-build pulls in source code of specific snapshot instead of tip of master branches. 
That is generally OK but in case of FreeBSD it may miss some changes crucial for build. 
(or pending un-submitted change) 

```
git clone https://github.com/dotnet/source-build
```

for now, get master for everything (to get https://github.com/dotnet/coreclr/pull/20459 and build coreclr without clang3.9)
```
git submodule init
git submodule update
(cd src/coreclr ; git checkout master)
```

port change from 
```https://github.com/dotnet/corefx/commit/037859ac403ef17879655bb2f2e821d52e6eb4f3```
In ideal case we could sync up to **master** but that brings Arcade changes and **breaks** the build. 

Bootstrap Arcade
```
mkdir -p src/corefx/.dotnet
(cd src/corefx/.dotnet; tar xf /tmp/dotnet.tar)
```
now edit src/corefx/global.json and set tool:dotnet to"3.0.100-preview1-009019"
That should make Arcade happy and it should skip attempt to download and install SDK from Internel.


and apply following patch (to get https://github.com/dotnet/source-build/pull/631)
```
[toweinfu@toweinfu-fbsd /usr/home/toweinfu/source-build]$ git diff repos/
diff --git a/repos/core-setup.proj b/repos/core-setup.proj
index 768b6fb..c02f76f 100644
--- a/repos/core-setup.proj
+++ b/repos/core-setup.proj
@@ -4,6 +4,7 @@
   <PropertyGroup>
     <BuildArguments>-ConfigurationGroup=$(Configuration) -PortableBuild=$(PortableBuild) -SkipTests=true </BuildArguments>
     <BuildArguments Condition="$(Platform.Contains('arm'))">$(BuildArguments) -TargetArchitecture=$(Platform) -DisableCrossgen=true -CrossBuild=true</BuildArguments>
+    <BuildArguments Condition="'$(TargetOS)' == 'FreeBSD'">$(BuildArguments) -DisableCrossgen=true</BuildArguments>
     <BuildCommand>$(ProjectDirectory)/build$(ShellExtension) $(BuildArguments) -- /p:BuildDebPackage=false /p:BuildAllPackages=true /p:PreReleaseLabel="preview"</BuildCommand>
     <BuildCommand Condition="$(Platform.Contains('arm'))">$(ArmEnvironmentVariables) $(BuildCommand)</BuildCommand>
     <OfficialBuildId>20180529-01</OfficialBuildId>
diff --git a/repos/coreclr.proj b/repos/coreclr.proj
index 81b8c7b..bb26868 100644
--- a/repos/coreclr.proj
+++ b/repos/coreclr.proj
@@ -5,6 +5,7 @@
     <BuildArguments>$(Platform) $(Configuration) skiptests</BuildArguments>
     <BuildArguments Condition="'$(SkipDisablePgo)' != 'true'">$(BuildArguments) -nopgooptimize</BuildArguments>
     <BuildArguments Condition="'$(OS)' != 'Windows_NT'">$(BuildArguments) msbuildonunsupportedplatform</BuildArguments>
+    <BuildArguments Condition="'$(TargetOS)' == 'FreeBSD'">$(BuildArguments) -clang6.0</BuildArguments>
     <BuildArguments Condition="'$(UseSystemLibraries)' == 'true'">$(BuildArguments) cmakeargs -DCLR_CMAKE_USE_SYSTEM_LIBUNWIND=TRUE</BuildArguments>
     <BuildArguments Condition="$(Platform.Contains('arm'))">$(BuildArguments) skipnuget cross -skiprestore cmakeargs -DFEATURE_GDBJIT=TRUE</BuildArguments>
     <BuildArguments>$(BuildArguments) -PortableBuild=$(PortableBuild)</BuildArguments>
```

Depending of the day and moon phase you may need to get some updates as well. 
If build breaks look for pending PRs with FreeBSD tag or label and pull pending changes. 

## Building

```
# allow to load assemblies built for Linux
export COMPlus_ZapDisable=1
export COMPlus_ReadyToRun=0
# FreeBSD has all CA certificates in single file. Without this, restore fails. 
export  SSL_CERT_FILE=/usr/local/share/certs/ca-root-nss.crt

# point to bootstrap cli
export DotNetBootstrapCliTarPath=/tmp/dotnet.tar
echo "3.0.100-preview1-009019" > DotnetCLIVersion.txt # version needs to match SDK version from DotNetBootstrapCliTarPath
# get new Roslyn
echo "3.0.0-preview1-03316-04" > BuildToolsVersion.txt
# optional
export DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1
export DOTNET_CLI_TELEMETRY_OPTOUT=1

# To find lldb.h and build sos plugin.
export LLDB_LIB=lldb
export LLDB_INCLUDE_DIR=/usr/local/llvm60/include
export LLVM_HOME=/usr/local/llvm60
./build.sh
```

In ideal situation this will build whole sdk. Right now it fails somewhere in cli.
There is problem with rebuild and build will attempt to patch files again and/or make git updates. 

```export SOURCE_BUILD_SKIP_SUBMODULE_CHECK=1```

To build single repo again one can do:
```./build.sh /p:RootRepo=corefx /p:SkipRepoReferences=true ```

## Resolving issues
Rebuild or source-build has issues. 
Often running ```clean.sh``` from top helps. Be careful, that may undo any local pending changes. 

Sometimes it would try to apply patches and it would fail.
You can pass 
```/p:SkipPatches=true``` to top level build.sh script. 


## Running CoreFX tests

Follow steps above to build at least corefx and it's dependencies. 