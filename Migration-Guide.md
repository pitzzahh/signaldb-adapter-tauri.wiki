# Migration guide

Move from browser storage to Tauri files, add encryption, and track version changes.

See also: [Quick-Start](Quick-Start), [Security-Guide](Security-Guide), [Storage-Configuration](Storage-Configuration).

## Move from localStorage or IndexedDB

The steps match for both browser adapters. Read old rows with `.fetch()`, insert them into a new Tauri collection with sync `insertMany`, then drop the old store.

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import createLocalStorageAdapter from '@signaldb/localstorage';

interface User {
  id: string;
  name: string;
  email: string;
}

const oldUsers = new Collection<User>({
  name: 'users',
  persistence: createLocalStorageAdapter('users')
});

const users = new Collection<User>({
  name: 'users',
  persistence: createTauriFileSystemAdapter<User>('users.json')
});

const oldData = oldUsers.find({}).fetch();
if (oldData.length > 0) {
  users.insertMany(oldData);
}

localStorage.removeItem('users');
```

The IndexedDB variant differs only in setup and cleanup.

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import createIndexedDBAdapter from '@signaldb/indexeddb';

interface Doc {
  id: string;
  title: string;
}

const oldDocs = new Collection<Doc>({
  name: 'docs',
  persistence: createIndexedDBAdapter('myapp', 'docs')
});

const docs = new Collection<Doc>({
  name: 'docs',
  persistence: createTauriFileSystemAdapter<Doc>('docs.json')
});

const docsData = oldDocs.find({}).fetch();
if (docsData.length > 0) {
  docs.insertMany(docsData);
}
```

Notes on both paths:

| Rule | Reason |
| --- | --- |
| Call `.fetch()` on `find()` | `find()` returns a Cursor, not an array |
| Call `insertMany` without await | collection writes are sync |
| Use a flat filename | `docs.json` stays in one `base_dir` |
| Migrate once at startup | repeated copies duplicate rows |

## Move from plaintext to encrypted

Create a new file with `createEncryption` plus `enforceEncryption`. Copy rows with `fetch` and sync `insertMany`. Keep the old passphrase in a version map until no old files remain.

```typescript
import { Collection } from '@signaldb/core';
import {
  createEncryption,
  createTauriFileSystemAdapter
} from '@pitzzahh/signaldb-adapter-tauri';

interface User {
  id: string;
  name: string;
  email: string;
}

const plain = new Collection<User>({
  name: 'plain-users',
  persistence: createTauriFileSystemAdapter<User>('users.json')
});

const { encrypt, decrypt } = createEncryption('user-supplied-passphrase-min-12-chars');

const secure = new Collection<User>({
  name: 'secure-users',
  persistence: createTauriFileSystemAdapter<User>('secure-users.json', {
    encrypt: (data: User[]) => encrypt(data),
    decrypt: (raw: string) => decrypt(raw) as Promise<User[]>,
    security: { enforceEncryption: true }
  })
});

const rows = plain.find({}).fetch();
if (rows.length > 0) {
  secure.insertMany(rows);
}
```

Rotation uses the same map shape. New writes use `version`, old files still decrypt.

```typescript
const rotated = createEncryption(
  { 1: 'old-passphrase', 2: 'new-passphrase' },
  { version: 2, iterations: 100000 }
);

const rotatedCollection = new Collection<User>({
  name: 'secure-users',
  persistence: createTauriFileSystemAdapter<User>('secure-users.json', {
    encrypt: (data: User[]) => rotated.encrypt(data),
    decrypt: (raw: string) => rotated.decrypt(raw) as Promise<User[]>,
    security: { enforceEncryption: true }
  })
});
```

Keep `allowPlaintextFallback: false` except during the copy window. Leaving it on lets an attacker swap an encrypted file for plaintext. Delete the plaintext file once you verified the new one. See [Security-Guide](Security-Guide) for passphrase storage.

## Version notes worth knowing

| Version | Change | Action |
| --- | --- | --- |
| 2.2.0 | load throws on I/O errors, save throws `Refusing to save` when the current file is unreadable | fix reads before retrying writes, do not catch and ignore |
| 2.3.0 | adds `createEncryption` with AES-256-GCM plus PBKDF2 and SHA-256 | replace any `btoa` encoding with `createEncryption`, old bytes need a plaintext to encrypted copy |
| 2.4.0 | saves run through a queue, filename checks reject more reserved names, short passphrases and low iterations warn | batch with `insertMany`, use flat names, keep passphrases at 12 chars or more with 100000 iterations or more |

Details for 2.4.0:

| Area | Behavior |
| --- | --- |
| Saves | serialized in order, atomic temp write plus rename, no interleaved read-modify-write |
| Filenames | flat only, dotfiles allowed, max 255, rejects `..`, slashes, control chars, `<>:"\|?*`, trailing dots and spaces, bare `.`, and Windows reserved names |
| Encryption | fresh 16 byte salt plus 12 byte IV per write, on-disk `v{version}:{base64}` with chunked encoding, tamper fails decrypt, empty passphrase throws, short passphrase warns |
| Backups | off by default, names like `{file}.backup.{ts}.{uuid}`, pruned with `readDir` when `maxBackups` is exceeded |

Requires Node 18 or later, Tauri v2, SignalDB core 1.x, plus peers `@tauri-apps/api` 2.x and `@tauri-apps/plugin-fs` 2.x. Grant fs in `src-tauri/capabilities/default.json` with `fs:allow-exists`, `fs:allow-read-file`, `fs:allow-write-file`, `fs:allow-remove`, `fs:allow-rename`, `fs:allow-read-dir`, and `fs:scope` for `$APPLOCALDATA/*`.
