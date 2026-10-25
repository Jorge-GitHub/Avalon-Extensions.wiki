# Data Extensions

Use `Avalon.Base.Extension.Data` for ADO.NET containers and mapping. Use `Avalon.Base.Extension.Data.Conversion` for DataRow readers with fallback values.

## Check containers and read scalar values

| Receiver | Methods |
| --- | --- |
| DataSet | `HasData()`, `HasData(tableIndex)`, `IsEmpty()`, `IsEmpty(tableIndex)`. |
| DataTable | `HasData()`, `IsEmpty()`. |
| DataRowCollection | `HasRecords()`, `ToRows()`. |
| DataSet | `GetDataTableByNameSafe`, `GetNumberOfRowsOnTable`, `GetFirstValueOnTable`, `GetFirstValueOnTableAsInteger`. |
| DataSet | `GetFirstValueOnTheFirstTable`, `GetFirstValueOnTheFirstTableAsBoolean`, `GetFirstValueOnTheFirstTableAsLong`, `GetFirstValueOnDataSet`. |

DataSet `HasData()` checks whether any table has rows. Its indexed overload handles null, negative indexes, and indexes outside the table collection by returning false.

Several first-value and mapping helpers always use table zero after checking whether any table has data. If a later table has rows but table zero is empty, that general check does not establish that the first table can be read. Check `HasData(0)` when reading the first table.

## Map rows into objects

```csharp
using System.Collections.Generic;
using System.Data;
using Avalon.Base.Extension.Data;

var table = new DataTable("Users");
table.Columns.Add("Id", typeof(int));
table.Columns.Add("display_name", typeof(string));
table.Rows.Add(42, "Avalon");

List<UserRecord> users = table.ToObjects<UserRecord>();
// users[0].Id = 42; users[0].DisplayName = "Avalon"

public sealed class UserRecord
{
    public int Id { get; set; }
    public string DisplayName { get; set; } = string.Empty;
}
```

Mapping entry points include:

- `DataRow.ToObject<T>()` for one row.
- `List<DataRow>.ToObjects<T>()` and `DataTable.ToObjects<T>()` for multiple rows.
- `DataSet.ToObjects<T>()` for the first table.
- `ToObjectFromFirstUserFromDataTable<T>()` and `ToObjectFromFirstUserFromDataSet<T>()` for the first record. Those are the current method names, even for targets unrelated to users.

The target needs a public parameterless constructor and writable public properties. Column names match properties ignoring case; the fallback matching also ignores underscores, hyphens, and spaces. DBNull values leave the property's initialized value unchanged.

The mapper handles string, int, long, float, double, decimal, bool, enums, DateTime, and DateTimeOffset, including nullable versions of supported value types. Conversion errors can throw; unsupported target property types are not automatically converted. An unspecified DateTime mapped into DateTimeOffset is treated as UTC.

`ImportData` copies readable properties back into matching DataRow columns. Its overload taking a DataColumn and PropertyInfo handles one property. Validate the column types and conversions expected by your schema; this is not a general serializer for every property type.

## Read individual columns

```csharp
using System.Data;
using Avalon.Base.Extension.Data;
using Avalon.Base.Extension.Data.Conversion;

var table = new DataTable();
table.Columns.Add("Id", typeof(int));
table.Rows.Add(42);
DataRow row = table.Rows[0];

int id = row.ToInteger32("Id", -1);                  // 42
string nickname = row.ToString("Nickname", "Unknown"); // "Unknown"
bool hasAny = row.Contains(new[] { "Id", "Missing" }); // true
```

| Method | Behavior |
| --- | --- |
| `ToString`, `ToInteger32`, `ToBoolean` | Return the supplied fallback for a missing column or DBNull. Invalid nonempty conversions can throw. |
| `ToEnum<TEnum>` | Read text and use the safe enum parser with a fallback. |
| `ToTimeSpan` | Use the fallback for missing or blank text, but return null for nonblank text that fails to parse. |
| `DataColumnToSafeString`, `DataColumnToSafeInteger` | Handle null-like column values, but a nonexistent column name can still throw. |
| `Contains(columnNames)` | Return true when **any** supplied column exists. It does not require all listed columns. |

## SQL parameter helpers

`ToSafeSQL` is available for SqlParameter and List<SqlParameter>. Its current implementation assigns each value back to itself, so it does not sanitize values or provide SQL injection protection. Use parameterized commands with values bound to parameters.

`ToDBNullIfEmpty` currently checks the general object `IsNull` helper. A null string becomes DBNull.Value; empty strings and whitespace remain strings despite the method's name.

See [[Date and Time Extensions]] for UTC handling around DataSet boundaries and [[API Reference]] for signatures and source links.
