# File and Directory Extensions

These helpers live in `Avalon.Base.Extension.System.IO`.

## Resolve paths and format sizes

```csharp
using System.IO;
using Avalon.Base.Extension.System.IO;

string folder = "logs".ResolveFolderPath(); // Relative to AppContext.BaseDirectory.
string path = Path.Combine(folder, "application.log");
bool inside = path.IsInsideFolder(folder); // true
string size = 1536L.ToFileSizeText(); // "1.5 KB" with an English number format
```

| Method | Behavior |
| --- | --- |
| `ResolveFolderPath` | Resolve relative paths against AppContext.BaseDirectory; blank input returns the base directory. Fully qualified paths are returned unchanged. |
| `IsInsideFolder` | Compare normalized absolute paths, ignoring case. The folder itself counts as inside; a directory separator prevents matching a similarly prefixed sibling. |
| `EnsureParentDirectory` | Create the parent directory and return its absolute path. Blank input returns an empty string. |
| `ToFileSizeText` | Format a long using powers of 1024 and labels bytes, KB, MB, GB, TB, PB. Decimal separators follow the current culture. |

`IsInsideFolder` compares path text; it does not resolve symbolic links or junctions and does not establish physical filesystem containment. Filesystem operations can propagate access or path errors.

## Read files

`IsBinary` samples up to 8,000 bytes and returns true if a null byte is found. Missing files, blank paths, IO errors, and access failures return false. It is a heuristic; false does not establish that a file is readable text.

`ReadLines(offset, limit)` lazily reads a bounded range of lines. Negative offsets act as zero; a nonpositive limit or blank path produces an empty sequence. File access happens during enumeration and can throw.

## Copy and remove directory contents

| Method | Behavior |
| --- | --- |
| `DirectoryInfo.CopyTo(destinationPath, overwrite)` | Recursively copy files and subdirectories, creating the destination, and return the copied file count. Existing files are not overwritten by default. |
| `DirectoryInfo.Empty()` | Delete all files and subdirectories under the receiver while retaining the directory itself. |
| `string.EmptyFolder()` | Empty an existing folder. A nonexistent directory does nothing. |
| `DeleteEmptyParentDirectory(filePath, rootPath)` | Delete the file's immediate parent if it is empty and strictly below the supplied root. Keep the root itself. |

The empty-folder helpers permanently remove contents rather than moving them to the recycle bin. Review the resolved target path before calling them. `CopyTo` expects a suitable destination outside the source tree; it does not implement a general synchronization operation.

See [[API Reference]] for exact signatures and source links.
