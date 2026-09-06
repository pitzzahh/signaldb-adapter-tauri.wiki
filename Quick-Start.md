# Quick start

Persist a Todo collection to a flat file, with sync reads and writes.

## Define the shape

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

interface Todo {
  id: string;
  title: string;
  completed: boolean;
  createdAt: Date;
}
```

`Todo` needs `id` because SignalDB keys docs by it. `createdAt` stays a `Date` through `structuredClone` in change callbacks.

## Create the adapter and collection

```typescript
const adapter = createTauriFileSystemAdapter<Todo>('todos.json');

const todos = new Collection<Todo>({
  name: 'todos',
  persistence: adapter
});
```

`todos.json` is flat, no folders, which is required. The adapter defaults to `AppLocalData` via `base_dir`. Methods keep working when destructured. Change callbacks receive copies, so mutating callback args does not corrupt the store.

## Use the collection

```typescript
const inserted = todos.insert({
  id: crypto.randomUUID(),
  title: 'Write docs',
  completed: false,
  createdAt: new Date()
});

const all = todos.find({}).fetch();
console.log(all.length, inserted.id);

todos.updateOne({ id: inserted.id }, { $set: { completed: true } });

todos.removeOne({ id: inserted.id });
```

All collection methods are sync. `insert` returns the doc, `find` returns a cursor, so `.fetch()` gives the array. No `await` on these calls. `load()` underneath resolves to `{ items }`, with `{ items: [] }` for a missing file.

## Add encryption

```typescript
import { createEncryption } from '@pitzzahh/signaldb-adapter-tauri';

const { encrypt, decrypt } = createEncryption('correct horse battery staple');

const secureAdapter = createTauriFileSystemAdapter<Todo>('secure-todos.json', {
  encrypt,
  decrypt,
  security: { enforceEncryption: true }
});
```

This uses AES-256-GCM with PBKDF2 over SHA-256, 100000 iterations by default. Each write uses a fresh 16 byte salt and 12 byte IV, stored as `v{version}:{base64(salt||iv||ct+tag)}`.

Use a passphrase of 12 chars or more, empty passphrases throw. OWASP recommends 600000 iterations, the adapter warns below 100000. Decrypt rejects non array payloads. Leave `allowPlaintextFallback` false to avoid downgrade risk. Tampered files fail decrypt instead of loading.

## Limits to know

```typescript
// Flat names only, max 255 chars.
// Dotfiles are allowed, folders are not.
const ok = createTauriFileSystemAdapter<Todo>('todos.json');
```

Filenames reject `..`, `/`, `\`, null, newlines, control chars, `<>:"|?*`, trailing dots or spaces, bare `.`, and Windows reserved names. Max length is 255. Dotfiles are allowed.

Writes are atomic temp file plus rename, with queued saves. Corrupt plaintext loads as `{ items: [] }` with a `[DATA]` warning. Encrypted failures throw. `save()` throws `Refusing to save` if it cannot read current state. Backups stay off unless you opt in.

## Next steps

- [Storage-Configuration](Storage-Configuration): change `base_dir` and file locations.
- [Security-Guide](Security-Guide): key storage, rotation, validation options.
- [Usage-Examples](Usage-Examples): more collection patterns.
- [Performance-Tips](Performance-Tips): queues and write costs.
- [Troubleshooting](Troubleshooting): permissions and decrypt errors.
- [Migration-Guide](Migration-Guide): plaintext to encrypted moves.

License: MIT.
