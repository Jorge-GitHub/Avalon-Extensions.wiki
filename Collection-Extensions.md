# Collection Extensions

Use `Avalon.Base.Extension.Collections` for generic arrays, lists, enumerables, and dictionaries. Non-generic Array and ArrayList helpers have their own namespaces; see [[Namespace Guide]].

## Inspect and join arrays

```csharp
using Avalon.Base.Extension.Collections;

string[] names = ["Ada", "Grace", "Linus"];
bool hasItems = names.HasElements();               // true
bool hasGrace = names.Contains("grace", ignoreCase: true); // true
string joined = names.Join(" | ");                // "Ada | Grace | Linus"
```

`HasElements` and `IsNullOrEmpty` handle null and empty sequences. Array string searches with a comparison option trim both the candidate and stored values. `Join` defaults to a comma when the separator is null or empty and skips null entries.

The current array `Slice` implementation has an incorrect copy condition and does not reliably return the requested elements. Use array ranges or an appropriate built-in alternative when slicing.

## Iterate and normalize

```csharp
using System;
using System.Collections.Generic;
using Avalon.Base.Extension.Collections;

var values = new List<string> { " Avalon ", "avalon", "", "Extensions" };
string[]? normalized = values.NormalizeValues(); // ["Avalon", "Extensions"]

var numbers = new List<int> { 1, 2, 3 };
int total = 0;
numbers.Span(number => total += number); // total = 6

Span<int> storage = numbers.AsSpan();
storage[0] = 10; // numbers[0] is now 10
```

| Methods | Behavior |
| --- | --- |
| `Each`, `Wave` | Invoke the action sequentially for each element. These methods check for elements first and may enumerate a deferred source more than once. |
| `Span(Action<T>)` | Invoke the action sequentially, using the list-backed implementation when possible. A null action does nothing. |
| `AsSpan` on List | Expose the list's existing storage. Null or empty lists return an empty span. |
| `NormalizeValues` | Remove blank entries, trim values, and deduplicate. The default comparer ignores ordinal case; an explicit StringComparer overload is available. |
| `ToStringStringBuilder` | Build newline-separated text from non-null-like items. |

Do not add or remove list elements while a span over its storage is in use or during list `Span` iteration. `Span(Action<T>)` does not replace the stored element with the action's return value; the action has no return value.

`NormalizeValues` returns null for a null or initially empty sequence. A nonempty sequence containing only blank strings produces an empty array.

## Shuffle a list

```csharp
using System.Collections.Generic;
using Avalon.Base.Extension.Collections;

var original = new List<int> { 1, 2, 3 };
List<int> shuffled = original.Randomize();
// shuffled contains the three items in random order; original is now empty.
```

The list `Randomize` method removes items from its receiver while building the returned list. Copy a list first when you need to preserve it. The array shuffle is a separate static method, `CollectionBasicExtensions.Randomize(array)`, which changes the array in place.

## Merge dictionaries of arrays

```csharp
using System.Collections.Generic;
using Avalon.Base.Extension.Collections;

var target = new Dictionary<string, int[]> { ["A"] = [1] };
var source = new Dictionary<string, int[]> { ["A"] = [2], ["B"] = [3] };

target.AddRange(source, updateValue: false);
// A remains [1]; B is added with [3].
```

`AddRange` is defined for `Dictionary<TKey, TValue[]>`. It assigns array references; it does not concatenate their contents. By default, an existing value is replaced. Set `throwExceptionOnDuplicate: true` to throw for a duplicate key instead. A null target throws.

`GetValue` on `Dictionary<string, string>` returns the matching value or null for a missing key, using the dictionary's comparer.

## Non-generic collections

- `Avalon.Base.Extension.Collections.ArrayExtensions`: `Contains`, `Join`, `HasElements`, and `IsNullOrEmpty` for Array.
- `Avalon.Base.Extension.Collections.ArrayListExtensions`: the corresponding helpers for ArrayList.

String-search overloads on non-generic collections expect string elements. See [[API Reference]] for all signatures and source links.
