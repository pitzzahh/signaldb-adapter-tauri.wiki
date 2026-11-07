# Migration guide

Move from 3.x to 4.x, from browser storage to Tauri files, add encryption, and track version changes.

See also: [Quick-Start](Quick-Start), [Security-Guide](Security-Guide), [Storage-Configuration](Storage-Configuration).

## Move from 3.x to 4.x

Version 4.x targets `@signaldb/core` 2.x. SignalDB 2.x made collection writes async and replaced persistence adapters with storage adapters.

```typescript
// Before (3.x, core 1.x)
import { Collection } from '@signaldb/core';
import { adapter } from '@pitzzahh/signaldb-adapter-tauri';

const users = new Collection<User>({
  name: 'users',
  persistence: adapter<User>('users.json')
});
users.insert({ name: 'Ann' });
```

```typescript
// After (4.x, core 2.x)
import { Collection, DefaultDataAdapter } from '@signaldb/core';
import { adapter } from '@pitzzahh/signaldb-adapter-tauri';

const dataAdapter = new DefaultDataAdapter({
  storage: () => adapter<User>('users.json')
});

const users = new Collection<User>('users', dataAdapter);
await users.ready();
await users.insert({ name: 'Ann' }); // resolves to the new id
```

Step by step:

1. Upgrade `@signaldb/core` to 2.x.
2. Construct collections with `new Collection(name, dataAdapter)`. The old `persistence` option still works but is deprecated.
3. `await` every write. `insert` resolves to the id, `insertMany` to ids, `updateOne`/`removeOne`/`replaceOne` to counts.
4. Replace `await collection.isReady()` with `await collection.ready()`.
5. Drop `security.propagateCallbackErrors` if you set it. Storage adapters have no change callbacks, so the option is gone.
6. Update log filters: `Refusing to save` is now `refusing to write`, and `Failed to save <file>` is now `Failed to write <file>`.

No data migration. The 4.x on-disk format is byte-identical to 3.x: point the new adapter at the same filename and it reads what 3.x wrote, encrypted files included.

Staying on core 1.x? Keep the 3.x line: `npm install @pitzzahh/signaldb-adapter-tauri@lts-3.1`. It still gets security fixes.

## Move from localStorage or IndexedDB

Read the old rows with the platform API, insert them into a Tauri collection with awaited `insertMany`, then drop the old store. Migrate once at startup, behind a flag.

localStorage keeps v1 rows under the key `signaldb-collection-<name>`:

```typescript
import { Collection, DefaultDataAdapter } from '@signaldb/core';
import { adapter } from '@pitzzahh/signaldb-adapter-tauri';

interface User {
  id: string;
  name: string;
  email: string;
}

const dataAdapter = new DefaultDataAdapter({
  storage: () => adapter<User>('users.json')
});

const users = new Collection<User>('users', dataAdapter);
await users.ready();

const legacyKey = 'signaldb-collection-users';
const legacyData = localStorage.getItem(legacyKey);
if (legacyData != null) {
  await users.insertMany(JSON.parse(legacyData));
  localStorage.removeItem(legacyKey);
}
```

IndexedDB v1 rows live in the database `signaldb-<name>`, object store `items`:

```typescript
function readLegacyItems(name: string): Promise<any[]> {
  return new Promise((resolve, reject) => {
    const request = indexedDB.open(`signaldb-${name}`);
    request.onerror = () => reject(request.error);
    request.onsuccess = () => {
      const database = request.result;
      if (!database.objectStoreNames.contains('items')) {
        database.close();
        resolve([]);
        return;
      }
      const getAll = database.transaction('items').objectStore('items').getAll();
      getAll.onerror = () => reject(getAll.error);
      getAll.onsuccess = () => {
        database.close();
        resolve(getAll.result);
      };
    };
  });
}

const docsAdapter = new DefaultDataAdapter({
  storage: () => adapter<Doc>('docs.json')
});
const docs = new Collection<Doc>('docs', docsAdapter);
await docs.ready();

const legacyItems = await readLegacyItems('docs');
if (legacyItems.length > 0) await docs.insertMany(legacyItems);
indexedDB.deleteDatabase('signaldb-docs');
```

Notes on both paths:

| Rule | Reason |
| --- | --- |
| `await` the `insertMany` | collection writes are async and resolve after the file lands |
| Use a flat filename | `docs.json` stays in one `base_dir` |
| Migrate once at startup | repeated copies duplicate rows |
| Delete the old copy after | keeps the next launch from migrating again |

## Move from plaintext to encrypted

Create a new file with `createEncryption` plus `enforceEncryption`. Copy rows with `fetch` and awaited `insertMany`. Keep the old passphrase in a version map until no old files remain.

```typescript
import { Collection, DefaultDataAdapter } from '@signaldb/core';
import { adapter } from '@pitzzahh/signaldb-adapter-tauri';
import { createEncryption } from '@pitzzahh/signaldb-adapter-tauri/encryption';

interface User {
  id: string;
  name: string;
  email: string;
}

const plainAdapter = new DefaultDataAdapter({
  storage: () => adapter<User>('users.json')
});
const plain = new Collection<User>('plain-users', plainAdapter);

const { encrypt, decrypt } = createEncryption('user-supplied-passphrase-min-12-chars');

const secureAdapter = new DefaultDataAdapter({
  storage: () => adapter<User>('secure-users.json', {
    encrypt: (data: User[]) => encrypt(data),
    decrypt: (raw: string) => decrypt(raw) as Promise<User[]>,
    security: { enforceEncryption: true }
  })
});
const secure = new Collection<User>('secure-users', secureAdapter);
await Promise.all([plain.ready(), secure.ready()]);

const rows = plain.find({}).fetch();
if (rows.length > 0) {
  await secure.insertMany(rows);
}
```

Rotation uses the same map shape. New writes use `version`, old files still decrypt.

```typescript
const rotated = createEncryption(
  { 1: 'old-passphrase', 2: 'new-passphrase' },
  { version: 2, iterations: 100000 }
);

const rotatedAdapter = new DefaultDataAdapter({
  storage: () => adapter<User>('secure-users.json', {
    encrypt: (data: User[]) => rotated.encrypt(data),
    decrypt: (raw: string) => rotated.decrypt(raw) as Promise<User[]>,
    security: { enforceEncryption: true }
  })
});
const rotatedCollection = new Collection<User>('secure-users', rotatedAdapter);
await rotatedCollection.ready();
```

Keep `allowPlaintextFallback: false` except during the copy window. Leaving it on lets an attacker swap an encrypted file for plaintext. Delete the plaintext file once you verified the new one. See [Security-Guide](Security-Guide) for passphrase storage.

## Version notes worth knowing

| Version | Change | Action |
| --- | --- | --- |
| 4.0.0 | targets `@signaldb/core` 2.x, per-operation storage adapter, async writes | construct with `new Collection(name, dataAdapter)`, await writes, drop `propagateCallbackErrors`; data files carry over untouched |
| 3.1.0 | fail-closed writes (corrupt-file and temp-verify refusal), half-configured encryption rejected | fix corrupt files before retrying writes, pass `encrypt` and `decrypt` together |
| 3.0.0 | renames `createTauriFileSystemAdapter` to `adapter`, moves encryption to `/encryption` subpath | update imports, split the encryption import |
| 2.4.0 | writes run through a queue, filename checks reject more reserved names, short passphrases and low iterations warn | use flat names, keep passphrases at 12 chars or more with 100000 iterations or more |
| 2.3.0 | adds `createEncryption` with AES-256-GCM plus PBKDF2 and SHA-256 | replace any `btoa` encoding with `createEncryption`, old bytes need a plaintext to encrypted copy |
| 2.2.0 | reads throw on I/O errors, writes throw `refusing to write` when the current file is unreadable | fix reads before retrying writes, do not catch and ignore |

Details for 4.0.0:

| Area | Behavior |
| --- | --- |
| Writes | per-operation insert/replace/remove, serialized in order, atomic temp write plus rename, same-tick bursts share one rewrite, no-op writes skip the rewrite |
| Reads | `readAll`/`readIds`, corrupt plaintext reads as `[]` with a `[DATA]` warning, encrypted failures throw |
| Indexes | `createIndex`/`readIndex`/`dropIndex`, built on demand from the collection file, no sidecar files |
| Filenames | flat only, dotfiles allowed, max 255, rejects `..`, slashes, control chars, `<>:"\|?*`, trailing dots and spaces, bare `.`, and Windows reserved names |
| Encryption | fresh 16 byte salt plus 12 byte IV per write, on-disk `v{version}:{base64}` with chunked encoding, tamper fails decrypt, empty passphrase throws, short passphrase warns |
| Backups | off by default, names like `{file}.backup.{ts}.{uuid}`, pruned with `readDir` when `maxBackups` is exceeded |

Requires Node 18 or later, Tauri v2, SignalDB core 2.x, plus peers `@tauri-apps/api` 2.x and `@tauri-apps/plugin-fs` 2.x. Grant fs in `src-tauri/capabilities/default.json` with `fs:allow-exists`, `fs:allow-read-file`, `fs:allow-write-file`, `fs:allow-remove`, `fs:allow-rename`, `fs:allow-read-dir`, and `fs:scope` for `$APPLOCALDATA/*`.
