# Enum and Reflection Extensions

## Convert enum values

Enum parsing and descriptions live in `Avalon.Base.Extension.Types`. Enum list conversions live in `Avalon.Base.Extension.Types.EnumExtensions`.

```csharp
using System.ComponentModel;
using Avalon.Base.Extension.Types;

Status active = "active".ToEnumSafe(Status.Unknown);   // Status.Active
Status fallback = "invalid".ToEnumSafe(Status.Unknown); // Status.Unknown
Status known = ((Status)99).OrDefaultIfUndefined(Status.Unknown); // Status.Unknown
string label = Status.Active.GetDescription(); // "Ready to use"

public enum Status
{
    Unknown = 0,
    [Description("Ready to use")]
    Active = 1
}
```

| Method | Behavior |
| --- | --- |
| `ToEnum<T>` | Parse text ignoring case; invalid nonblank values can throw. Object overloads parse the receiver's string representation. |
| `ToEnum<T>(defaultValue)` | Use a fallback for empty string input or a null object, depending on the overload. It does not catch an invalid nonblank value. |
| `ToEnumSafe<TEnum>` on string | Return a parsed, defined enum member or the supplied fallback. |
| `ToEnumSafe<TEnum>` on int | Check whether an integer is defined and return it or the fallback. It is intended for compatible int-backed enums; underlying-type mismatches can throw. |
| `OrDefaultIfUndefined` | Return the original value only if Enum.IsDefined accepts it. A flags combination without its own declared member can fall back. |
| `GetDescription` | Return a DescriptionAttribute value or an empty string when a declared member lacks one. Undefined values can fail the member lookup. |
| `ToListString` | Convert a nonempty list to member-name strings; a null or empty list returns null. |
| `ToDistinctInt16Values` | Convert an enum sequence to distinct short values, or null for a null or empty sequence. Values outside Int16 range can throw. |

## Inspect collection types

```csharp
using System;
using System.Collections.Generic;
using System.Reflection;
using Avalon.Base.Extension.Types.TypeExtensions;

Type? itemType = typeof(List<string>).GetElementTypeFromCollection(); // typeof(string)
PropertyInfo property = typeof(Container).GetProperty(nameof(Container.Items))!;
bool collection = property.IsACollection(); // true
Type? propertyItemType = property.GetElementTypeFromCollection(); // typeof(string)

public sealed class Container
{
    public List<string> Items { get; set; } = new();
}
```

`GetElementTypeFromCollection` checks implemented generic IEnumerable interfaces and then several non-generic collection patterns. An unrecognized type returns null even though the original return annotation is non-nullable.

`PropertyInfo.IsACollection` checks whether the property's type namespace is exactly `System.Collections.Generic`. It is a limited heuristic, not a test for every array, enumerable, or custom collection type.

## Generate an identifier

`GuidId` is a static helper in `Avalon.Base.Extension.System`, rather than an extension method:

```csharp
using Avalon.Base.Extension.System;

string compact = GuidId.NewId();                  // 32 hexadecimal characters
string hyphenated = GuidId.NewId(removeHyphens: false); // Standard GUID format
```

See [[String Extensions]] for `GetOrCreateNewId` and [[API Reference]] for signatures and source links.
