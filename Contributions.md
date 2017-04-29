Part of [[New contributor Docs]], read first **[Motivation, goals, rules](https://github.com/dotnet/corefx/wiki/New-contributor-Docs#motivation-goals-rules)**

### Main page section content

This text will replace [Contributing Guide](https://github.com/dotnet/corefx/blob/master/README.md#contributing-guide) section on main page:

TODO

* [Getting Started](https://github.com/dotnet/corefx/wiki/Getting-started) page containing setup instructions for first time contributors.

# Notes, ideas

## Older docs

May need updates or to be entirely replaced

* [Contributing Guide](https://github.com/dotnet/corefx/blob/master/Documentation/project-docs/contributing.md)
* [Developer Guide](https://github.com/dotnet/corefx/blob/master/Documentation/project-docs/developer-guide.md)

## New content ideas

Use parts of first-time Roslyn contribution blog post - [part1](https://blog.decayingcode.com/post/contributing-to-open-source-my-first-roslyn-pull-request-getting-the-environment-ready/) and [part2](https://blog.decayingcode.com/post/contributing-to-open-source-my-first-roslyn-pull-request-fixing-the-bug/)

See the [Getting Started](https://github.com/dotnet/corefx/wiki/Getting-started) page containing setup instructions for first time contributors.

### Issue Query
QUERY [is:issue is:open label:up-for-grabs no:assignee -label:api-needs-work](https://github.com/dotnet/corefx/issues?utf8=%E2%9C%93&q=is%3Aopen%20label%3Aup-for-grabs%20-label%3Aapi-needs-work%20no%3Aassignee)
* TODO: Point to [label:easy](https://github.com/dotnet/corefx/labels/easy)
* TODO: Point to ["add tests" issues](https://github.com/dotnet/corefx/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20label%3Aup-for-grabs%20label%3A%22test%20enhancement%22)

### Enlist + GitHub usage + Prereqs
* sync.cmd
* uCRT: https://docs.microsoft.com/en-us/dotnet/articles/core/windows-prerequisites
* GitHub usage help (MS): http://aka.ms/GitHelp

#### Tips and tricks

* How to move the NuGet cache to another disk (other than the default c:): 
There is a user level config file at "%APPDATA%\NuGet\NuGet.Config", edit this file and add the following key
``` xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
    <config>
        <add key="globalPackagesFolder" value="d:\code\packages" />
```
  * Replacing the directory with the directory that you would like the packages to go to. This folder can quickly grow to several gigabytes so place it on a drive with plenty of space. <- see [docs](https://docs.microsoft.com/en-us/nuget/schema/nuget-config-file#config-section) for details.
  * Advanced trick: To avoid downloading GBs again, just move the directory to its new place when you modify the config.

### Source code structure
CoreFX source code structure intro (pre-existing text, should be updated & moved appropriately)
* The repo contains the source for each of the assemblies that comprises .NET Core.  Each ```Microsoft.*``` or ```System.*``` folder under [src](https://github.com/dotnet/corefx/tree/master/src) represents an individual library.  Each such folder may contain a ```ref``` folder, which contains the source representing the "contract" or "reference assembly" for that library.  It may also contain a ```src``` folder, which contains the source for some or all of the implementation for that library (some implementation may live in System.Private.Corelib in the [coreclr repo](https://github.com/dotnet/coreclr), with the build tooling generating type forwards from the library assembly to System.Private.Corelib.)
* It may also contain a ```test``` folder containing the tests associated with that library, whether the implementation source lives in corefx or in coreclr.

### Small change
* What kind of changes - LINK
  * up for grabs / wishlist / 2.0.0 / simple - https://github.com/dotnet/corefx/issues/15663#issuecomment-276732806
  * Add:
    * Decisions to take / reject changes: https://github.com/dotnet/corefx/issues/6351#issuecomment-267779077
    * Breaking changes: https://github.com/dotnet/coreclr/pull/8415#issuecomment-264267267
      * Note: Was tweeted: https://twitter.com/matthewwarren/status/805711973467955200
* How to build - build.cmd
* How to run tests
  * How to debug test failure
    * msbuild /t:test /p:testdebugger=devenv.exe
    * msbuild /t:test /p:testdebugger=c:\debuggers\windbg.exe
  * How to rerun specific test
  * How to run Outerloop tets
* How to submit PR
  * General rules (titles, what kind of changes, don't mix changes, coding style)
  * @dotnet-bot docs

### Expose API in CoreFX
Note: http://aka.ms/api-review LINK is used in file licenses
* Add it for netcore20 (latest)
* How to add tests

### Expose API across CoreCLR/CoreFX
* Where to put tests (CoreFX)
* How to run tests - https://github.com/dotnet/corefx/blob/master/Documentation/project-docs/developer-guide.md#testing-with-private-coreclr-bits
* Exposing API: [#16996](https://github.com/dotnet/corefx/pull/16996) (Reflection.Emit)
* Magic: (JanK) https://github.com/dotnet/corefx/pull/14396#issuecomment-267440477

### Advanced changes
* Expose API only on Windows/Linux -- use Registry example?
* Documentation changes
* Desktop tests
* Perf tests
  * https://github.com/dotnet/corefx/blob/master/Documentation/project-docs/performance-tests.md
  * How to add them: https://github.com/dotnet/corefx/pull/7152

### Random
See also [Random useful stuff](https://github.com/dotnet/corefx/wiki/New-contributor-Docs#random-useful-stuff)