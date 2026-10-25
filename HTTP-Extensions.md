# HTTP Extensions

Request, response, payload, and implementation-key helpers live in `Avalon.Base.Extension.System.Net`. JSON route-argument helpers live in `Avalon.Base.Extension.System.Text.JsonTypes`.

## Create JSON request content

```csharp
using System.Net.Http;
using Avalon.Base.Extension.System.Net;

using var request = new HttpRequestMessage(HttpMethod.Post, "https://example.com/users")
    .WithJsonContent(new { Name = "Avalon" });

bool postHasBody = HttpMethod.Post.ShouldSendBody(); // true
bool getHasBody = HttpMethod.Get.ShouldSendBody();   // false
```

`WithJsonContent` sets JsonContent on the request and returns that same request. The example constructs a message without sending it.

`ShouldSendBody` returns false for GET, DELETE, and HEAD and true for other methods. This is the helper's policy; it does not enforce a rule on an HttpClient or automatically control `WithJsonContent`.

## Read a response

```csharp
using System.Net;
using System.Net.Http;
using System.Threading;
using Avalon.Base.Extension.System.Net;

using var response = new HttpResponseMessage(HttpStatusCode.OK)
{
    Content = new StringContent("{\"name\":\"Avalon\"}")
};
Result? result = await response.ReadAsync<Result>(CancellationToken.None);
// result.Name = "Avalon"

public sealed class Result
{
    public string Name { get; set; } = string.Empty;
}
```

`ReadAsync<T>` reads the body as text and uses the library's case-insensitive object deserializer. `Read<T>` delegates to it without an explicit cancellation token. Empty content returns null; malformed content can throw. These methods do not check success status or content type before deserializing.

## Convert an existing payload

`ConvertData<TResponse>` returns default for null, returns an already compatible value directly, deserializes a JsonElement, or converts another object through JSON. It uses System.Text.Json web defaults and can propagate serializer exceptions.

## Resolve download information

| Method | Behavior |
| --- | --- |
| `IsDownloadResponse` | Return true when Content-Disposition is present, regardless of its disposition type. |
| `ResolveDownloadFileName` | Prefer FileNameStar, then FileName, then the fallback; trim whitespace and surrounding quotes. Default fallback: `attachment`. |
| `CreateFailureMessage` on HttpStatusCode | Format the method, URI, status code, and optional body text. Trim body text to 4,096 characters and append an ellipsis when truncated. |

`ResolveDownloadFileName` returns header text without sanitizing it as a local file path. When saving a response, choose a destination and a filename appropriate for your filesystem.

## Parse an implementation key

The implementation-key helpers operate on an array of exactly three strings: `http`, a method, and a route.

```csharp
using System.Net.Http;
using Avalon.Base.Extension.System.Net;

string[] segments = ["http", "post", "/users"];
bool parsed = segments.CanBeParsed();                      // true
HttpMethod? method = segments.GetImplementationMethod();  // POST
string route = segments.GetImplementationRoute();         // "/users"
```

The scheme comparison ignores case; method and route must be nonblank. Invalid segments return null for the method and an empty route. Overloads accepting `parsed` trust that supplied flag; an incorrect true value can bypass shape checks. This validates the key's shape, not the entire route or a known set of method names.

## Apply JSON route arguments

```csharp
using System.Text.Json;
using Avalon.Base.Extension.System.Text.JsonTypes;

JsonElement arguments = "{\"id\":42,\"name\":\"Ada Lovelace\"}"
    .ToParseJsonObjectElementOrEmptyObject();
string route = arguments.ApplyRouteArguments("/users/{id}?name={name}");
// "/users/42?name=Ada+Lovelace"
```

`ApplyRouteArguments` replaces placeholders containing letters, digits, and underscores using case-insensitive property lookup and WebUtility.UrlEncode. A missing argument becomes an empty string. Its form-style encoding uses `+` for spaces; confirm that this matches how your route is interpreted.

See [[JSON Extensions]] for argument parsing and [[API Reference]] for all signatures and source links.
