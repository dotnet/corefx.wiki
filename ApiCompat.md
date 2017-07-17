### List of behavioral changes/compat breaks and deprecated/legacy APIs

**Consider adding entries directly into https://github.com/terrajobst/platform-compat/pull/24**

When editing this file, please do not delete pre-existing content. If you don't like it, make a comment, but do NOT DELETE it.
It is honor system. There are no PRs, anyone on GitHub can edit our wiki docs.

The content will serve as database for platform-compat tool

#### FAQ

Q: Why not use **Obsolete** instead?

A: Obsolete attributes causes warnings. Warnings are often treated as Errors. Errors in compiler/framework update are viewed as breaking changes by large number of our customers. Roslyn team tried that in the past and fell back to do "warning waves" you have to opt-into.
Tooling on the side has 2 pros:
1. We can be agile and change/add things as we find them with fast shipping cycle.
2. We can annotate already-shipped versions (.NET Framework 4.6.x/4.7/older, .NET Core 1.0/1.1)

# Behavioral changes across platforms (compat breaks)

### System.Collections.Concurrent

#### ConcurrentDictionary<T>

##### ctor(...)
* Affected platforms: Desktop
* Description: APIs on Desktop throw `NullReferenceException` - TODO better details = see [#18441](https://github.com/dotnet/corefx/pull/18441#issuecomment-294672821)

### System.Net.Http

#### HttpClientHandler

##### AllowAutoRedirects
* Affected platforms: All
* Description: When AllowAutoRedirects is true, the implementation on desktop will automatically follow redirects, even when redirecting from an https URI to an http URI.  For security reasons, the implementation in .NET Core does not follow such redirects, instead either failing the request or simply not following the redirection as if AllowAutoRedirects was false.

Details: [issue #19098](https://github.com/dotnet/corefx/issues/19098)

##### MaxAutomaticRedirections
* Affected platforms: UWP
* Description: On the UWP platform, the default value for MaxAutomaticRedirections is 10. Setting the property to any other value is ignored. On UWP, HttpClientHandler is built on the WinRT APIs which use a hard-code value (default value of WinInet) for MaxAutomaticRedirections.

Details: [PR #21511](https://github.com/dotnet/corefx/pull/21511)

##### MaxRequestContentBufferSize
* Affected platforms: .NET Core including UWP
* Description: This property is not supported. In the .NET Framework it was only used when the handler needed to automatically buffer the request content. That only happened if neither 'Content-Length' nor 'Transfer-Encoding: chunked' request headers were specified. So, the handler thus needed to buffer in the request content to determine its length and then would choose 'Content-Length' semantics when POST'ing. In .NET Core and UWP platforms, the handler will resolve the ambiguity by always choosing 'Transfer-Encoding: chunked'. The handler will never automatically buffer in the request content. The property will always return a value of zero in the getter. The setter is ignored.

Details: [PR #22201](https://github.com/dotnet/corefx/pull/22201)

##### MaxResponseHeadersLength
* Affected platforms: UWP
* Description: On the UWP platform, the default value for MaxResponseHeadersLength is -1. This setting means that there is no limit. Setting the property to any other value is ignored. On UWP, HttpClientHandler is built on the WinRT APIs which use a hard-code value (default value of WinInet) for MaxResponseHeadersLength.

Details: [PR #21511](https://github.com/dotnet/corefx/pull/21511)

##### PreAuthenticate

* Affected platforms: UWP
* Description: When PreAuthenticate is true, the HTTP stack will try to reuse any cached HTTP credentials (Authorization request header) for subsequent requests. The default is false. On the UWP platform, however, the default for this property is true. Setting the property to false is ignored. On UWP, HttpClientHandler is built on the WinRT
APIs which in turn are built on WinInet. And WinInet always uses authentication caching internally.

Details: [PR #21403](https://github.com/dotnet/corefx/pull/21403)

##### UseDefaultCredentials

* Affected platforms: UWP
* Description: This property will default to false (same as .NET Framework). However, it cannot be
set to true. The setter is a no-op. The UWP platform implementation of System.Net.Http uses a different set of rules for sending default credentials. It is based on whether the app has Enterprise Authentication capability as well as if the
endpoint is specified in an intranet zone. This design is part of the base native WinInet and WinHTTP stacks. It was a design choice to provide optimum security as well as convenience for developers writing apps for enterprise scenarios.

Details: [PR #21672](https://github.com/dotnet/corefx/pull/21672)

### System.Net.HttpListener

#### HttpListner

* Affected platforms: UWP, Linux
* Description: HTTPS connection support for HttpListener on the UWP or Linux platforms is not currently supported. Implementing this will require new APIs/behavior to configure TLS/SSL certificates in a cross-platform manner. This
work be scheduled for a future release.

Details: [issue #14691](https://github.com/dotnet/corefx/issues/14691)

### System.Net.NetworkInformation

#### Ping

##### Send/SendAsync/SendPingAsync
* Affected platforms: UWP
* Description: The UWP implementation of Ping.Send* APIs throws `PlatformNotSupportedException` due to missing Windows OS support for ICMP from AppContainer processes.

Details: [issue #19583](https://github.com/dotnet/corefx/issues/19583)

### System.Net.WebSockets.Client

#### ClientWebSocket

##### SendAsync
* Affected platforms: UWP
* Description: The UWP implementation of ClientWebSocket buffers the entire message before it can pass it to the underlying WinRT MessageWebSocket. This is due to missing support for sending partial messages in WinRT. This is a behavior difference from .NET Framework and .NET Core.

Details: [issue #22053](https://github.com/dotnet/corefx/issues/22053)

### System.Security.Cryptography

#### SignedXml is missing constants defining SHA2 related algorithms
* Affected platforms: all except Desktop >= 4.6.2 and nuget packages released before mentioned change.
* Workaround: Use hard-coded specification strings
* Motivation: Members were removed in order to make System.Security.Crytography.Xml work on netstandard. Constants must be backported on Desktop in order to add them back.
* Related changes: https://github.com/dotnet/corefx/pull/19189

#### SignedXml will not be able to find public key for DSA certificates
* Affected platforms: all except Desktop
* Workaround: Find key for DSA certificate manually and use key directly
* Motivation: Members were removed in order to make System.Security.Crytography.Xml work on netstandard.
* Affected APIs:
    - `bool SignedXml.CheckSignature(X509Certificate2 certificate, bool verifySignatureOnly)`
    - (protected) `virtual SignedXml.AsymmetricAlgorithm GetPublicKey()`
    - `bool SignedXml.CheckSignatureReturningKey(out AsymmetricAlgorithm signingKey)`
* Related changes: https://github.com/dotnet/corefx/pull/19189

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
* System.Net.Mail.SmtpClient - https://github.com/terrajobst/platform-compat/blob/master/docs/DE0005.md
