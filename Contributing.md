# Contributing

Contributions to the library and its documentation are welcome. [Open an issue](https://github.com/Jorge-GitHub/Avalon-Extensions/issues) for a bug report, a proposed helper, or an unclear behavior.

## Build the library

Install a .NET 10 SDK and clone the [project repository](https://github.com/Jorge-GitHub/Avalon-Extensions).

The solution contains the library and its MSTest project:

```text
src/Avalon.Base.Extension/
  Avalon.Base.Extension.sln
  Avalon.Base.Extension/       Library
  Avalon.Base.Extension.UT/    Unit tests
```

Before building on another machine, review these repository-specific settings:

- `Avalon.Base.Extension.csproj` defines a `PostBuild` target using Windows `xcopy` commands and absolute `C:\Repos\Libraries` paths. Adapt that publishing step to your environment.
- `Directory.Build.props` optionally imports `Avalon.Libraries.props` from `AVALON_LIBRARIES` or `C:/Repos/Avalon.Libraries/` when that file exists.

From the project repository root:

```shell
dotnet restore src/Avalon.Base.Extension/Avalon.Base.Extension.sln
dotnet build src/Avalon.Base.Extension/Avalon.Base.Extension.sln
dotnet test src/Avalon.Base.Extension/Avalon.Base.Extension.sln
```

## Submit a library change

Describe the problem and the resulting behavior in a pull request. Follow the conventions of the surrounding code and add meaningful tests for new or changed behavior, including null values, empty inputs, conversions, and side effects where relevant.

Public names and namespaces are part of the API. A rename can require changes in consuming applications; keep documentation and examples aligned with the implementation.

## Edit the wiki locally

The wiki is a separate Git repository. A local layout can keep both repositories beside each other:

```text
Avalon-Extensions/
Avalon-Extensions.wiki/
```

Clone and edit the wiki:

```shell
git clone https://github.com/Jorge-GitHub/Avalon-Extensions.wiki.git
cd Avalon-Extensions.wiki
```

Each Markdown file becomes a wiki page. `Home.md` is the landing page, `_Sidebar.md` supplies navigation, and `_Footer.md` supplies the shared footer. Links such as `[[Getting Started]]` point to other wiki pages.

Commit and push changes from the wiki checkout. They publish to the Wiki tab independently of the project's source-code commits. Write access to the wiki is required.

## Keep documentation accurate

When changing an API, update its feature guide, examples, namespace map, and [[API Reference]]. Update the source baseline recorded on [[Home]] when refreshing documentation for a newer commit.

Document observed behavior and limitations. In particular, a method name containing `Safe` does not by itself guarantee validation, sanitization, or exception handling.
