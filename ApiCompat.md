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

Want to add something new? Please copy and paste this section:

```Markdown
### <Description of the API>

#### Motivation

*Placeholder: Why should the API be deprecated?*

#### Replacement

*Placeholder: What are the placements?*
```

#### System.Collections.\* (non-generic)

[Incorporated](https://github.com/terrajobst/platform-compat/blob/master/docs/DE0006.md)

#### System.Security.SecureString

[Incorporated](https://github.com/terrajobst/platform-compat/blob/master/docs/DE0001.md)

#### System.Security.Permissions

[Incorporated](https://github.com/terrajobst/platform-compat/blob/master/docs/DE0002.md)

### Networking

#### System.Net.\*WebRequest

[Incorporated](https://github.com/terrajobst/platform-compat/blob/master/docs/DE0003.md)

#### System.Net.WebClient

[Incorporated](https://github.com/terrajobst/platform-compat/blob/master/docs/DE0004.md)

#### System.Net.Mail.SmptClient

[Incorporated](https://github.com/terrajobst/platform-compat/blob/master/docs/DE0005.md)

