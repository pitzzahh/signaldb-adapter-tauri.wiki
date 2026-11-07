# Performance tips

Writes dominate cost here. Each write rewrites the full collection file with a temp write plus rename.

See also: [Quick-Start](Quick-Start), [Usage-Examples](Usage-Examples), [Storage-Configuration](Storage-Configuration), [Security-Guide](Security-Guide).

## How writes work

Writes run in order through a queue. The adapter finishes one read-modify-write before it starts the next, and every queued write lands: none are skipped or merged.

Each write rewrites the temp file and renames it over the original. That keeps crash safety. It also means ten writes cost ten full rewrites.

| Operation | File I/O |
| --- | --- |
| `insert`, `updateOne`, `removeOne` | one queued write each |
| `insertMany` | one queued write per item (fans out concurrently) |
| `find().fetch()` | none, memory read |

## Batch with fewer round trips

`insertMany` is convenient but still performs one file rewrite per item, since the collection fans the batch out over concurrent inserts. The queue keeps those correct, but each pays a full rewrite. For a bulk seed of thousands of rows, call the adapter once instead: `await adapter.insert(rows)` performs a single read-modify-write. Do it before the collection is created, or restart the collection after, so its memory matches the seeded file.

```typescript
import { Collection, DefaultDataAdapter } from '@signaldb/core';
import { adapter } from '@pitzzahh/signaldb-adapter-tauri';

interface Todo {
  id: string;
  title: string;
  done: boolean;
}

const dataAdapter = new DefaultDataAdapter({
  storage: () => adapter<Todo>('todos.json')
});

const todos = new Collection<Todo>('todos', dataAdapter);
await todos.ready();

const batch: Todo[] = Array.from({ length: 500 }, (_, i) => ({
  id: `todo-${i}`,
  title: `Task ${i}`,
  done: false
}));

await todos.insertMany(batch);
```

Looping `await todos.insert(item)` 500 times costs the same 500 rewrites with 500 round trips. `insertMany` at least overlaps them through the queue. Either way, every write is awaited through to disk, so throughput is bounded by file I/O.

## No-op writes are free

`insert([])`, `replace([])`, `remove([])`, removing ids that are not there, and `removeAll` on an empty store return without touching the file. Update paths that sometimes match nothing therefore cost nothing on the file side. On encrypted stores this also skips a PBKDF2 derivation per call, which is the expensive part.

## Leave backups off for hot paths

Backups stay off by default. Each backup adds a read plus a write per write, plus pruning with `readDir`.

| Setting | Effect |
| --- | --- |
| `createBackups: false` | one temp write plus rename per write |
| `createBackups: true` | extra read plus write per write, files named `{file}.backup.{ts}.{uuid}` |

```typescript
const hotAdapter = adapter<Todo>('todos.json', {
  security: {
    createBackups: false,
    maxBackups: 5
  }
});
```

Turn backups on only for collections where history matters more than write speed. See [Storage-Configuration](Storage-Configuration) for paths and pruning.

## Pick AppCache for throwaway data

The default `base_dir` is `AppLocalData`. That fits data you keep. For caches you can rebuild, use `AppCache`.

```typescript
import { BaseDirectory } from '@tauri-apps/plugin-fs';

const dataAdapter = new DefaultDataAdapter({
  storage: () => adapter<Todo>('scratch.json', {
    base_dir: BaseDirectory.AppCache
  })
});

const cache = new Collection<Todo>('scratch', dataAdapter);
await cache.ready();
await cache.insertMany(batch);
```

Smaller kept files also mean faster reads and writes. Split unrelated sets into separate collections and files instead of one giant store.

## Encryption and validation costs

`createEncryption` uses AES-256-GCM with PBKDF2 and SHA-256. Defaults are `version: 1` and `iterations: 100000`. Each write uses a fresh 16 byte salt and 12 byte IV, and each write pays one PBKDF2 derivation at the configured iteration count. Key material is cached per passphrase, so only the per-message derivation repeats.

Large encrypted payloads use chunked base64 internally. No setting is needed. Expect encrypted writes to cost more CPU than plaintext, roughly in line with payload size plus the derivation.

Keep `validateDecryptedData: true`. The default check is `Array.isArray`. Turning it off saves microseconds and risks loading bad data into memory.

```typescript
import { adapter } from '@pitzzahh/signaldb-adapter-tauri';
import { createEncryption } from '@pitzzahh/signaldb-adapter-tauri/encryption';

const { encrypt, decrypt } = createEncryption('correct-horse-battery-staple-29');

const dataAdapter = new DefaultDataAdapter({
  storage: () => adapter<Todo>('secure-todos.json', {
    encrypt: (data: Todo[]) => encrypt(data),
    decrypt: (raw: string) => decrypt(raw) as Promise<Todo[]>,
    security: { validateDecryptedData: true }
  })
});

const secureTodos = new Collection<Todo>('secure-todos', dataAdapter);
await secureTodos.ready();
await secureTodos.insertMany(batch.slice(0, 10));
```

## Limits

The adapter rewrites the whole file per write. Very large collections will feel slow no matter the settings. If one collection holds tens of megabytes, split it.
