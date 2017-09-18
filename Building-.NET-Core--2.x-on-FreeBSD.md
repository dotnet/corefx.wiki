## Disclaimer
Support for FreeBSD is in early stages.
Instructions bellow may or may not give you what you want. 
Get ready for bumpy road.
You have been warned!

## General notes
In general, there are two products - Runtime and SDK.
Runtime allows to run C# assemblies on FreeBSD. SDK allows to develop and build assemblies on FreeBSD.
End goal is to support both for right now the focus is on getting runtime working properly.

.NET build has dependency loops. Some parts of it - including compilation needs c# runtime. Since that does not exist on FreeBSD instructions have details how to do missing steps on Linux. OSX or Windows should work as well. 

There is no single git repro to represent runtime or SDK. It is very difficult at this point to get all parts glued together. This will be needed at some point for adding package to ports collection but it is not focus for now. [Source-build](https://github.com/dotnet/source-build) project is trying to make build easier and support OS vendors. 