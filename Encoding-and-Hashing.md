# Encoding and Hashing

The library provides Base64, AES, SHA-1, and SHA-256 helpers. Their names and overloads have different meanings.

## Base64 helpers

The parameterless `Encrypt()` and `Decrypt()` methods perform **Base64 encoding and decoding with ASCII text**. They do not provide encryption or confidentiality.

```csharp
using Avalon.Base.Extension.Types.StringExtensions;

string encoded = "hello".Encrypt();  // "aGVsbG8="
string decoded = encoded.Decrypt();  // "hello"
```

Empty or whitespace-only input returns an empty string. Invalid Base64 input can throw. ASCII conversion does not preserve arbitrary Unicode text.

## Keyed AES overloads

`Encrypt(text, key)` and `Decrypt(text, key)` use AES with a key created from the UTF-8 bytes of the supplied key string. The result of encryption is Base64 text.

- AES requires a supported key length in bytes, normally 16, 24, or 32. Character count alone does not establish byte length.
- The implementation rejects key strings longer than 32 characters.
- Both methods use a fixed all-zero initialization vector and do not authenticate ciphertext. Review those properties before choosing the helpers for data requiring confidentiality or tamper detection.
- `SafeEncrypt` and `SafeDecrypt` only return an empty string for empty input. They still propagate encryption, key, and decoding errors.

## Hashes

```csharp
using Avalon.Base.Extension.Types;

string sha256 = "hello".CreateHash();
// 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824

string sha1 = "hello".ToSHA1();
// AAF4C61DDCC5E8A2DABEDE0F3B482CD9AEA9434D
```

| Method | Algorithm | Output | Default encoding |
| --- | --- | --- | --- |
| `CreateHash` | SHA-256 | Lowercase hexadecimal | UTF-8 |
| `ToSHA1` | SHA-1 | Uppercase hexadecimal | UTF-8 |

Both provide an overload accepting an encoding. These methods compute unsalted hashes directly; they are not password-storage helpers. Keep `ToSHA1` for compatibility scenarios that specifically require that algorithm.

See [[API Reference]] for exact signatures and the implementation links.
