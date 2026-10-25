# Getting Started

Avalon Extensions currently targets **.NET 10**. Use a .NET 10 SDK and an application targeting `net10.0` or a compatible framework.

## Reference the source project

Clone the project:

```shell
git clone https://github.com/Jorge-GitHub/Avalon-Extensions.git
```

From your application's project directory, add a reference to the library. Replace `<path-to-Avalon-Extensions>` with the checkout location:

```shell
dotnet add reference "<path-to-Avalon-Extensions>/src/Avalon.Base.Extension/Avalon.Base.Extension/Avalon.Base.Extension.csproj"
```

The library project includes Windows post-build copy commands targeting `C:\Repos\Libraries` and an optional import from an Avalon.Libraries checkout. Review the build setup in [[Contributing]] before building on another machine.

The project declares the package ID `net.AvalonTeam.Base.Extensions`. These instructions use a source reference and do not assume a matching version is available on a public package feed.

## Try the extensions

The following is a complete console application example:

```csharp
using System;
using Avalon.Base.Extension.Types;
using Avalon.Base.Extension.Types.StringExtensions;
using Avalon.Base.Extension.Types.DateTimeExtensions;

string padded = "42".AppendFront("0", 5);
bool validEmail = "name@example.com".IsAValidEmail();
DateTime lastDay = new DateTime(2026, 5, 17).LastDayOfMonth();
string json = new { Name = "Avalon", Enabled = true }.ToJson();

Console.WriteLine(padded);                       // 00042
Console.WriteLine(validEmail);                   // True
Console.WriteLine(lastDay.ToString("yyyy-MM-dd")); // 2026-05-31
Console.WriteLine(json); // {"Name":"Avalon","Enabled":true}
```

## Choose imports by feature

The library has several namespaces. `Avalon.Base.Extension.Types` contains general string conversions and JSON serialization; email and phone helpers live under `Avalon.Base.Extension.Types.StringExtensions`.

Use the [[Namespace Guide]] rather than assuming a source folder has the same name as its namespace. For example, numeric currency formatting lives in `Avalon.Base.Extension.Types`.

## Find more examples

- Browse the feature guides from [[Home]].
- Use the [[API Reference]] for the public signatures and links to their implementations.
- Explore the [unit tests](https://github.com/Jorge-GitHub/Avalon-Extensions/tree/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension.UT) for additional scenarios.
