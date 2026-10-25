# Numeric and Boolean Extensions

## Format currency

Currency methods live in `Avalon.Base.Extension.Types` and accept the current culture, a culture name, or a CultureInfo instance.

```csharp
using Avalon.Base.Extension.Types;

string fromCents = 12345.ToCurrency("en-US"); // "$123.45"
string fromDecimal = 123.45m.ToCurrency("en-US"); // "$123.45"
string fromDouble = 123.45d.ToCurrency("en-US"); // "$123.45"
```

The integer overload treats its value as **hundredths of a currency unit** and divides by 100. Decimal and double overloads format their value directly.

String currency helpers, including `FormatToCurrency`, `ToDecimalFromCurrency`, and `RemoveNoneNumericValues`, are described in [[String Extensions]]. They use culture-dependent parsing or formatting; they are not general currency conversion methods.

## Negate numbers and normalize integers

```csharp
using Avalon.Base.Extension.Types.IntegerExtensions;
using Avalon.Base.Extension.Types.DecimalExtensions;
using Avalon.Base.Extension.Types.DoubleExtensions;

int negative = 5.Negate();              // -5
decimal reversed = (-12.5m).Negate();  // 12.5
double opposite = 2.5d.Negate();        // -2.5
int pageSize = (-1).NormalizePositive(25); // 25
```

`NormalizePositive(defaultValue = 0)` returns the original integer only when it is greater than zero. It returns the supplied fallback for zero or a negative value; the fallback itself is not validated.

`Negate` multiplies by -1. Integer arithmetic retains the normal overflow considerations for the minimum integer value.

## Express boolean checks

```csharp
using Avalon.Base.Extension.Types.BooleanExtensions;

bool enabled = true;
bool isTrue = enabled.IsTrue();       // true
bool isFalse = enabled.IsFalse();     // false
bool isNotTrue = enabled.IsNotTrue(); // false
```

These extend non-nullable bool. `IsTrue` returns the value; `IsFalse` and `IsNotTrue` return its negation.

See [[API Reference]] for overloads and source links.
