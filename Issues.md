Part of [[New contributor Docs]], read first **[Motivation, goals, rules](https://github.com/dotnet/corefx/wiki/New-contributor-Docs#motivation-goals-rules)**

### Main page section content

This text will replace [Issue Guide](https://github.com/dotnet/corefx/blob/master/README.md#issue-guide) section on main page:

One the ways you can contribute is to find open issues and work on resolving them.
You can discover available issues by executing a query on the [issues section](https://github.com/dotnet/corefx/issues) of the project.

Below is a list of the labels that you can use in the query:

* issue - The item is an issue.
* open - The item is open and requires work.
* up-for-grabs - The item is available and can be selected.
* api-needs-work - The API requires work.
* easy - This should be an easy fix and is probable the best starting point for new contributors.
* test-enhancement - Tests are missing or need to be updated.

See below an example query for finding issues that are open, up for grabs, api needs work with no assignee. 

QUERY [is:issue is:open label:up-for-grabs no:assignee -label:api-needs-work](https://github.com/dotnet/corefx/issues?utf8=%E2%9C%93&q=is%3Aopen%20label%3Aup-for-grabs%20-label%3Aapi-needs-work%20no%3Aassignee)

If you don't feel comfortable with constructing and typing the query in the issues search box you can use GitHub's GUI.
Click on the labels dropdown in the issues page and select from the available labels.

![](https://raw.githubusercontent.com/haralabidis/FirstTimeContributors/master/Assets/7-IssueLabels.png)  


TODO

# Notes, ideas

Some of them might flow into the main page section, some of them may form new documentation pages linked from the main page section or from other docs.

## Existing docs

These docs may need updates:
  * [CoreFX repo issue guide](https://github.com/dotnet/corefx/blob/master/Documentation/project-docs/issue-guide.md)
  * [How we triage](https://github.com/dotnet/corefx/blob/master/Documentation/project-docs/triage.md)

## New content ideas
  * Issue guide
    * .NET Core product areas, various repos - https://github.com/dotnet/core/blob/master/README.md
      * Note: Setup lives in CLI repo (not core-setup)
  * API review process
    * Adding APIs is hard: see HashCode example: https://twitter.com/terrajobst/status/799428189386747904
    * Which APIs belong / don't belong into CoreFX: https://github.com/dotnet/corefx/issues/18159#issuecomment-293105964
  * Motivation for formal API reviews and updating top post: https://github.com/dotnet/corefx/issues/4805#issuecomment-276447967
