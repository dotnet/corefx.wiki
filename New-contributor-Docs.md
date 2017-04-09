## Motivation, Goals, Rules
We want to create better new-contributor docs, to encourage new contributors in CoreFX repo - see [#17534](https://github.com/dotnet/corefx/issues/17534)

To iterate really fast, we flipped CoreFX wiki into writable mode for everyone (for next few weeks), allowing fast collaboration without blocking on PR code reviews, etc. Feel free to improve the docs with your notes, gotchas, ideas, etc. If something as well covered in existing docs in the repo, please link rather than repeat the information. 

Once the docs are finalized, we will move them into CoreFX repo and we will make wiki read-only again.

Feel free to create sub-pages as necessary, please try to link them/make them reachable from this page, so that we can eventually just "copy-paste" the content into CoreFX [README.md](https://github.com/dotnet/corefx/blob/master/README.md), without larger restructuring/redesign of the navigation layout. It is fine to leave TODOs and intermittent notes/ideas in all pages now.

Below is a skeleton to start filling out content.

# NEW CONTRIBUTOR INFORMATION



## .NET Core
  * Releases: https://github.com/dotnet/core/tree/master/release-notes
  * Road map - https://github.com/dotnet/core/blob/master/roadmap.md
  * How to use (with VS, VS Code, command-line) - https://github.com/dotnet/core/#get-started
  * Deploying apps - https://docs.microsoft.com/en-us/dotnet/articles/core/preview3/deploying/
  * .NET documentation - https://docs.microsoft.com/en-us/dotnet/



## Issues

Existing docs:
  * [CoreFX repo issue guide](https://github.com/dotnet/corefx/blob/master/Documentation/project-docs/issue-guide.md)
  * [How we triage](https://github.com/dotnet/corefx/blob/master/Documentation/project-docs/triage.md)

New content:
  * Issue guide
    * .NET Core product areas, various repos - https://github.com/dotnet/core/blob/master/README.md
      * Note: Setup lives in CLI repo (not core-setup)
  * API review process
    * Adding APIs is hard: see HashCode example: https://twitter.com/terrajobst/status/799428189386747904



## Contributions

Existing docs:
* [Contributing Guide](https://github.com/dotnet/corefx/blob/master/Documentation/project-docs/contributing.md)
* [Developer Guide](https://github.com/dotnet/corefx/blob/master/Documentation/project-docs/developer-guide.md)

New content:

Use parts of first-time Roslyn contribution blog post - [part1](https://blog.decayingcode.com/post/contributing-to-open-source-my-first-roslyn-pull-request-getting-the-environment-ready/) and [part2](https://blog.decayingcode.com/post/contributing-to-open-source-my-first-roslyn-pull-request-fixing-the-bug/)

  * QUERY [is:issue is:open label:up-for-grabs no:assignee -label:api-needs-work](https://github.com/dotnet/corefx/issues?utf8=%E2%9C%93&q=is%3Aopen%20label%3Aup-for-grabs%20-label%3Aapi-needs-work%20no%3Aassignee)
    * TODO: Point to [label:easy](https://github.com/dotnet/corefx/labels/easy)
    * TODO: Point to ["add tests" issues](https://github.com/dotnet/corefx/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20label%3Aup-for-grabs%20label%3A%22test%20enhancement%22)
  * Enlist + GitHub usage + Prereqs
    * sync.cmd
    * uCRT: https://docs.microsoft.com/en-us/dotnet/articles/core/windows-prerequisites
    * GitHub usage help (MS): http://aka.ms/GitHelp
  * CoreFX source code structure intro (pre-existing text, should be updated & moved appropriately)
    * The repo contains the source for each of the assemblies that comprises .NET Core.  Each ```Microsoft.*``` or ```System.*``` folder under [src](https://github.com/dotnet/corefx/tree/master/src) represents an individual library.  Each such folder may contain a ```ref``` folder, which contains the source representing the "contract" or "reference assembly" for that library.  It may also contain a ```src``` folder, which contains the source for some or all of the implementation for that library (some implementation may live in System.Private.Corelib in the [coreclr repo](https://github.com/dotnet/coreclr), with the build tooling generating type forwards from the library assembly to System.Private.Corelib.)
    * It may also contain a ```test``` folder containing the tests associated with that library, whether the implementation source lives in corefx or in coreclr.
  * Small change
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
  * Expose API in CoreFX
      * Note: http://aka.ms/api-review LINK is used in file licenses
    * Add it for netcore20 (latest)
    * How to add tests
  * Expose API across CoreCLR/CoreFX
    * Where to put tests
    * How to run tests
    * Exposing API: [#16996](https://github.com/dotnet/corefx/pull/16996) (Reflection.Emit)
    * Magic: (JanK) https://github.com/dotnet/corefx/pull/14396#issuecomment-267440477
  * Advanced changes
    * Expose API only on Windows/Linux -- use Registry example?
    * Documentation changes
    * Desktop tests
    * Perf tests
      * https://github.com/dotnet/corefx/blob/master/Documentation/project-docs/performance-tests.md
       * How to add them: https://github.com/dotnet/corefx/pull/7152



## Random useful stuff

  * How to debug (VS, VS Code, windbg)
    * Mixed mode
    * Linux
    * Mac
  * How to investigate perf
    * Production level profiling (e.g. needed in [#13837](https://github.com/dotnet/corefx/issues/13837))
    * Memory analysis (GC happens too often) (e.g. needed in [#14008](https://github.com/dotnet/corefx/issues/14008))
    * https://github.com/dotnet/BenchmarkDotNet
    * Perf Analysis on .NET Core on Windows - [Vance's blog post](https://blogs.msdn.microsoft.com/vancem/2016/11/02/performance-analysis-on-net-core-applications-with-perfview-on-windows/)
    * Collecting perf data on .NET Core on Linux - [Vance's blog post](https://blogs.msdn.microsoft.com/vancem/2016/10/07/collecting-performance-data-on-linux-using-perfcollect-and-perfview/)
  * How trace Runtime event
    * On Windows - PerfView, on [Linux](http://blogs.microsoft.co.il/sasha/2017/03/30/tracing-runtime-events-in-net-core-on-linux/)
  * How to change .NET Core docs
    * Tutorials, samples - https://github.com/dotnet/docs
    * API reference - same (should light up in ~April)
    * MS Only: .NET Core website - https://github.com/dotnet/dotnet-core-website
  * TryRoslyn: http://tryroslyn.azurewebsites.net/
  * How to port .NET Framework app to .NET Core:
    * https://docs.microsoft.com/en-us/dotnet/articles/core/porting/
    * http://developerblog.redhat.com/2016/12/08/observations-porting-from-net-framework-to-net-core/
  * Developing .NET Core apps: https://blogs.msdn.microsoft.com/mvpawardprogram/2016/07/19/key-steps-in-developing-net-core-applications/
  * Using reference source from here is OK: https://github.com/Microsoft/referencesource (same license)
    * Richard's explanation: https://github.com/dotnet/coreclr/issues/9301#issuecomment-277534312
  * Useful tips and tricks, tools, education material - https://github.com/quozd/awesome-dotnet (we might bring some links to CoreFX docs)
