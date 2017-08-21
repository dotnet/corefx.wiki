This page describes the process for compiling the repository and running tests.

### Quick Reference

#### Typical workflow

1. *[Optional]* `sync` - Pulls down all external dependencies (so you can do the rest offline).
    * Note: If you are online, you can skip this step as `build` will do it for you.
2. `build` - Builds the product, not tests.
    * **Note:** You need to **build from root** after each major update of sources.
3. `build-tests` - Builds and **runs** tests.
4. `build .` - Builds incrementally current directory (or runs tests if it is 'tests' subdirectory).

#### Tips & tricks

* `clean` - Cleans up the binary output and optionally the working directory (-all). Useful if you get into messy state.
* Move [NuGet cache](https://github.com/dotnet/corefx/wiki/Build-and-run-tests#nuget-cache-customization) location out of C drive.



# Build and Run tests

After each major update of sources, you need to **build from root**, otherwise you may encounter weird build errors.
Build from root has to happen from command line (we do not have all-repo solution for Visual Studio).

When you iterate on code changes, you can rebuild just sub-projects, using incremental build, in both command line and Visual Studio.


## Build from root

From a (non-admin) Command Prompt window, run:

1. *[Optional]* `sync` script (.cmd/.sh) - Pulls down external dependencies needed to build (i.e. build tools, xunit, coreclr, etc).
    * Useful to prep for offline work. It will run automatically also during `build`, if you don't run it explicitly.
    * Expect 2GB+ in clone and 1GB in NuGet cache.
2. `build` script (.cmd/.sh) - Builds the shipping libraries in corefx (3+ min). Does not build tests.
3. `build-tests` script (.cmd/.sh) - Builds and **runs** the corefx tests (4+ min). Does not build shipping libraries.
4. *[Optional]* `clean` script (.cmd/.sh) - Cleans up the binary output and optionally the working directory (-all).
    * Useful when you get your local clone into weird state.

### NuGet Cache Customization

NuGet cache defaults to C drive and can grow quickly to GBs. You can move it to another disk by editing [`%APPDATA%\NuGet\NuGet.Config`](https://docs.microsoft.com/en-us/nuget/schema/nuget-config-file#config-section) file:
```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
    <config>
        <add key="globalPackagesFolder" value="D:\code\packages" />
```

To avoid downloading GBs again, just move the directory to its new place when you modify the config.


## Incremental Build or Run tests

To rebuild a particular library, run `build .` from its 'src' subdirectory. To run tests, run `build .` from its 'tests' subdirectory. Example:

```
cd src\System.Console\src
..\..\..\build .

cd src\System.Console\tests
..\..\..\build .
```

WARNING: The `.` (dot) is critical to invoke incremental build. Otherwise you will build much more.

Alternatively you can build from root directory as: `build src\System.Console\src`


## Build, Run and Debug tests using Visual Studio

1. Open solution file (.sln) for a specific library (e.g. `src\System.Collections\System.Collections.sln`).
2. Right-click test project and select `Set as StartUp Project`.
3. Ctrl+F5 (Run) to run tests.
4. F5 (Debug) to debug tests (breakpoints work in test and source code).
    * Trick: Many negative tests throw exceptions caught by xunit test framework. VS treats them as unhandled and breaks on them. To disable this behavior, uncheck `Enable Just My Code` in `Tools | Options | Debugging | General`.


### Run and Debug single test in Visual Studio

To quickly run or debug a single test from within Visual Studio, you can use *trait filtering*.
When applying the changes below, remove them before committing your changes, as they're only meant for local testing.

* On your test, add a `TraitAttribute`. Example:
```c#
[Fact]
[Trait("MyTrait", "MyTraitValue")]
public void MyTest()
{
   // ...
}
```
* Open properties of the test csproj in Visual Studio, by right-clicking the project in Solution Explorer and select *Properties*
* Navigate to the Debug tab
* In the command line arguments textbox, append ` -trait "MyTrait=MyTraitValue"`, where *MyTrait* and *MyTraitValue* are the values you specified in the `TraitAttribute` on your test. 
* Right-click the test project in Solution explorer and select *Set as Startup Project*. 

If you now press F5 to debug, the testrunner will only run the tests matching the specified trait filter, and if you set a breakpoint in your test it will be hit immediately. Pressing Ctrl-F5 will now run only the tests matching the trait filter.

**Note** if you're done debugging your test, you should remove the `TraitAttribute` again and the trait filter from the debug tab in the project properties.
