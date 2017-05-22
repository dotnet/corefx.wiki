Part of [[New contributor Docs]], read first **[Motivation, goals, rules](https://github.com/dotnet/corefx/wiki/New-contributor-Docs#motivation-goals-rules)**

### [Main page section content](https://github.com/dotnet/corefx/wiki/New-contributor-Docs#contributing-guide)

# Notes, ideas

## Old docs

May need updates or to be entirely replaced

* [Contributing Guide](https://github.com/dotnet/corefx/blob/master/Documentation/project-docs/contributing.md)
* [Developer Guide](https://github.com/dotnet/corefx/blob/master/Documentation/project-docs/developer-guide.md)

## New content ideas

Link [Contributing to .NET for Dummies](http://rion.io/2017/04/28/contributing-to-net-for-dummies/)

Use parts of first-time Roslyn contribution blog post - [part1](https://blog.decayingcode.com/post/contributing-to-open-source-my-first-roslyn-pull-request-getting-the-environment-ready/) and [part2](https://blog.decayingcode.com/post/contributing-to-open-source-my-first-roslyn-pull-request-fixing-the-bug/)

Use / link [dotnet/docs contributing guide](https://github.com/dotnet/docs/blob/master/CONTRIBUTING.md) -- might be a good starter for people to get used to GitHub contributions, PR workflow, etc.

### Enlist + GitHub usage + Prereqs
* uCRT: https://docs.microsoft.com/en-us/dotnet/articles/core/windows-prerequisites

### Source code structure
CoreFX source code structure intro (pre-existing text, should be updated & moved appropriately)
* The repo contains the source for each of the assemblies that comprises .NET Core.  Each ```Microsoft.*``` or ```System.*``` folder under [src](https://github.com/dotnet/corefx/tree/master/src) represents an individual library.  Each such folder may contain a ```ref``` folder, which contains the source representing the "contract" or "reference assembly" for that library.  It may also contain a ```src``` folder, which contains the source for some or all of the implementation for that library (some implementation may live in System.Private.Corelib in the [coreclr repo](https://github.com/dotnet/coreclr), with the build tooling generating type forwards from the library assembly to System.Private.Corelib.)
* It may also contain a ```test``` folder containing the tests associated with that library, whether the implementation source lives in corefx or in coreclr.

### Small change
* What kind of changes - LINK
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
    * Use [GitHub auto-closing](https://help.github.com/articles/closing-issues-via-commit-messages/) (e.g. "Fixes #12345" in PR text) - it creates nice links (see example: [#19732](https://github.com/dotnet/corefx/issues/19732))
  * @dotnet-bot docs

### Expose API in CoreFX
Note: http://aka.ms/api-review LINK is used in file licenses
* Add it for netcore20 (latest) - see [notes](https://github.com/dotnet/corefx/pull/19885#issuecomment-302827302)
* How to add tests - see [notes](https://github.com/dotnet/corefx/pull/19885#issuecomment-302827302)

### Expose API across CoreCLR/CoreFX
* Where to put tests (CoreFX)
    * All new APIs are .NET Core-only, they should be in test file \*.netcoreapp.cs - see examples in [#19147](https://github.com/dotnet/corefx/pull/19147#issuecomment-301352244) or [#16996](https://github.com/dotnet/corefx/pull/16996) or [#19885](https://github.com/dotnet/corefx/pull/19885#issuecomment-303040875) (which creates new netcoreapp configuration)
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