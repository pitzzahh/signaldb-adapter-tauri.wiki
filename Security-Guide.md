# Security guide

Encryption is optional, plaintext is the default with a warning. Add `createEncryption` for anything beyond throwaway local state.

See [Usage-Examples](Usage-Examples) for wiring and [Storage-Configuration](Storage-Configuration) for file locations.

## Threat model

* Path traversal is rejected at construction time. Filenames with `..`, `/`, or `\` throw before any file access.
* AES-256-GCM authentication detects tampering. Modified ciphertext fails decryption instead of loading.
* No silent overwrite. Writes throw `refusing to write` when the current file cannot be read, instead of replacing it with a guess.
* Keys are non-extractable. Passphrases derive `CryptoKey` objects that the adapter never writes to disk.
* Plaintext default warns. An adapter without `encrypt` logs a `[SECURITY]` warning so plaintext storage stays visible.

Out of scope: OS level access to the unlocked keychain, memory inspection, side channels in the Web Crypto implementation, and rollback (a stale copy of a valid encrypted file still decrypts; swapping files needs local write access, at which point deletion is already possible).

## Basic encryption

One passphrase, default version 1, default 100,000 PBKDF2 iterations. Pair it with `enforceEncryption` so a missing function fails fast.

```typescript
import { adapter } from '@pitzzahh/signaldb-adapter-tauri';
import { createEncryption } from '@pitzzahh/signaldb-adapter-tauri/encryption';

// In production read this from a dialog or the OS keychain.
// It is a placeholder here, never commit a real passphrase.
const { encrypt, decrypt } = createEncryption('user-supplied-passphrase-12plus');

const secure = adapter('secure.json', {
  encrypt,
  decrypt,
  security: {
    enforceEncryption: true,
    allowPlaintextFallback: false
  }
});
```

Each write uses a fresh 16 byte salt and 12 byte IV, so equal inputs give unequal files. Decrypt rejects payloads that do not decode to an array. A missing file still reads as `[]`. A corrupt plaintext file reads as `[]` with a loud `[DATA]` warning. An encrypted failure throws unless `allowPlaintextFallback` is true.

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

## Storing the passphrase with Stronghold

Generate a random passphrase once, keep it in a Stronghold vault, and unlock the vault with a user-supplied password. Nothing is embedded in the bundle, so there is nothing to pull out of it by reverse engineering.

**1. Register the plugin** in `src-tauri/src/lib.rs` (see the [Stronghold plugin docs](https://tauri.app/plugin/stronghold/) for the current setup):

```rust
tauri::Builder::default()
    .plugin(tauri_plugin_stronghold::Builder::new(|password| {
        // Derive the snapshot key, e.g. with argon2 (see plugin docs).
        // Return the derived key bytes here.
        key.to_vec()
    }).build())
```

Add `"stronghold:default"` to your capability file's `permissions` alongside the fs permissions.

**2. Load or generate the passphrase** on the frontend:

```typescript
import { Stronghold } from '@tauri-apps/plugin-stronghold';
import { appDataDir } from '@tauri-apps/api/path';
import { adapter } from '@pitzzahh/signaldb-adapter-tauri';
import { createEncryption } from '@pitzzahh/signaldb-adapter-tauri/encryption';

async function loadPassphrase(vaultPassword: string): Promise<string> {
  const stronghold = await Stronghold.load(
    `${await appDataDir()}/vault.hold`,
    vaultPassword, // must come from the user (prompt), never hardcoded
  );
  let client;
  try {
    client = await stronghold.loadClient('signaldb');
  } catch {
    client = await stronghold.createClient('signaldb');
  }
  const store = client.getStore();

  const existing = await store.get('signaldb-passphrase');
  if (existing) return new TextDecoder().decode(existing);

  // First run: generate 256 bits of randomness, store, persist.
  const bytes = crypto.getRandomValues(new Uint8Array(32));
  const passphrase = btoa(String.fromCharCode(...bytes));
  await store.insert(
    'signaldb-passphrase',
    Array.from(new TextEncoder().encode(passphrase)),
  );
  await stronghold.save();
  return passphrase;
}

// vaultPassword comes from your login/unlock UI:
const { encrypt, decrypt } = createEncryption(await loadPassphrase(vaultPassword));

const secure = adapter('secure-data.json', {
  encrypt,
  decrypt,
  security: { enforceEncryption: true, allowPlaintextFallback: false },
});
```

The vault password is the only secret the user must remember, and the database passphrase is high-entropy randomness no one needs to type. Hardcoding `vaultPassword` instead of prompting just moves the embedded-secret problem one layer down. If a vault is overkill, the simpler secure option is to prompt for the database passphrase on every launch and skip Stronghold entirely.

## Security options

| Option | Default | Effect |
|---|---|---|
| `enforceEncryption` | `false` | Throws when `encrypt` or `decrypt` is missing |
| `allowPlaintextFallback` | `false` | Tries plaintext parse after decrypt failure when true |
| `validateDecryptedData` | `true` | Rejects decrypted data that fails validation |
| `dataValidator` | `Array.isArray` | Type guard used when validation is on |
| `createBackups` | `false` | Writes a timestamped backup before each write |
| `maxBackups` | `5` | How many backups to keep when backups are on |

`enforceEncryption` checks that both functions are present. `dataValidator` defaults to `Array.isArray`, supply a stricter guard to check item shape. Backups stay off by default because frequent writes would fill the directory quickly.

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

Compatible signatures are `(data: T[]) => Promise<string>` for encrypt and `(encrypted: string) => Promise<T[]>` for decrypt. Derive them from `AdapterOptions` when you need the types:

```typescript
import type { AdapterOptions } from '@pitzzahh/signaldb-adapter-tauri';

type EncryptFn<T> = NonNullable<AdapterOptions<T>['encrypt']>;
type DecryptFn<T> = NonNullable<AdapterOptions<T>['decrypt']>;
```

Use custom functions only when you already manage keys elsewhere. They must map an array to a string and back, and reject tampered input rather than returning a guess.

## Related pages

[Home](Home), [Installation](Installation), [Quick-Start](Quick-Start), [Usage-Examples](Usage-Examples), [Storage-Configuration](Storage-Configuration), [Performance-Tips](Performance-Tips), [Troubleshooting](Troubleshooting), [Migration-Guide](Migration-Guide).
