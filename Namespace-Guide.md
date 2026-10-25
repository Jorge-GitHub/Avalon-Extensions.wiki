# Namespace Guide

The current public namespace prefix is **`Avalon.Base.Extension`**, with singular `Extension`. Import names must match the source exactly. Choosing plural `Extensions` for a future release would require a coordinated API rename.

## Namespace map

| Namespace | Main features | Guide |
| --- | --- | --- |
| `Avalon.Base.Extension.Types` | General strings and conversions, object helpers, JSON serialization, currency formatting, enum parsing, hashes. | [[String Extensions]], [[Object and Mapping Extensions]], [[JSON Extensions]] |
| `Avalon.Base.Extension.Types.StringExtensions` | Email and phone helpers, normalization, formatting, encoding, AES helpers. | [[String Extensions]], [[Encoding and Hashing]] |
| `Avalon.Base.Extension.Types.ObjectExtensions` | `Map<T>`, `MapUsingJson<T>`. | [[Object and Mapping Extensions]] |
| `Avalon.Base.Extension.Types.DateTimeExtensions` | DateTime calendar and conversion helpers. | [[Date and Time Extensions]] |
| `Avalon.Base.Extension.Types.DateTimeOffsetExtensions` | DateTimeOffset UTC and precision helpers. | [[Date and Time Extensions]] |
| `Avalon.Base.Extension.Types.IntegerExtensions` | Integer negation and positive-value fallback. | [[Numeric and Boolean Extensions]] |
| `Avalon.Base.Extension.Types.DecimalExtensions` | Decimal negation. | [[Numeric and Boolean Extensions]] |
| `Avalon.Base.Extension.Types.DoubleExtensions` | Double negation. | [[Numeric and Boolean Extensions]] |
| `Avalon.Base.Extension.Types.BooleanExtensions` | Boolean readability helpers. | [[Numeric and Boolean Extensions]] |
| `Avalon.Base.Extension.Types.EnumExtensions` | Enum list conversions. | [[Enum and Reflection Extensions]] |
| `Avalon.Base.Extension.Types.TypeExtensions` | Type and PropertyInfo inspection. | [[Enum and Reflection Extensions]] |
| `Avalon.Base.Extension.Collections` | Generic arrays, lists, enumerables, dictionaries. | [[Collection Extensions]] |
| `Avalon.Base.Extension.Collections.ArrayExtensions` | Non-generic Array helpers. | [[Collection Extensions]] |
| `Avalon.Base.Extension.Collections.ArrayListExtensions` | ArrayList helpers. | [[Collection Extensions]] |
| `Avalon.Base.Extension.Data` | DataSet, DataTable, DataRow mapping, column reads, SQL parameters. | [[Data Extensions]] |
| `Avalon.Base.Extension.Data.Conversion` | DataRow conversions with default values. | [[Data Extensions]] |
| `Avalon.Base.Extension.System` | The static `GuidId.NewId` helper. | [[Enum and Reflection Extensions]] |
| `Avalon.Base.Extension.System.Text` | StringBuilder helpers. | [[StringBuilder Extensions]] |
| `Avalon.Base.Extension.System.Text.JsonTypes` | JsonDocument, JsonElement, and JsonObject helpers. | [[JSON Extensions]] |
| `Avalon.Base.Extension.System.IO` | File, path, and directory helpers. | [[File and Directory Extensions]] |
| `Avalon.Base.Extension.System.Net` | HTTP request, response, payload, and implementation-key helpers. | [[HTTP Extensions]] |

## When a method is missing

1. Check the receiver type and method casing in the [[API Reference]]. The current serialization method is `ToJson`, and the DTO helper is `ToDto`.
2. Import the namespace listed for that class.
3. Confirm your application references the expected library version.

An instance method takes precedence over an extension method with the same signature. In particular, `JsonElement.TryGetProperty` is an existing case-sensitive instance method. To use this library's case-insensitive helper, call `JsonElementExtensions.TryGetProperty(element, name, out value)` explicitly. See [[JSON Extensions]].
