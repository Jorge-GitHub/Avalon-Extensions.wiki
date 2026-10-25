# JSON Extensions

Object serialization and JSON string conversion use `Avalon.Base.Extension.Types`. JsonDocument, JsonElement, and JsonObject helpers use `Avalon.Base.Extension.System.Text.JsonTypes`.

## Serialize and deserialize objects

```csharp
using Avalon.Base.Extension.Types;

var source = new { Id = 42, Name = "Avalon", Note = (string?)null };
string json = source.ToJson(); // {"Id":42,"Name":"Avalon"}
string withNull = source.ToJson(ignoreNull: false);
// {"Id":42,"Name":"Avalon","Note":null}

User? user = "{\"id\":42,\"name\":\"Avalon\"}".ToObject<User>();
User? invalid = "invalid-json".ToObjectSafe<User>(); // null

public sealed class User
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
}
```

| Method | Behavior |
| --- | --- |
| `ToJson()` | Serialize with System.Text.Json, omitting null properties. A null-like receiver returns an empty string. |
| `ToJson(bool ignoreNull)` | Choose whether null properties are omitted. |
| `ToJson(JsonSerializerOptions)` | Use explicit serializer options. |
| `ToObject<T>()` | Deserialize into a reference type. Property matching ignores case by default; malformed input can throw. |
| `ToObject<T>(JsonSerializerOptions)` | Deserialize with explicit options. |
| `ToObjectSafe<T>()` and the options overload | Return null when the input is empty or deserialization throws. |

See [[Object and Mapping Extensions]] for `Copy`, `Map`, and `ToDto`.

## Parse JSON documents and elements

```csharp
using System.Text.Json;
using Avalon.Base.Extension.System.Text.JsonTypes;

using JsonDocument? document = "{\"enabled\":true}".TryParsePayload();
JsonElement fallback = "invalid-json".ToParseJsonElementOrEmptyObject(); // {}
JsonElement element = "{\"Name\":\"Avalon\",\"enabled\":\"true\"}"
    .ToParseJsonObjectElementOrEmptyObject();

string? name = element.GetPropertyValueAsString("name"); // "Avalon"
bool? enabled = element.GetPropertyValueAsBoolean("ENABLED"); // true
```

- `TryParsePayload` returns a JsonDocument or null for blank or malformed input. Dispose a returned document after use.
- `ToParseJsonElementOrEmptyObject` uses `{}` for empty or malformed input. Valid JSON arrays and primitive values are retained.
- `ToParseJsonObjectElementOrEmptyObject` also replaces valid non-object roots with `{}`.
- `ToParseJsonElementOrDefault` accepts explicit fallback JSON. The fallback must itself be valid JSON.

Element parsing helpers return cloned elements, so the returned values do not depend on an undisposed JsonDocument.

## Read JsonElement properties

| Method | Matching and accepted values |
| --- | --- |
| `GetPropertyValueAsString` | Case-insensitive property names; strings are returned as text and other JSON kinds as their textual value. Missing properties return null. |
| `GetPropertyValueAsBoolean` | Case-insensitive names; accepts JSON booleans and parseable boolean strings. Otherwise null. |
| `GetPropertyValueAsDateTimeOffset` | Uses the case-insensitive string reader and DateTimeOffset.TryParse. Otherwise null. |
| `GetPropertyValueAsStringStrict` | Case-sensitive names; only JSON strings. Otherwise null. |
| `GetPropertyValueAsInt`, `GetPropertyValueAsDecimal` | Case-sensitive names; only JSON numbers convertible to the requested numeric type. Otherwise null. |
| `GetLimit(defaultLimit, maxLimit)` | Reads a case-sensitive numeric `limit` and clamps it to 1 through maxLimit. Missing or invalid input returns defaultLimit unchanged. Supply maxLimit of at least 1. |
| `GetArgumentsJson` | Return raw JSON, or `{}` for undefined or null elements. |
| `ReadArgumentsJson` | Read an object property or a string containing an object. Invalid or non-object string contents become `{}`. |

The library also defines a case-insensitive `TryGetProperty` extension. Because JsonElement already has an instance method with that name and signature, use an explicit static call to select this library's behavior:

```csharp
using System.Text.Json;
using Avalon.Base.Extension.System.Text.JsonTypes;

JsonElement element = "{\"Name\":\"Avalon\"}".ToParseJsonObjectElementOrEmptyObject();
bool found = JsonElementExtensions.TryGetProperty(element, "name", out JsonElement property);
// found = true; property.GetString() = "Avalon"
```

The explicit helper and `ReadArgumentsJson` expect an object root. The ordinary instance call `element.TryGetProperty(...)` remains case-sensitive.

## Edit JsonObject metadata

```csharp
using Avalon.Base.Extension.System.Text.JsonTypes;

if ("{\"Name\":\"Old\"}".TryParseMetadata(out var metadata) && metadata is not null)
{
    metadata.SetJsonString("name", "Avalon"); // Updates the existing Name property.
    string? name = metadata.GetPropertyValueAsString("NAME"); // "Avalon"
}
```

`TryParseMetadata` accepts object roots only. `SetJsonString`, `GetPropertyNode`, `GetPropertyValueAsString`, and `GetPropertyValueAsBoolean` match property names ignoring case. Setting an existing property preserves its original spelling. Non-string values read as strings are represented as JSON text.

## Order JSON object properties

```csharp
using System.Text.Json;
using Avalon.Base.Extension.System.Text.JsonTypes;

JsonElement value = "{\"b\":2,\"a\":{\"d\":4,\"c\":3}}"
    .ToParseJsonObjectElementOrEmptyObject();
string ordered = value.ToCanonicalJson();
// {"a":{"c":3,"d":4},"b":2}
```

`ToCanonicalJson` recursively sorts object properties using ordinal ordering and removes formatting whitespace. Array order is preserved, and an undefined element becomes `null`. This describes the helper's ordering behavior, not conformance to a separate canonical-JSON standard.

Route argument replacement is covered in [[HTTP Extensions]]. See [[API Reference]] for full signatures and source links.
