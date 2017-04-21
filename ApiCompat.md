### List of behavioral changes/compat breaks and deprecated/legacy APIs

When editing this file, please do not delete pre-existing content. If you don't like it, make a comment, but do NOT DELETE it.
It is honor system. There are no PRs, anyone on GitHub can edit our wiki docs.

The content will serve as database for platform-compat tool
TODO: Add all entries from https://github.com/terrajobst/platform-compat/issues/21

# Behavioral changes across platforms (compat breaks)

#### System.Collections.Generic.ConcurrentDictionary<T>.ctor(...)
* Affected platforms: Desktop
* Description: APIs on Desktop throw `NullReferenceException` - TODO better details = see [#18441](https://github.com/dotnet/corefx/pull/18441#issuecomment-294672821)

# Obsolete/Deprecated APIs

#### System.Collections.\* (non-generic)
* API: `System.Collections.*` (non-generic collections)
* Replacement: `System.Collections.Generic.*`
* Description:
  * Exclude interfaces, as they are still useful
  * Some tricky replacements e.g. indexer in dictionary throws
* Motivation: Generic classes are just easier to use due to strong typing.

#### System.Security.SecureString
* API: `System.Security.SecureString`
* Replacement: N/A (you have to handcraft an encrypted string yourself)
* Motivation: Unencrypted on all platforms except .NET Framework. The name suggests it is secure, but it is truly not - see [problems with SecureString](https://github.com/dotnet/apireviews/tree/master/2015/07-14-securestring#problems-with-securestring)

#### System.Security.Permissions
* API: `System.Security.Permissions`
* Replacement: N/A - Remove usage
* Motivation: This represents the older CAS security model which isn't used any longer in .NET.

### Networking

#### System.Net.\*WebRequest
* API: `System.Net.*WebRequest`
* Replacement: `System.Net.HttpClient`
* Motivation: `HttpClient` is the newer, better API. `*WebRequest` is on life-support only (i.e. only critical fixes, no new improvements, enhancements) - TODO: Verify with NCL (@karelz)

#### System.Net.WebClient
* API: `System.Net.WebClient`
* Replacement: `System.Net.HttpClient`
* Motivation: `HttpClient` is the newer, better API. `WebClient` is on life-support only (i.e. only critical fixes, no new improvements, enhancements) - TODO: Verify with NCL (@karelz)

#### System.Net.Mail.SmptClient
* API: `System.Net.Mail.SmptClient`
* Replacement: [MailKit](https://github.com/jstedfast/MailKit) or other libraries
* Motivation: `SmtpClient` does not support many modern protocols. It is compat-only. It's great for one off emails from tools, but does not scale to modern requirements of the protocol.
* Details: Not a 1:1 replacement
