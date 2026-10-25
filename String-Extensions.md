# String Extensions

General string helpers live in `Avalon.Base.Extension.Types`. Formatting, email, phone, and normalization helpers also use `Avalon.Base.Extension.Types.StringExtensions`.

## Clean up and format values

```csharp
using Avalon.Base.Extension.Types;
using Avalon.Base.Extension.Types.StringExtensions;

string clean = "  Avalon\r\n".ToSafeTrim(removeBreaks: true); // "Avalon"
string padded = "42".AppendFront("0", 5);                  // "00042"
string preview = "Hello world".Truncate(5);                // "Hello..."
string normalized = "  ACTIVE  ".NormalizeToLowerValue();  // "active"
string slug = "Order #42".Sanitize("-");                   // "Order--42"
```

| Methods | Behavior |
| --- | --- |
| `IsNullOrEmpty`, `IsNotNullOrEmpty` | Treat null, empty, and whitespace-only strings as empty. |
| `ToEmptyStringIfNull`, `ToSafeString` | Return an empty string for empty inputs; optionally remove carriage returns and line feeds. |
| `ToSafeTrim`, `ToTrimmedOrDefault`, `ToTrimOrNull`, `SafeTrim` | Trim values with different null and empty-input handling. `SafeTrim` leaves whitespace-only input unchanged. |
| `NormalizeValue`, `NormalizeToLowerValue` | Trim nonempty text and optionally lowercase it using invariant casing; otherwise return the supplied default. |
| `NormalizeUri` | Trim, remove trailing slashes, and lowercase the entire string. It does not parse or validate a URI. |
| `LimitLength`, `GetFirst`, `GetLast` | Return bounded portions of text. Supply nonnegative lengths. |
| `AppendFront` | Repeatedly prepend text until the requested length is reached or exceeded. Use nonempty padding text. |
| `Truncate` | Keep the requested number of characters and append a suffix when truncation occurs. The suffix is additional to `maxLength`. |
| `SplitByBlocks` | Split text into a list of blocks; nonpositive block sizes return an empty list. |
| `Reverse`, `ToTitleCase`, `WordCount` | Reverse characters, use current-culture title casing, or count segments split by spaces, periods, and question marks. |
| `Remove`, `Replace`, `RemoveNonASCIICharacters`, `RemoveBetweenTags` | Remove or replace text, strip non-ASCII characters, or remove text between the last matching delimiters. |
| `Sanitize` | Replace every character outside ASCII letters and digits. Replacement characters are not collapsed into a single separator. |

`NormalizeUri` lowercases paths and queries as well as hosts. Use it only where that normalization matches your application's URI semantics.

The `Replace(..., IgnoreCase: true)` implementation treats `oldValue` as a regular expression. The case-insensitive `Remove` overload uses that same behavior.

## Compare and validate

```csharp
using Avalon.Base.Extension.Types;
using Avalon.Base.Extension.Types.StringExtensions;

bool whitespaceIsEmpty = "  ".IsNullOrEmpty();             // true
bool same = "Avalon".EqualsIgnoreCase("AVALON");           // true
bool contains = "Avalon Extensions".ContainsOrdinalIgnoreCase("EXT"); // true
bool validEmail = "name@example.com".IsAValidEmail();     // true
bool invalidEmail = "name".IsNotAValidEmail();             // true
```

Other checks include `NotEquals`, `IsAnInteger`, `IsADecimal`, `IsNumeric`, `ISABoolean`, `IsAllUpperCase`, and `IsAllLowerCase`. `IsNumeric` matches digits only; signs and decimal separators do not match. The uppercase and lowercase checks accept ASCII letters only.

Email checks reject leading or trailing whitespace and require a host with at least two nonempty dot-separated labels. They check address syntax without contacting a mail server.

## Convert with a fallback

```csharp
using System;
using Avalon.Base.Extension.Types;

int count = "invalid".ToInteger(10);                  // 10
long id = "42".ToLong();                             // 42
bool enabled = "true".ToBoolean(false);              // true
DateTime date = "invalid".ToDateTime(DateTime.MinValue); // DateTime.MinValue
```

Conversion methods include `ToInteger`, `ToIntegerOrDefault`, `ToLong`, `ToDecimal`, `ToDecimalOrDefault`, `ToDecimalFromCurrency`, `ToBoolean`, and `ToDateTime`. JSON string conversion is covered in [[JSON Extensions]].

`ToDateTime()` without a fallback uses `DateTime.Parse` and can throw. Decimal and currency helpers mix current-culture checks or formatting with invariant parsing, so verify behavior for the cultures your application accepts. `ToDecimalOrDefault` currently returns null on a failed parse even if a non-null default was supplied.

`Evaluate` uses `DataTable.Compute` and casts the result directly to decimal; expression syntax or a result of another numeric type can cause an exception.

## Phone numbers

```csharp
using Avalon.Base.Extension.Types.StringExtensions;

string? digits = "(404) 555-0100".ToDigits();            // "4045550100"
string formatted = "4045550100".ToPhoneNumber();        // "(404) 555-0100"
string? international = "4045550100".ToE164PhoneNumber(); // "+14045550100"
```

`ToPhoneNumber` handles 7-digit, 10-digit, and 11-digit values beginning with `1`. `ToE164PhoneNumber` assumes country code `1` for a 10-digit value and prefixes `+` for values containing 11 to 15 digits. These helpers format digits; they do not verify that a phone number is assigned or valid for a country.

`GetOrCreateNewId` keeps a nonblank identifier or generates a GUID string. Pass `removeHyphens: true` to remove hyphens from either an existing or generated identifier.

## Existing implementation limitations

| Method | Current limitation |
| --- | --- |
| `ToBytes` | Returns null for nonempty strings and can throw for null. Use an explicit encoding such as `Encoding.UTF8.GetBytes` when converting text. |
| `Format` | Its guard returns an empty string for ordinary nonempty format strings. Use `string.Format` or interpolation. |
| `EqualsIfNotNull` | Its condition does not compare ordinary nonempty strings. Use `EqualsIgnoreCase` or `string.Equals`. |
| `RemoveLastIndexOf(char)` | Ignores the supplied character, searches for a comma, and removes the suffix from that position. It can throw when no comma exists. |

See [[API Reference]] for all overloads and source links, and [[Encoding and Hashing]] for the encoding and hash helpers.
