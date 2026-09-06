# Security guide

Encryption is optional, plaintext is the default with a warning. Add `createEncryption` for anything beyond throwaway local state.

See [Usage-Examples](Usage-Examples) for wiring and [Storage-Configuration](Storage-Configuration) for file locations.

## Threat model

* Path traversal is rejected at construction time. Filenames with `..`, `/`, or `\` throw before any file access.
* AES-256-GCM authentication detects tampering. Modified ciphertext fails decryption instead of loading.
* No silent overwrite. `save` throws `Refusing to save` when the current file cannot be read, instead of replacing it with a guess.
* Keys are non-extractable. Passphrases derive `CryptoKey` objects that the adapter never writes to disk.
* Plaintext default warns. An adapter without `encrypt` logs a `[SECURITY]` warning so plaintext storage stays visible.

Out of scope: OS level access to the unlocked keychain, memory inspection, and side channels in the Web Crypto implementation.

## Basic encryption

One passphrase, default version 1, default 100,000 PBKDF2 iterations. Pair it with `enforceEncryption` so a missing function fails fast.

```typescript
import { adapter } from '@pitzzahh/signaldb-adapter-tauri';
import { createEncryption } from '@pitzzahh/signaldb-adapter-tauri/encryption';

// In production read this from a dialog or the OS keychain.
// It is a placeholder here, never commit a real passphrase.
const { encrypt, decrypt } = createEncryption('user-supplied-passphrase-12plus');

const adapter = adapter('secure.json', {
  encrypt,
  decrypt,
  security: {
    enforceEncryption: true,
    allowPlaintextFallback: false
  }
});
```

Each write uses a fresh 16 byte salt and 12 byte IV, so equal inputs give unequal files. Decrypt rejects payloads that do not decode to an array. A missing file still loads as `{ items: [] }`. A corrupt plaintext file loads as `{ items: [] }` with a loud `[DATA]` warning. An encrypted failure throws unless `allowPlaintextFallback` is true.

## Key rotation with a version map

Keep old passphrases for reads, point `version` at the current one for writes. New writes use version 2, version 1 files still decrypt.

```typescript
import { createEncryption } from '@pitzzahh/signaldb-adapter-tauri/encryption';

// Load both values from the keychain in production.
// Placeholders are used here so the snippet runs.
const { encrypt, decrypt } = createEncryption(
  {
    1: 'first-passphrase-12plus',
    2: 'second-passphrase-12plus'
  },
  { version: 2 }
);
```

Rotation steps: add the new passphrase under the next version, deploy with `version` set to it, confirm new files carry the new prefix, then retire the old passphrase only after all installs have migrated. Unknown versions throw with the list of known versions.

## Algorithm details

| Item | Value |
|---|---|
| Cipher | AES-256-GCM |
| Key derivation | PBKDF2 with SHA-256 |
| Iterations | 100,000 minimum, 600,000 recommended |
| Salt | 16 random bytes per write |
| IV | 12 random bytes per write |
| On-disk format | `v{version}:{base64(salt \|\| iv \|\| ct+tag)}` |
| Auth tag | 16 bytes, checked on every decrypt |

Iterations below 100,000 log a warning. OWASP recommends 600,000 for SHA-256, so raise `iterations` on desktop hardware if startup cost allows. The `v{version}:` prefix selects the passphrase from the version map.

## Passphrase rules

Use 12 or more characters. Shorter values log a warning, empty values throw.

Never hardcode a passphrase in source. Prompt the user at startup or read it from the OS keychain, for example through `tauri-plugin-stronghold`.

Rotate on a schedule and after team changes. Keep the previous passphrase available until old files are rewritten.

One passphrase per store limits blast radius. Sharing one value across unrelated collections means one leak opens every file.

## Security options

| Option | Default | Effect |
|---|---|---|
| `enforceEncryption` | `false` | Throws when `encrypt` or `decrypt` is missing |
| `allowPlaintextFallback` | `false` | Tries plaintext parse after decrypt failure when true |
| `validateDecryptedData` | `true` | Rejects decrypted data that fails validation |
| `propagateCallbackErrors` | `false` | Throws change callback errors instead of logging them |
| `dataValidator` | `Array.isArray` | Type guard used when validation is on |
| `createBackups` | `false` | Writes a timestamped backup before each save |
| `maxBackups` | `5` | How many backups to keep when backups are on |

`enforceEncryption` checks that both functions are present. `dataValidator` defaults to `Array.isArray`, supply a stricter guard to check item shape. Backups stay off by default because sync writes would fill the directory quickly.

## Filename rules

Flat names only, max 255 characters. Dotfiles such as `.settings.json` are allowed.

Rejected: `..`, `/`, `\`, null bytes, newlines, control characters, `<`, `>`, `:`, `"`, `|`, `?`, `*`, trailing dots or spaces, bare `.`, and Windows reserved names `CON`, `PRN`, `AUX`, `NUL`, `COM1` to `COM9`, `LPT1` to `LPT9`.

* `core/users.json` is rejected, it contains a slash
* `../x.json` is rejected, it contains traversal
* `CON` is rejected, it is a reserved device name

Validation runs in the constructor, so bad names fail before any Tauri call.

## Plaintext fallback carries a downgrade risk

`allowPlaintextFallback: true` retries a failed decrypt as plain JSON. That helps a one-time migration from plaintext to encrypted files, but it also lets swapped plaintext load where encrypted data was expected.

Leave it `false` in production. If a migration needs it, enable it for one release, rewrite the store, then turn it back off and verify the file starts with a `v{version}:` prefix.

## Bring your own encrypt and decrypt functions

Compatible signatures are:

```typescript
import type {
  EncryptFunction,
  DecryptFunction
} from '@pitzzahh/signaldb-adapter-tauri';
```

Use custom functions only when you already manage keys elsewhere. They must map an array to a string and back, and reject tampered input rather than returning a guess.

## Related pages

[Home](Home), [Installation](Installation), [Quick-Start](Quick-Start), [Usage-Examples](Usage-Examples), [Storage-Configuration](Storage-Configuration), [Performance-Tips](Performance-Tips), [Troubleshooting](Troubleshooting), [Migration-Guide](Migration-Guide).
