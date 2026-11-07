# Troubleshooting

Common failures and fixes for file access, corrupt data, and validation.

See also: [Installation](Installation), [Storage-Configuration](Storage-Configuration), [Security-Guide](Security-Guide), [Performance-Tips](Performance-Tips).

## Permission errors

| Field | Detail |
| --- | --- |
| Symptom | read or write fails with a permission or scope denial |
| Cause | missing capability entries or scope too narrow |
| Fix | allow fs in `src-tauri/capabilities/default.json` with a tight scope |

Tauri v2 blocks fs access by default. Add the exact set the adapter needs. Keep the scope to `$APPLOCALDATA/*`.

```json
{
  "identifier": "main-capability",
  "windows": ["main"],
  "permissions": [
    "fs:allow-exists",
    "fs:allow-read-file",
    "fs:allow-write-file",
    "fs:allow-remove",
    "fs:allow-rename",
    "fs:allow-read-dir",
    {
      "identifier": "fs:scope",
      "allow": ["$APPLOCALDATA/*"]
    }
  ]
}
```

Do not put fs config under `tauri.conf.json`. Capabilities are the only place Tauri v2 reads for these permissions. See [Storage-Configuration](Storage-Configuration) for base dir choices.

## File not found, starts empty

| Field | Detail |
| --- | --- |
| Symptom | first run shows no rows |
| Cause | file does not exist yet, or filename or `base_dir` differs |
| Fix | confirm the flat filename and `base_dir`, then read through the collection |

A missing file is normal. The adapter reads `[]` and creates the file on setup.

```typescript
import { Collection, DefaultDataAdapter } from '@signaldb/core';
import { adapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

interface User {
  id: string;
  name: string;
}

const dataAdapter = new DefaultDataAdapter({
  storage: () => adapter<User>('users.json', {
    base_dir: BaseDirectory.AppLocalData
  })
});

const users = new Collection<User>('users', dataAdapter);
await users.ready();

const rows = users.find({}).fetch();
```

Check spelling and case. `users.json` and `Users.json` are different files. If you changed `base_dir`, the old file stays in the old location.

## Collection never becomes ready

| Field | Detail |
| --- | --- |
| Symptom | `await collection.ready()` rejects, or `isReady()` stays false |
| Cause | setup failed (often encrypt throwing) or the stored file cannot be read |
| Fix | pass `onError` to the data adapter to see the cause, then fix setup or the file |

```typescript
const dataAdapter = new DefaultDataAdapter({
  storage: () => adapter<User>('users.json'),
  onError: (name, error) => console.error(`storage failed for ${name}:`, error)
});
```

Without `onError`, setup failures are only logged with `console.error`. A collection whose stored data could not be loaded keeps working in memory, empty.

## Corrupt file

| Field | Detail |
| --- | --- |
| Symptom | plaintext read returns empty plus a loud `[DATA]` warning |
| Cause | half-written JSON, manual edit, or mixed plaintext and encrypted bytes |
| Fix | inspect the file, then delete it for a clean reset if the data is expendable |

Open the file in the app data dir and look for truncated JSON. If the content is not needed, remove the file and restart. The next run starts empty and recreates it.

Encrypted files behave differently. They throw instead of returning empty, so a bad decrypt never looks like missing data. See the next section.

## Decryption failures

| Field | Detail |
| --- | --- |
| Symptom | `Decryption failed` or `Unknown key version` |
| Cause | wrong passphrase, missing version entry, or tampered file |
| Fix | supply the right version map and keep old passphrases during rotation |

```typescript
import { Collection, DefaultDataAdapter } from '@signaldb/core';
import { adapter } from '@pitzzahh/signaldb-adapter-tauri';
import { createEncryption } from '@pitzzahh/signaldb-adapter-tauri/encryption';

interface User {
  id: string;
  name: string;
}

const { encrypt, decrypt } = createEncryption(
  { 1: 'old-passphrase-kept-here', 2: 'new-passphrase-kept-here' },
  { version: 2 }
);

const dataAdapter = new DefaultDataAdapter({
  storage: () => adapter<User>('secure-users.json', {
    encrypt: (data: User[]) => encrypt(data),
    decrypt: (raw: string) => decrypt(raw) as Promise<User[]>,
    security: { enforceEncryption: true }
  })
});

const secureUsers = new Collection<User>('secure-users', dataAdapter);
await secureUsers.ready();

const active = secureUsers.find({}).fetch();
```

Keep `allowPlaintextFallback: false`. Turning it on lets a swapped plaintext file load as if it were valid, which is a downgrade risk. Enable it only mid-migration, then turn it back off. See [Security-Guide](Security-Guide) for key storage.

## Validation errors

| Field | Detail |
| --- | --- |
| Symptom | `Data failed validation` or `Decrypted data failed validation` |
| Cause | decrypted JSON is not an array |
| Fix | return an array from custom `decrypt`, or fix the stored bytes |

The default `dataValidator` is `Array.isArray`. A custom decrypt that returns an object, string, or null will fail on purpose.

```typescript
import { Collection, DefaultDataAdapter } from '@signaldb/core';
import { adapter } from '@pitzzahh/signaldb-adapter-tauri';
import { createEncryption } from '@pitzzahh/signaldb-adapter-tauri/encryption';

interface User {
  id: string;
  name: string;
}

const { encrypt, decrypt } = createEncryption('long-enough-passphrase-42');

const dataAdapter = new DefaultDataAdapter({
  storage: () => adapter<User>('validated.json', {
    encrypt: (data: User[]) => encrypt(data),
    decrypt: (raw: string) => decrypt(raw) as Promise<User[]>,
    security: { validateDecryptedData: true }
  })
});

const validated = new Collection<User>('validated', dataAdapter);
await validated.ready();
```

Leave validation on. It catches corruption before bad rows reach memory. Supply a custom `dataValidator` only if your stored shape differs and you check it strictly.

## Refusing to write

| Field | Detail |
| --- | --- |
| Symptom | write throws `refusing to write` to prevent data loss |
| Cause | current file cannot be read, so overwrite would destroy state |
| Fix | repair the underlying read first, then retry the write |

Common triggers are denied fs scope, a locked file, or a failed decrypt. Check capabilities, confirm the file parses, then insert again. The adapter refuses the write rather than replacing unknown state with a partial copy.

One honest edge: SignalDB updates its in-memory copy before the storage write runs, so a refused write can leave memory ahead of disk. The file itself is never damaged. Recreate the collection (or restart the app) to resync memory from the file.

## Two processes writing one file

| Field | Detail |
| --- | --- |
| Symptom | updates vanish when the app runs twice |
| Cause | the write queue lives in memory, so two processes interleave read-modify-write |
| Fix | enforce single-instance so only one process owns the file |

Each process reads the file, applies its own change, and rewrites: the second rewrite silently drops the first process's change. The file itself never tears (rename is atomic), but updates are lost. Use the Tauri single-instance plugin if your app can launch twice.

## Invalid filename errors

| Field | Detail |
| --- | --- |
| Symptom | `Invalid filename` or `path traversal detected` at adapter creation |
| Cause | name contains a path or reserved token |
| Fix | use a flat name in one base directory |

Names are flat. No subdirs, no drives, no escapes. Dotfiles are allowed. Max length is 255.

| Use | Avoid | Reason |
| --- | --- | --- |
| `users.json` | `data/users.json` | slash means subdir |
| `.vault.json` | `../users.json` | parent reference |
| `notes-2026.json` | `CON.json` | Windows reserved name |
| `backup-1.json` | `backup-1.json.` | trailing dot rejected |
| `a.json` | `.` | bare dot rejected |

Reserved names include `CON`, `PRN`, `AUX`, `NUL`, `COM1` to `COM9`, and `LPT1` to `LPT9`, in any case and before any extension. Rejected chars include `/`, `\`, null, newlines, control chars, `<`, `>`, `:`, `"`, `|`, `?`, `*`, plus trailing dots and spaces.

```typescript
import { adapter } from '@pitzzahh/signaldb-adapter-tauri';

const ok = adapter('users.json');
const alsoOk = adapter('.vault.json');
```
