# Object and Mapping Extensions

General object helpers and `ToDto` live in `Avalon.Base.Extension.Types`. Direct `Map` methods live in `Avalon.Base.Extension.Types.ObjectExtensions`.

## Check values and convert to text

| Methods | Behavior |
| --- | --- |
| `IsNull`, `IsNotNull` | Treat both null and DBNull.Value as null-like values. |
| `ToString(defaultValue)` | Return the fallback for null-like values; otherwise convert and trim the result. |
| `ToSafeString` | Return an empty string for null-like values; optionally remove carriage returns and line feeds. |
| `ToLowerString`, `ToUpperString` | Convert the object's text using current-culture casing; null-like values become empty strings. |
| `IsDictionary`, `IsList`, `IsGenericList` | Recognize the implementations checked by these helpers. `IsGenericList` includes dictionaries; these are not universal tests for all collection interfaces. |

```csharp
using System;
using Avalon.Base.Extension.Types;

object value = DBNull.Value;
bool missing = value.IsNull();       // true
string label = value.ToString("Unknown"); // "Unknown"
```

## Map matching properties

```csharp
using Avalon.Base.Extension.Types;
using Avalon.Base.Extension.Types.ObjectExtensions;

var source = new { Id = 42, Name = "Avalon" };
UserDto? mapped = source.Map<UserDto>();
UserDto? dto = source.ToDto<UserDto>();
// Both results have Id = 42 and Name = "Avalon".

public sealed class UserDto
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
}
```

`Map<T>()` caches a compiled mapper for each source and target type pair. `ToDto<T>()` delegates to that mapper.

The mapper:

- Matches public instance properties by name, ignoring case.
- Reads public getters and writes public setters; indexers are excluded.
- Copies only properties whose source type is assignable to the target property type.
- Requires a public parameterless constructor for a new reference-type target.
- Returns default for a null source.

It does not recursively map nested objects or convert strings to numbers. Reference properties are assigned as references. If the source type is already assignable to the target type, it returns the original source value, so a reference-type result can be the same object.

## Map through JSON

| Method | Behavior |
| --- | --- |
| `MapUsingJson<T>()` | Serialize and deserialize with case-insensitive property matching and null properties omitted. |
| `ToDtoUsingJson<T>()` | Convenience wrapper for `MapUsingJson<T>()`. |
| `Map<T>(JsonSerializerOptions)` | Map using the supplied JSON serialization options. |
| `ToDto<T>(JsonSerializerOptions)` | Convenience wrapper for the options-based JSON mapping overload. |
| `Copy<T>()` | Serialize and deserialize using default System.Text.Json options. |

JSON mapping follows the serializer's rules for supported types and converters. It can throw for unsupported values, cycles, invalid target construction, or incompatible JSON. `Copy<T>` is a serialization-based copy; it does not preserve every kind of object state or reference identity.

For serialization examples, see [[JSON Extensions]]. Full signatures and source links are in [[API Reference]].
