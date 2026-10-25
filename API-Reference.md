# API Reference

Public declarations from [source commit `0d62a80`](https://github.com/Jorge-GitHub/Avalon-Extensions/commit/0d62a803dfbd01c9383c6baa2aa4229f3a726e35).

This reference covers **50 public static classes** and **265 public methods**, including overloads. Constants are included with their declaring classes.

The declarations below are signatures, not executable examples. Import the namespace shown above each class. Follow its source link for implementation details, or start with [[Home]] and the feature guides for examples and behavior notes.

## `Avalon.Base.Extension.Collections`

### CollectionBasicExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Collections/CollectionBasicExtensions.cs#L8)

```csharp
public static bool Contains<T>(this T[] array, object item);
public static bool Contains<T>(this T[] array, string item, bool ignoreCase);
public static bool Contains<T>(this T[] array, string item, StringComparison comparisonType);
public static string Join<T>(this T[] array);
public static string Join<T>(this T[] array, string separator);
public static bool HasElements<T>(this T[] array);
public static bool IsNullOrEmpty<T>(this T[] array);
public static T[] Slice<T>(this T[] array, int start);
public static T[] Slice<T>(this T[] array, int start, int count);
public static void Randomize<T>(T[] items);
```

### DictionaryExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Collections/DictionaryExtensions.cs#L3)

```csharp
public static void AddRange<TKey, TValue>(this Dictionary<TKey, TValue[]> target, Dictionary<TKey, TValue[]> source, bool updateValue = true, bool throwExceptionOnDuplicate = false);
public static string? GetValue(this Dictionary<string, string> values, string key);
```

### IEnumerableCollectionBasicExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Collections/IEnumerableCollectionBasicExtensions.cs#L10)

```csharp
public static bool HasElements<T>([NotNullWhen(true)] this IEnumerable<T>? list);
public static bool IsNullOrEmpty<T>(this IEnumerable<T>? list);
public static void Each<T>(this IEnumerable<T> list, Action<T> action);
public static void Wave<T>(this IEnumerable<T> list, Action<T> action);
public static void Span<T>(this IEnumerable<T>? list, Action<T>? action);
public static StringBuilder ToStringStringBuilder<T>(this IEnumerable<T> list);
public static string[]? NormalizeValues(this IEnumerable<string>? values);
public static string[]? NormalizeValues(this IEnumerable<string>? values, StringComparer comparer);
```

### ListCollectionBasicExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Collections/ListCollectionBasicExtensions.cs#L8)

```csharp
public static List<T> Randomize<T>(this List<T>? items);
public static global::System.Span<T> AsSpan<T>(this List<T>? list);
public static void Span<T>(this List<T>? list, Action<T>? action);
```

## `Avalon.Base.Extension.Collections.ArrayExtensions`

### ArrayBasicExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Collections/ArrayExtensions/ArrayBasicExtensions.cs#L8)

```csharp
public static bool Contains(this Array values, object item);
public static bool Contains(this Array values, string item, bool ignoreCase);
public static bool Contains(this Array values, string item, StringComparison comparisonType);
public static string Join(this Array values);
public static string Join(this Array values, string separator);
public static bool HasElements(this Array values);
public static bool IsNullOrEmpty(this Array values);
```

## `Avalon.Base.Extension.Collections.ArrayListExtensions`

### ArrayListBasicExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Collections/ArrayListExtensions/ArrayListBasicExtensions.cs#L8)

```csharp
public static bool Contains(this ArrayList values, string item, bool ignoreCase);
public static bool Contains(this ArrayList values, string item, StringComparison comparisonType);
public static string Join(this ArrayList values);
public static string Join(this ArrayList values, string separator);
public static bool HasElements(this ArrayList values);
public static bool IsNullOrEmpty(this ArrayList values);
```

## `Avalon.Base.Extension.Data`

### DataColumnConversionExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Data/DataColumnConversionExtensions.cs#L9)

```csharp
public static string DataColumnToSafeString(this DataRow row, string columnName);
public static int DataColumnToSafeInteger(this DataRow row, string columnName, int defaultValue = 0);
```

### DataRowExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Data/DataRowExtensions.cs#L12)

```csharp
public static bool HasRecords(this DataRowCollection rows);
public static List<DataRow> ToRows(this DataRowCollection rowCollection);
public static List<T> ToObjects<T>(this List<DataRow> rows);
public static T ToObject<T>(this DataRow row);
public static void ImportData(this DataRow row, object objectToImport);
public static void ImportData(this DataRow row, DataColumn column, PropertyInfo property, object objectToImport);
public static bool Contains(this DataRow row, IReadOnlyCollection<string> columnNames);
```

### DataSetExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Data/DataSetExtensions.cs#L9)

```csharp
public static bool HasData(this DataSet data);
public static bool HasData(this DataSet? data, int tableIndex);
public static bool IsEmpty(this DataSet data);
public static bool IsEmpty(this DataSet? data, int tableIndex);
public static DataTable GetDataTableByNameSafe(this DataSet data, string tableName);
public static int GetNumberOfRowsOnTable(this DataSet dataSet, string tableName);
public static string GetFirstValueOnTable(this DataSet dataSet, string tableName);
public static string GetFirstValueOnTheFirstTable(this DataSet dataSet);
public static bool GetFirstValueOnTheFirstTableAsBoolean(this DataSet dataSet, bool defaultValue = false);
public static long GetFirstValueOnTheFirstTableAsLong(this DataSet dataSet, long defaultValue = 0);
public static string GetFirstValueOnDataSet(this DataSet dataSet);
public static int GetFirstValueOnTableAsInteger(this DataSet dataSet, string tableName);
public static List<T> ToObjects<T>(this DataSet data);
public static T ToObjectFromFirstUserFromDataSet<T>(this DataSet data);
```

### DataTableExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Data/DataTableExtensions.cs#L8)

```csharp
public static bool HasData(this DataTable table);
public static bool IsEmpty(this DataTable table);
public static List<T> ToObjects<T>(this DataTable table);
public static T ToObjectFromFirstUserFromDataTable<T>(this DataTable table);
```

### ParameterExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Data/ParameterExtensions.cs#L10)

```csharp
public static void ToSafeSQL(this List<SqlParameter> parameters);
public static void ToSafeSQL(this SqlParameter parameter);
public static object ToDBNullIfEmpty(this string value);
```

## `Avalon.Base.Extension.Data.Conversion`

### DataRowConversionExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Data/Conversion/DataRowConversionExtensions.cs#L6)

```csharp
public static string ToString(this DataRow row, string columnName, string defaultValue = "");
public static int ToInteger32(this DataRow row, string columnName, int defaultValue = 0);
public static int? ToInteger32(this DataRow row, string columnName, int? defaultValue);
public static bool ToBoolean(this DataRow row, string columnName, bool defaultValue = false);
public static TEnum ToEnum<TEnum>( this DataRow row, string columnName, TEnum defaultValue = default) where TEnum : struct, Enum;
public static TimeSpan? ToTimeSpan(this DataRow row, string columnName, TimeSpan? defaultValue);
```

## `Avalon.Base.Extension.System`

### GuidId

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/System/GuidId.cs#L3)

```csharp
public static string NewId(bool removeHyphens = true);
```

## `Avalon.Base.Extension.System.IO`

### DirectoryExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/System/IO/DirectoryExtensions.cs#L6)

```csharp
public static void Empty(this DirectoryInfo directory);
public static void EmptyFolder(this string directoryPath);
public static int CopyTo(this DirectoryInfo directory, string destinationPath, bool overwrite = false);
public static string ResolveFolderPath(this string folder);
public static void DeleteEmptyParentDirectory(this string filePath, string rootPath);
```

### FileExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/System/IO/FileExtensions.cs#L8)

```csharp
public const int BinarySampleSize = 8000;
public static bool IsBinary(this string filePath);
public static bool IsInsideFolder(this string path, string folderPath);
public static string EnsureParentDirectory(this string filePath);
public static IEnumerable<string> ReadLines(this string filePath, int offset, int limit);
public static string ToFileSizeText(this long bytes);
```

## `Avalon.Base.Extension.System.Net`

### HttpImplementationKeyExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/System/Net/HttpImplementationKeyExtensions.cs#L10)

```csharp
public const string Scheme = "http";
public const int SegmentCount = 3;
public static bool CanBeParsed(this string[] segments);
public static HttpMethod? GetImplementationMethod(this string[] segments);
public static HttpMethod? GetImplementationMethod(this string[] segments, bool parsed);
public static string GetImplementationRoute(this string[] segments);
public static string GetImplementationRoute(this string[] segments, bool parsed);
```

### HttpPayloadExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/System/Net/HttpPayloadExtensions.cs#L8)

```csharp
public static TResponse? ConvertData<TResponse>(this object? data);
```

### HttpRequestMessageExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/System/Net/HttpRequestMessageExtensions.cs#L8)

```csharp
public static HttpRequestMessage WithJsonContent<TRequest>( this HttpRequestMessage requestMessage, TRequest request);
public static bool ShouldSendBody(this HttpMethod method);
```

### HttpResponseMessageExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/System/Net/HttpResponseMessageExtensions.cs#L10)

```csharp
public const string DefaultDownloadFileName = "attachment";
public const int MaxFailureBodyLength = 4096;
public static async Task<T?> Read<T>(this HttpResponseMessage message) where T : class;
public static async Task<T?> ReadAsync<T>( this HttpResponseMessage message, CancellationToken cancellationToken = default) where T : class;
public static bool IsDownloadResponse(this HttpResponseMessage httpResponse);
public static string ResolveDownloadFileName( this HttpResponseMessage httpResponse, string defaultDownloadFileName = DefaultDownloadFileName);
public static string CreateFailureMessage( this HttpStatusCode statusCode, HttpMethod httpMethod, string requestUri, string responseBody);
```

## `Avalon.Base.Extension.System.Text`

### StringBuilderExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/System/Text/StringBuilderExtensions.cs#L9)

```csharp
public static void RemoveBetweenTags(this StringBuilder builder, string startTag, string endTag);
public static int LastIndexOf(this StringBuilder builder, string text);
```

## `Avalon.Base.Extension.System.Text.JsonTypes`

### JsonDocumentExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/System/Text/JsonTypes/JsonDocumentExtensions.cs#L5)

```csharp
public static JsonDocument? TryParsePayload(this string payloadJson);
```

### JsonElementExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/System/Text/JsonTypes/JsonElementExtensions.cs#L9)

```csharp
public const string MissingRouteArgumentValue = "";
public static JsonElement ToParseJsonElementOrEmptyObject(this string? json);
public static JsonElement ToParseJsonObjectElementOrEmptyObject(this string? json);
public static JsonElement ToParseJsonElementOrDefault( this string? json, string defaultJson);
public static string GetArgumentsJson(this JsonElement arguments);
public static string? GetPropertyValueAsString(this JsonElement element, string propertyName);
public static bool? GetPropertyValueAsBoolean(this JsonElement element, string propertyName);
public static string ApplyRouteArguments(this JsonElement arguments, string route);
public static bool TryGetProperty(this JsonElement metadata, string propertyName, out JsonElement property);
public static DateTimeOffset? GetPropertyValueAsDateTimeOffset(this JsonElement metadata, string propertyName);
public static string ReadArgumentsJson(this JsonElement metadata, string propertyName, string defaultValue = "{}");
public static int GetLimit(this JsonElement arguments, int defaultLimit, int maxLimit);
public static decimal? GetPropertyValueAsDecimal(this JsonElement arguments, string propertyName);
public static int? GetPropertyValueAsInt(this JsonElement arguments, string propertyName);
public static string? GetPropertyValueAsStringStrict( this JsonElement element, string propertyName);
public static string ToCanonicalJson(this JsonElement element);
```

### JsonObjectExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/System/Text/JsonTypes/JsonObjectExtensions.cs#L7)

```csharp
public static void SetJsonString(this JsonObject metadata, string propertyName, string value);
public static bool TryParseMetadata(this string? metadataJson, out JsonObject? metadata);
public static string? GetPropertyValueAsString(this JsonObject json, string propertyName);
public static bool? GetPropertyValueAsBoolean(this JsonObject json, string propertyName);
public static JsonNode? GetPropertyNode(this JsonObject json, string propertyName);
```

## `Avalon.Base.Extension.Types`

### DecimalConversionExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/DecimalExtensions/DecimalConversionExtensions.cs#L8)

```csharp
public static string ToCurrency(this decimal value);
public static string ToCurrency(this decimal value, string cultureName);
public static string ToCurrency(this decimal value, CultureInfo culture);
```

### DoubleConversionExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/DoubleExtensions/DoubleConversionExtensions.cs#L8)

```csharp
public static string ToCurrency(this double value);
public static string ToCurrency(this double value, string cultureName);
public static string ToCurrency(this double value, CultureInfo culture);
```

### EnumBasicExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/EnumExtensions/EnumBasicExtensions.cs#L8)

```csharp
public static string GetDescription(this Enum value);
public static T ToEnum<T>(this string value);
public static T ToEnum<T>(this string value, T defaultValue);
public static T ToEnum<T>(this object value);
public static T ToEnum<T>(this object value, T defaultValue);
public static TEnum OrDefaultIfUndefined<TEnum>(this TEnum value, TEnum defaultValue) where TEnum : struct, Enum;
public static TEnum ToEnumSafe<TEnum>(this string? value, TEnum defaultValue = default) where TEnum : struct, Enum;
public static TEnum ToEnumSafe<TEnum>(this int value, TEnum defaultValue = default) where TEnum : struct, Enum;
```

### HashExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/StringExtensions/HashExtensions.cs#L10)

```csharp
public static string ToSHA1(this string value);
public static string ToSHA1(this string value, Encoding? encode = null);
public static string CreateHash(this string value);
public static string CreateHash(this string value, Encoding encode);
```

### IntegerConversionExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/IntegerExtensions/IntegerConversionExtensions.cs#L8)

```csharp
public static string ToCurrency(this int value);
public static string ToCurrency(this int value, string cultureName);
public static string ToCurrency(this int value, CultureInfo culture);
```

### ObjectBasicExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/ObjectExtensions/ObjectBasicExtensions.cs#L9)

```csharp
public static bool IsNull(this object value);
public static bool IsNotNull(this object value);
public static T Copy<T>(this object objectToCopy);
public static string ToLowerString(this object value);
public static string ToUpperString(this object value);
public static bool IsDictionary(this object objectToCheck);
public static bool IsList(this object objectToCheck);
public static bool IsGenericList(this object objectToCheck);
```

### ObjectConversionExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/ObjectExtensions/ObjectConversionExtensions.cs#L10)

```csharp
public static string ToString(this object value, string defaultValue);
public static string ToSafeString(this object value, bool removeBreaks = false);
public static string ToJson(this object value, bool ignoreNull = true);
public static string ToJson(this object value);
public static string ToJson(this object value, JsonSerializerOptions options);
public static T? ToDto<T>(this object? objectToDTO);
public static T? ToDtoUsingJson<T>(this object? objectToDTO);
public static T? ToDto<T>(this object? objectToDTO, JsonSerializerOptions options);
```

### StringBasicExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/StringExtensions/StringBasicExtensions.cs#L9)

```csharp
public static bool NotEquals(this string value, string valueToCompare, StringComparison comparisonType);
public static string LimitLength(this string value, int length);
public static bool IsAnInteger(this string value);
public static bool IsADecimal(this string value);
public static bool IsNumeric(this string value);
public static bool ISABoolean(this string value);
public static string ToEmptyStringIfNull(this string value, bool removeBreaks = false);
public static string ToSafeString(this string value, bool removeBreaks = false);
public static string ToSafeTrim(this string value, bool removeBreaks = false);
public static string ToTrimmedOrDefault(this string value, string defaultValue = "", bool removeBreaks = false);
public static string? ToTrimOrNull(this string? value);
public static string Reverse(this string value);
public static bool IsAllUpperCase(this string value);
public static bool IsAllLowerCase(this string value);
public static string ToTitleCase(this string value);
public static int WordCount(this string value);
public static bool IsNullOrEmpty(this string value);
public static bool IsNotNullOrEmpty(this string value);
public static string Remove(this string value, string stringToRemove);
public static string Remove(this string value, string stringToRemove, bool ignoreCase);
public static string Replace(this string value, string oldValue, string newValue, bool IgnoreCase);
public static string SafeTrim(this string value);
public static string RemoveNonASCIICharacters(this string value);
public static string Remove(this string value, char[] charactersToRemove);
public static string RemoveLastIndexOf(this string value, char characterToRemove);
public static string Format(this string value, params object[] args);
public static bool EqualsIfNotNull(this string value, string valueToCompare, StringComparison comparisonType);
public static string GetLast(this string value, int length);
public static string GetFirst(this string value, int length);
public static bool EqualsIgnoreCase(this string? value, string? other);
public static bool ContainsOrdinalIgnoreCase(this string? value, string candidate);
```

### StringConversionExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/StringExtensions/StringConversionExtensions.cs#L9)

```csharp
public static Byte[] ToBytes(this string value);
public static bool ToBoolean(this string value, bool defaultValue);
public static int ToInteger(this string value, int defaultValue);
public static int? ToIntegerOrDefault(this string value, int? defaultValue);
public static decimal ToDecimalFromCurrency(this string value, decimal defaultValue);
public static decimal ToDecimal(this string value, decimal defaultValue = 0m);
public static decimal? ToDecimalOrDefault(this string value, decimal? defaultValue);
public static long ToLong(this string value, long defaultValue = 0);
public static string FormatToCurrency(this string value, string format = "C2");
public static string FormatToCurrency(this string value, string? format, CultureInfo culture);
public static string RemoveNoneNumericValues(this string value);
public static DateTime ToDateTime(this string value);
public static DateTime ToDateTime(this string value, DateTime defaultValue);
public static T ToObject<T>(this string json, bool propertyNameCaseInsensitive = true) where T : class;
public static T? ToObject<T>(this string json, JsonSerializerOptions options) where T : class;
public static T? ToObjectSafe<T>(this string json) where T : class;
public static T? ToObjectSafe<T>(this string json, JsonSerializerOptions options) where T : class;
```

### StringMathExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/StringExtensions/StringMathExtensions.cs#L8)

```csharp
public static decimal Evaluate(this string value);
```

## `Avalon.Base.Extension.Types.BooleanExtensions`

### BooleanCodeReadingExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/BooleanExtensions/BooleanCodeReadingExtensions.cs#L6)

```csharp
public static bool IsTrue(this bool value);
public static bool IsFalse(this bool value);
public static bool IsNotTrue(this bool value);
```

## `Avalon.Base.Extension.Types.DateTimeExtensions`

### DateTimeBasicExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/DateTimeExtensions/DateTimeBasicExtensions.cs#L6)

```csharp
public static bool IsToday(this DateTime value);
public static int DaysInMonth(this DateTime value);
public static DateTime FirstDayOfMonth(this DateTime value);
public static DateTime LastDayOfMonth(this DateTime value);
public static bool IsLeapYear(this DateTime value);
public static bool IsDefaultValue(this DateTime value);
```

### DateTimeConversionExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/DateTimeExtensions/DateTimeConversionExtensions.cs#L6)

```csharp
public static string ToISOString(this DateTime value, DateTimeKind kind);
public static string ToISOString(this DateTime value);
public static DateTimeOffset? ToDateTimeOffset(this DateTime? value);
```

### DateTimeDayOfWeekExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/DateTimeExtensions/DateTimeDayOfWeekExtensions.cs#L6)

```csharp
public static bool IsMonday(this DateTime value);
public static bool IsTuesday(this DateTime value);
public static bool IsWednesday(this DateTime value);
public static bool IsThursday(this DateTime value);
public static bool IsFriday(this DateTime value);
public static bool IsSaturday(this DateTime value);
public static bool IsSunday(this DateTime value);
public static bool IsWeekend(this DateTime value);
public static bool IsWeekday(this DateTime value);
```

## `Avalon.Base.Extension.Types.DateTimeOffsetExtensions`

### DateTimeOffsetBasicExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/DateTimeOffsetExtensions/DateTimeOffsetBasicExtensions.cs#L9)

```csharp
public static DateTimeOffset FirstDayOfMonth(this DateTimeOffset value);
public static DateTimeOffset? ToUniversalTimeSafe(this DateTimeOffset? value);
```

### DateTimeOffsetConversionExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/DateTimeOffsetExtensions/DateTimeOffsetConversionExtensions.cs#L6)

```csharp
public static DateTimeOffset ToUtcFromDataSet(this DateTimeOffset value);
public static DateTimeOffset? ToUtcFromDataSet(this DateTimeOffset? value);
public static DateTimeOffset ToMicrosecondCeiling(this DateTimeOffset value);
public static DateTimeOffset? ToMicrosecondCeiling(this DateTimeOffset? value);
```

## `Avalon.Base.Extension.Types.DecimalExtensions`

### DecimalBasicExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/DecimalExtensions/DecimalBasicExtensions.cs#L6)

```csharp
public static decimal Negate(this decimal value);
```

## `Avalon.Base.Extension.Types.DoubleExtensions`

### DoubleBasicExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/DoubleExtensions/DoubleBasicExtensions.cs#L6)

```csharp
public static double Negate(this double value);
```

## `Avalon.Base.Extension.Types.EnumExtensions`

### EnumsListExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/EnumExtensions/EnumsListExtensions.cs#L5)

```csharp
public static List<string> ToListString<T>(this List<T> enums);
public static short[]? ToDistinctInt16Values<TEnum>( this IEnumerable<TEnum>? values) where TEnum : struct, Enum;
```

## `Avalon.Base.Extension.Types.IntegerExtensions`

### IntegerBasicExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/IntegerExtensions/IntegerBasicExtensions.cs#L6)

```csharp
public static int Negate(this int value);
```

### IntegerFormatExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/IntegerExtensions/IntegerFormatExtensions.cs#L3)

```csharp
public static int NormalizePositive(this int value, int defaultValue = 0);
```

## `Avalon.Base.Extension.Types.ObjectExtensions`

### ObjectMapExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/ObjectExtensions/ObjectMapExtensions.cs#L12)

```csharp
public static T? MapUsingJson<T>(this object? objectToMap);
public static T? Map<T>(this object? objectToMap, JsonSerializerOptions options);
public static T? Map<T>(this object? objectToMap);
```

## `Avalon.Base.Extension.Types.StringExtensions`

### StringEncryptionExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/StringExtensions/StringEncryptionExtensions.cs#L9)

```csharp
public static string Encrypt(this string value);
public static string Decrypt(this string value);
public static string SafeEncrypt(this string text, string key);
public static string SafeDecrypt(this string text, string key);
public static string Encrypt(this string text, string key);
public static string Decrypt(this string text, string key);
```

### StringExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/StringExtensions/StringExtensions.cs#L9)

```csharp
public static string AppendFront(this string value, string characterToAppend, int maxLength);
public static string Truncate(this string value, int maxLength, string appendCharacter = "...");
public static string ToDefaultValueIfEmpty(this string value, string defaultValue);
public static List<string> SplitByBlocks(this string value, int blockSize);
public static bool IsAValidEmail(this string? email);
public static bool IsNotAValidEmail(this string? email);
public static string RemoveBetweenTags(this string value, string startTag, string endTag);
public static string Sanitize(this string value, string replacement = "");
public static string NormalizeValue(this string? value, string defaultValue = "");
public static string NormalizeToLowerValue(this string? value, string defaultValue = "");
public static string NormalizeUri(this string? value, string defaultValue = "");
public static string GetOrCreateNewId(this string? id, bool removeHyphens = false);
```

### StringFormatExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/StringExtensions/StringFormatExtensions.cs#L5)

```csharp
public static string? ToDigits(this string? value);
public static string ToPhoneNumber(this string phoneNumber);
public static string? ToE164PhoneNumber(this string? phoneNumber);
```

## `Avalon.Base.Extension.Types.TypeExtensions`

### PropertyInfoExtensions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/TypeExtensions/PropertyInfoExtensions.cs#L9)

```csharp
public static bool IsACollection(this PropertyInfo property);
public static Type GetElementTypeFromCollection(this PropertyInfo property);
```

### TypeBasicExtensiions

[Source](https://github.com/Jorge-GitHub/Avalon-Extensions/blob/0d62a803dfbd01c9383c6baa2aa4229f3a726e35/src/Avalon.Base.Extension/Avalon.Base.Extension/Types/TypeExtensions/TypeBasicExtensiions.cs#L6)

```csharp
public static Type GetElementTypeFromCollection(this Type type);
```
