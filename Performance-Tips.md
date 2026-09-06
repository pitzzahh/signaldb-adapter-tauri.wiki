# Performance tips

Writes dominate cost here. Each save rewrites the full collection file with a temp write plus rename.

See also: [Quick-Start](Quick-Start), [Usage-Examples](Usage-Examples), [Storage-Configuration](Storage-Configuration), [Security-Guide](Security-Guide).

## How saves work

Saves run in order through a queue. The adapter finishes one read-modify-write before it starts the next.

Each save writes a temp file and renames it over the original. That keeps crash safety. It also means ten saves cost ten full writes.

| Operation | File I/O |
| --- | --- |
| `insert`, `updateOne`, `removeOne` | one queued save |
| `insertMany` | one queued save for the batch |
| `find().fetch()` | none, memory read |

## Batch writes with insertMany

Use one `insertMany` call for imports and seeds. It produces one save instead of N.

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

interface Todo {
  id: string;
  title: string;
  done: boolean;
}

const todos = new Collection<Todo>({
  name: 'todos',
  persistence: createTauriFileSystemAdapter<Todo>('todos.json')
});

const batch: Todo[] = Array.from({ length: 500 }, (_, i) => ({
  id: `todo-${i}`,
  title: `Task ${i}`,
  done: false
}));

todos.insertMany(batch);
```

Looping `insert` 500 times queues 500 saves. The batch above queues one. Prefer the batch for any bulk load.

## Do not await inserts in a loop

SignalDB writes are sync. `insert` and `insertMany` return ids, `updateOne` and `removeOne` return counts. None returns a promise.

```typescript
// One save, no extra waiting
todos.insertMany(batch);

// 500 queued saves for the same result
for (const item of batch) {
  todos.insert(item);
}
```

Awaiting each insert does not make the queue run faster. It only adds wait time around sync calls.

## Leave backups off for hot paths

Backups stay off by default. Each backup adds a read plus a write per save, plus pruning with `readDir`.

| Setting | Effect |
| --- | --- |
| `createBackups: false` | one temp write plus rename per save |
| `createBackups: true` | extra read plus write per save, files named `{file}.backup.{ts}.{uuid}` |

```typescript
const hotAdapter = createTauriFileSystemAdapter<Todo>('todos.json', {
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

const cache = new Collection<Todo>({
  name: 'scratch',
  persistence: createTauriFileSystemAdapter<Todo>('scratch.json', {
    base_dir: BaseDirectory.AppCache
  })
});

cache.insertMany(batch);
```

Smaller kept files also mean faster loads and saves. Split unrelated sets into separate collections and files instead of one giant store.

## Encryption and validation costs

`createEncryption` uses AES-256-GCM with PBKDF2 and SHA-256. Defaults are `version: 1` and `iterations: 100000`. Each write uses a fresh 16 byte salt and 12 byte IV.

Large encrypted payloads use chunked base64 internally. No setting is needed. Expect encrypted saves to cost more CPU than plaintext, roughly in line with payload size.

Keep `validateDecryptedData: true`. The default check is `Array.isArray`. Turning it off saves microseconds and risks loading bad data into memory.

```typescript
import {
  createEncryption,
  createTauriFileSystemAdapter
} from '@pitzzahh/signaldb-adapter-tauri';

const { encrypt, decrypt } = createEncryption('correct-horse-battery-staple-29');

const secureTodos = new Collection<Todo>({
  name: 'secure-todos',
  persistence: createTauriFileSystemAdapter<Todo>('secure-todos.json', {
    encrypt: (data: Todo[]) => encrypt(data),
    decrypt: (raw: string) => decrypt(raw) as Promise<Todo[]>,
    security: { validateDecryptedData: true }
  })
});

secureTodos.insertMany(batch.slice(0, 10));
```

## Limits

The adapter rewrites the whole file per save. Very large collections will feel slow no matter the settings. If one collection holds tens of megabytes, split it.

Change callbacks receive a `structuredClone` of items, so `Date` and `Map` values survive. Cloning large result sets still costs memory and time. Destructured adapter methods keep working because they do not rely on `this`.
