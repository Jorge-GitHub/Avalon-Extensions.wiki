# StringBuilder Extensions

Import `Avalon.Base.Extension.System.Text` alongside System.Text.

## Find the last occurrence

```csharp
using System.Text;
using Avalon.Base.Extension.System.Text;

var builder = new StringBuilder("Hello World! Hello Avalon!");
int found = builder.LastIndexOf("Hello"); // 13
int missing = builder.LastIndexOf("Bye"); // -1
```

`LastIndexOf` converts the builder to a string and delegates to the string search method. It returns -1 for a null builder. The conversion allocates a string, so repeated searches on large builders have a cost.

## Remove text between delimiters

```csharp
using System.Text;
using Avalon.Base.Extension.System.Text;

var builder = new StringBuilder("a[start]remove[end]z");
builder.RemoveBetweenTags("[start]", "[end]");
string result = builder.ToString(); // "a[start][end]z"
```

`RemoveBetweenTags` modifies the builder in place and retains the delimiter strings. It uses the last occurrence of each delimiter, rather than parsing nested or structured markup. Supply delimiters that exist in the expected order; malformed ordering can cause an invalid remove range.

The string receiver has a separate method with the same name, documented in [[String Extensions]]. See [[API Reference]] for both implementations.
