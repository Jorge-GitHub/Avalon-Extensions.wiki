# Date and Time Extensions

Use `Avalon.Base.Extension.Types.DateTimeExtensions` for DateTime helpers and `Avalon.Base.Extension.Types.DateTimeOffsetExtensions` for DateTimeOffset helpers.

## Calendar helpers

```csharp
using System;
using Avalon.Base.Extension.Types.DateTimeExtensions;

DateTime date = new DateTime(2026, 5, 17);

DateTime first = date.FirstDayOfMonth(); // 2026-05-01 at midnight
DateTime last = date.LastDayOfMonth();   // 2026-05-31 at midnight
int days = date.DaysInMonth();          // 31
bool weekend = date.IsWeekend();        // true
bool leapYear = date.IsLeapYear();      // false
```

| Methods | Behavior |
| --- | --- |
| `IsToday` | Compares the date portion with the machine's `DateTime.Today`. |
| `DaysInMonth`, `IsLeapYear` | Inspect the value's month and year. |
| `FirstDayOfMonth`, `LastDayOfMonth` | Create a new DateTime at midnight with unspecified Kind. The last day is not the final instant of the month. |
| `IsMonday` through `IsSunday` | Check the corresponding day of the week. |
| `IsWeekend`, `IsWeekday` | Treat Saturday and Sunday as weekends. |
| `IsDefaultValue` | Compare with `default(DateTime)`. |

## DateTime conversion

`ToISOString()` defaults to `DateTimeKind.Unspecified` and formats `yyyy-MM-ddTHH:mm:ss.fff` without a time-zone suffix.

The overload taking a Kind has implementation-specific formatting:

- `Unspecified`: no time-zone suffix.
- `Local`: formats the value with `zzz`; it does not first call `ToLocalTime()`.
- `Utc`: calls `ToUniversalTime()` and formats with `z`, rather than emitting a literal `Z`.

Choose the formatting your receiving system expects; the method name does not guarantee a particular round-trip wire format.

`ToDateTimeOffset` extends nullable DateTime. It returns null for null, treats an unspecified Kind as UTC, and normalizes other values to UTC.

```csharp
using System;
using Avalon.Base.Extension.Types.DateTimeExtensions;

DateTime? source = new DateTime(2026, 5, 17, 12, 0, 0, DateTimeKind.Unspecified);
DateTimeOffset? utc = source.ToDateTimeOffset(); // 2026-05-17 12:00:00 +00:00
```

## DateTimeOffset helpers

| Method | Behavior |
| --- | --- |
| `FirstDayOfMonth` | Creates the first day from the clock reading. The current implementation attaches the machine's local offset rather than preserving the source offset. |
| `ToUniversalTimeSafe` | Converts a nullable value to UTC; null stays null. |
| `ToUtcFromDataSet` | Keeps the clock reading and re-labels its offset as UTC. Nullable and non-nullable overloads are available. |
| `ToMicrosecondCeiling` | Converts to UTC and rounds upward to a whole microsecond, leaving an aligned instant unchanged. Nullable overload available. |

### Repair a UTC marker lost through a DataSet

Use `ToUtcFromDataSet` only when the clock reading was already UTC and a DataSet boundary incorrectly attached a local offset. It changes the represented instant; it is not ordinary time-zone conversion.

```csharp
using System;
using Avalon.Base.Extension.Types.DateTimeOffsetExtensions;

var readFromDataSet = new DateTimeOffset(2026, 5, 17, 4, 3, 0, TimeSpan.FromHours(-5));
DateTimeOffset repaired = readFromDataSet.ToUtcFromDataSet();
// 2026-05-17 04:03:00 +00:00

DateTimeOffset converted = readFromDataSet.ToUniversalTime();
// 2026-05-17 09:03:00 +00:00
```

### Round a cursor to microsecond precision

```csharp
using System;
using Avalon.Base.Extension.Types.DateTimeOffsetExtensions;

var instant = new DateTimeOffset(2026, 5, 17, 12, 0, 0, TimeSpan.Zero).AddTicks(1);
DateTimeOffset rounded = instant.ToMicrosecondCeiling();
// 2026-05-17 12:00:00.000001 +00:00
```

One microsecond is ten .NET ticks. Rounding up can be useful before storing a cursor in a system with microsecond precision; values at the maximum representable date can overflow when rounded.

See [[API Reference]] for signatures and [[Data Extensions]] for data-row mapping.
