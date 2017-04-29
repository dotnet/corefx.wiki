### List of behavioral changes/compat breaks and deprecated/legacy APIs

**Consider adding entries directly into https://github.com/terrajobst/platform-compat/pull/24**

When editing this file, please do not delete pre-existing content. If you don't like it, make a comment, but do NOT DELETE it.
It is honor system. There are no PRs, anyone on GitHub can edit our wiki docs.

The content will serve as database for platform-compat tool

# Behavioral changes across platforms (compat breaks)

### System.Collections.Concurrent

#### ConcurrentDictionary<T>

##### ctor(...)
* Affected platforms: Desktop
* Description: APIs on Desktop throw `NullReferenceException` - TODO better details = see [#18441](https://github.com/dotnet/corefx/pull/18441#issuecomment-294672821)

### System.Net.Http

#### HttpClient

##### AllowAutoRedirects
* Affected platforms: All
* Description: When AllowAutoRedirects is true, the implementation on desktop will automatically follow redirects, even when redirecting from an https URI to an http URI.  For security reasons, the implementation in .NET Core does not follow such redirects, instead either failing the request or simply not following the redirection as if AllowAutoRedirects was false.

Details: [issue #19098](https://github.com/dotnet/corefx/issues/19098)

### System.Security.Cryptography

#### `ProtectedData`
* Affected platforms: Non-Windows
* Description: Throws `PlatformNotSupportedException` if not on Windows (https://github.com/dotnet/corefx/issues/6746)



# Obsolete/Deprecated APIs

Want to add something new? Please copy and paste this section, or follow steps in https://github.com/terrajobst/platform-compat/pull/24:

```Markdown
### <Description of the API>

#### Motivation

*Placeholder: Why should the API be deprecated?*

#### Replacement

*Placeholder: What are the placements?*
```

### System.Net.WebSockets - RegisterPrefixes and CreateClientWebSocket

#### Motivation

The APIs are documented already on MSDN as internal, not for external/direct consumption -- [`WebSocket.RegisterPrefixes`](https://msdn.microsoft.com/en-us/library/system.net.websockets.websocket.registerprefixes(v=vs.110).aspx) and [`WebSocket.CreateClientWebSocket`](https://msdn.microsoft.com/en-us/library/system.net.websockets.websocket.createclientwebsocket(v=vs.110).aspx).

Details: [issue #18905](https://github.com/dotnet/corefx/issues/18905)

#### Replacement

N/A


### Incorporated
* System.Collections.\* (non-generic) - https://github.com/terrajobst/platform-compat/blob/master/docs/DE0006.md
* System.Security.SecureString - https://github.com/terrajobst/platform-compat/blob/master/docs/DE0001.md
* System.Security.Permissions - https://github.com/terrajobst/platform-compat/blob/master/docs/DE0002.md
* System.Net.\*WebRequest - https://github.com/terrajobst/platform-compat/blob/master/docs/DE0003.md
* System.Net.WebClient - https://github.com/terrajobst/platform-compat/blob/master/docs/DE0004.md
* System.Net.Mail.SmptClient - https://github.com/terrajobst/platform-compat/blob/master/docs/DE0005.md
