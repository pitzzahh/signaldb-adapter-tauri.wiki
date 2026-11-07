# Quick start

Persist a Todo collection to a flat file, with async writes and cursor reads.

## Define the shape

```typescript
import { Collection, DefaultDataAdapter } from '@signaldb/core';
import { adapter } from '@pitzzahh/signaldb-adapter-tauri';

interface Todo {
  id: string;
  title: string;
  completed: boolean;
  createdAt: Date;
}
```

`Todo` needs `id` because SignalDB keys docs by it. `createdAt` is stored as an ISO string in the file, like all JSON values.

## Create the adapter and collection

```typescript
const dataAdapter = new DefaultDataAdapter({
  storage: () => adapter<Todo>('todos.json')
});

const todos = new Collection<Todo>('todos', dataAdapter);
await todos.ready();
```

`todos.json` is flat, no folders, which is required. The adapter defaults to `AppLocalData` via `base_dir`. `ready()` resolves once the file is read into memory.

## Use the collection

```typescript
const id = await todos.insert({
  id: crypto.randomUUID(),
  title: 'Write docs',
  completed: false,
  createdAt: new Date()
});

const all = todos.find({}).fetch();
console.log(all.length, id);

await todos.updateOne({ id }, { $set: { completed: true } });

await todos.removeOne({ id });
```

Writes are async and resolve after the file lands: `insert` resolves to the id, `updateOne` and `removeOne` to a count. `find` returns a cursor, so `.fetch()` gives the array. Reads underneath resolve to `[]` for a missing file.

## Add encryption

```typescript
import { createEncryption } from '@pitzzahh/signaldb-adapter-tauri/encryption';

const { encrypt, decrypt } = createEncryption('correct horse battery staple');

const secureAdapter = adapter<Todo>('secure-todos.json', {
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
const ok = adapter<Todo>('todos.json');
```

Filenames reject `..`, `/`, `\`, null, newlines, control chars, `<>:"|?*`, trailing dots or spaces, bare `.`, and Windows reserved names. Max length is 255. Dotfiles are allowed.

Writes are atomic temp file plus rename, with queued writes. Corrupt plaintext reads as `[]` with a `[DATA]` warning. Encrypted failures throw. Writes throw `refusing to write` if they cannot read current state. Backups stay off unless you opt in.

## Next steps

- [Storage-Configuration](Storage-Configuration): change `base_dir` and file locations.
- [Security-Guide](Security-Guide): key storage, rotation, validation options.
- [Usage-Examples](Usage-Examples): more collection patterns.
- [Performance-Tips](Performance-Tips): queues and write costs.
- [Troubleshooting](Troubleshooting): permissions and decrypt errors.
- [Migration-Guide](Migration-Guide): 3.x to 4.x, browser storage, and plaintext to encrypted moves.

License: MIT.
