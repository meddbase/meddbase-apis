---
layout: page
title: Encrypted keys
nav_order: 6
parent: Communication overview
---

# Encrypted keys

The API never exposes internal identifiers directly. Wherever a method returns or accepts an identifier (for example, the key of an appointment, an invoice or a company), the value is an *encrypted key*: the identifier encrypted with a key that belongs to your Meddbase account.

Most clients can treat encrypted keys as opaque strings: take the value the API returned and send it back unchanged. You only need this guide if your integration has to convert between encrypted keys and the underlying identifiers itself, for example to match a portal record against an identifier you already hold from another Meddbase integration.

## What you need

Meddbase issues each client with one or more API encryption keys. Each one consists of three values:

| Value | Format | Description |
| --- | --- | --- |
| Key ID | Positive integer | Identifies the key. A new key ID is issued every time your key is rotated. |
| Key | Base64, 32 bytes when decoded | The AES-256 secret key. |
| IV | Base64, 16 bytes when decoded | The initialisation vector used with that key. |

{: .warning }
The key and IV are secrets. Keep them on your server, never in a browser or mobile application, and never in source control. Anyone who holds them can read and create encrypted keys for your account.

## Format of an encrypted key

An encrypted key is made of three parts separated by underscores:

```
k_{key ID}_{payload}
```

For example:

```
k_3_00d8038744f649e6a4e34ba654e64661
```

- `k` – A fixed prefix.
- `key ID` – The ID of the key the payload was encrypted with, as a decimal number.
- `payload` – The encrypted identifier as a hexadecimal string. The API always returns lowercase and accepts either case.

None of these characters need URL encoding, so an encrypted key can be placed in a query string as it is.

{: .note }
You may also meet values with no `k_` prefix, which is only hexadecimal characters. These are encrypted with a key internal to Meddbase and cannot be decrypted by a client. Treat them as opaque and send them back unchanged.

## Algorithm

| Setting | Value |
| --- | --- |
| Cipher | AES (Rijndael with a 128-bit block) |
| Key size | 256 bits |
| Mode | CBC |
| Padding | PKCS7 |
| Plaintext encoding | UTF-8 |
| Ciphertext encoding | Hexadecimal |

The plaintext is the text form of the identifier:

- an integer identifier is written in decimal with no padding or separators, for example `171199`
- a GUID identifier is written in lowercase with hyphens, for example `3f2b8c1e-9a4d-4e6f-b1c2-7d8e9f0a1b2c`

Because the IV is fixed for a given key ID, encryption is deterministic: the same identifier always produces the same encrypted key under the same key ID. That means you can compare two encrypted keys as strings, provided they carry the same key ID.

## Encrypting

1. Convert the identifier to its text form and encode it as UTF-8 bytes.
2. Encrypt the bytes with AES-256-CBC and PKCS7 padding, using the key and IV of your **current** key ID (the highest one you have been issued).
3. Encode the result as lowercase hexadecimal.
4. Prepend `k_{key ID}_`.

A missing identifier is never encrypted. Where an identifier is absent, the API returns an empty string or null, and you should send the same.

## Decrypting

1. Split the value on `_`. It must give exactly three parts, and the first must be `k`.
2. Read the second part as the key ID and look up the matching key and IV. Do not assume it is your current key ID.
3. Decode the third part from hexadecimal to bytes.
4. Decrypt the bytes with AES-256-CBC and PKCS7 padding.
5. Decode the result as UTF-8 and parse it as an integer or GUID.

Treat any failure (wrong number of parts, unknown key ID, odd-length or non-hexadecimal payload, invalid padding, or text that does not parse as the expected identifier type) as an invalid key and reject the value.

{: .warning }
The encryption keeps identifiers confidential but does not authenticate them. A value that decrypts and parses correctly is not proof that it came from Meddbase or that the user may access the record, so apply your own authorisation checks to anything you decrypt.

## Key rotation

When a key is rotated, Meddbase issues you a new key ID with a new key and IV. From then on the API encrypts with the new key ID. Earlier key IDs stay valid for decryption, so encrypted keys that are already stored in links, emails or your own database keep working.

To handle rotation in your integration:

- store every key you have been issued, indexed by key ID, not only the latest one
- always choose the key for decryption from the key ID inside the value
- always encrypt with your current key ID
- do not compare encrypted keys with different key IDs as strings; decrypt both and compare the identifiers

## Examples

The examples below use this key. It was generated at random for this guide and is not a live key.

| Value | Example |
| --- | --- |
| Key ID | `3` |
| Key | `arNpj8qg9nyot3hVEdnBujm14/LsGXr1qY67vnUdR3g=` |
| IV | `p0F4Qra7P1ZwEuxFMeDA3w==` |

You can use the following values to test your implementation:

| Identifier | Encrypted key |
| --- | --- |
| `7` | `k_3_202403dd741339359d24b68d799a37f5` |
| `171199` | `k_3_00d8038744f649e6a4e34ba654e64661` |
| `48213375` | `k_3_9d147f900f87a6052bc5dc6efda6e4de` |
| `1234567890123456` | `k_3_6bcfccc82c2cfe4d7947a2603afff9453e184835a486ac5fdcb85cd87f23a2ce` |
| `3f2b8c1e-9a4d-4e6f-b1c2-7d8e9f0a1b2c` | `k_3_fc56104a2af31e416a8bf515e9bac7dbdc04319440b6d55ce0051e355baa787b2dcdca92ddc09eedb706ff5ec5c0fb5e` |

The payload is always a whole number of 16-byte blocks, so it is 32, 64, 96 or more hexadecimal characters long. A plaintext of exactly 16 bytes, such as `1234567890123456`, takes two blocks because PKCS7 always adds padding.

### C#

```csharp
using System.Security.Cryptography;
using System.Text;

var keys = new Dictionary<int, (byte[] Key, byte[] IV)>
{
    [3] = (Convert.FromBase64String("arNpj8qg9nyot3hVEdnBujm14/LsGXr1qY67vnUdR3g="),
           Convert.FromBase64String("p0F4Qra7P1ZwEuxFMeDA3w=="))
};
const int currentKeyId = 3;

string EncryptId(string value)
{
    var (key, iv) = keys[currentKeyId];
    using var aes = Aes.Create();
    aes.Key = key;
    var encrypted = aes.EncryptCbc(Encoding.UTF8.GetBytes(value), iv, PaddingMode.PKCS7);
    return $"k_{currentKeyId}_{Convert.ToHexString(encrypted).ToLowerInvariant()}";
}

string DecryptId(string value)
{
    var parts = value.Split('_');
    if (parts.Length != 3 || parts[0] != "k" || !int.TryParse(parts[1], out var keyId))
    {
        throw new ArgumentException("Not a value encrypted with a client key.");
    }
    if (!keys.TryGetValue(keyId, out var config))
    {
        throw new ArgumentException($"Unknown key ID {keyId}.");
    }
    using var aes = Aes.Create();
    aes.Key = config.Key;
    return Encoding.UTF8.GetString(aes.DecryptCbc(Convert.FromHexString(parts[2]), config.IV, PaddingMode.PKCS7));
}

Console.WriteLine(EncryptId("171199"));                               // k_3_00d8038744f649e6a4e34ba654e64661
Console.WriteLine(DecryptId("k_3_9d147f900f87a6052bc5dc6efda6e4de")); // 48213375
```

