# Usage examples

Three patterns that cover most apps. Each snippet runs against v2.4.0 as written. SignalDB calls stay sync, filenames stay flat, options use `base_dir`.

See [Quick-Start](Quick-Start) for setup and [Storage-Configuration](Storage-Configuration) for where files land.

## Prerequisites

Requirements are Node >= 18, Tauri v2, SignalDB core 1.x, and peers `@tauri-apps/api` 2.x plus `@tauri-apps/plugin-fs` 2.x.

The package has zero runtime dependencies, ships as a browser build, and is about 8.5 KB minified.

SignalDB is sync. `insert`, `insertMany`, `updateOne`, and `removeOne` return values directly, never promises. `find` returns a cursor, so call `.fetch()` to get an array.

## Typed collection with sync writes and cursor reads

Define an interface, attach the adapter, then use the collection directly. Collection methods stay sync, persistence stays behind the collection.

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

interface Note {
  id: string;
  title: string;
  body: string;
  createdAt: Date;
}

const notes = new Collection<Note>({
  name: 'notes',
  persistence: createTauriFileSystemAdapter('notes.json')
});

notes.insert({
  id: crypto.randomUUID(),
  title: 'First note',
  body: 'Hello from Tauri',
  createdAt: new Date()
});

const allNotes: Note[] = notes.find({}).fetch();
const first = notes.findOne({ title: 'First note' });

notes.updateOne(
  { id: allNotes[0].id },
  { $set: { body: 'Edited in place' } }
);
```

`find({}).fetch()` returns every document. `findOne` returns one document or `undefined`. Updates apply on the next save cycle, which the adapter queues and writes atomically.

Destructured collection methods keep working, since the adapter does not depend on `this` from the collection side.

## Multiple collections in different base directories

Give each collection its own flat file. Vary `base_dir` by data kind. Keep user data in `AppLocalData`, editable config in `AppConfig`, and regenerable data in `AppCache`.

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

interface Entry {
  id: string;
  text: string;
}

interface UiSettings {
  id: string;
  theme: 'light' | 'dark';
}

interface Preview {
  id: string;
  html: string;
}

const entries = new Collection<Entry>({
  name: 'entries',
  persistence: createTauriFileSystemAdapter('entries.json', {
    base_dir: BaseDirectory.AppLocalData
  })
});

const uiSettings = new Collection<UiSettings>({
  name: 'ui-settings',
  persistence: createTauriFileSystemAdapter('ui-settings.json', {
    base_dir: BaseDirectory.AppConfig
  })
});

const previews = new Collection<Preview>({
  name: 'previews',
  persistence: createTauriFileSystemAdapter('preview-cache.json', {
    base_dir: BaseDirectory.AppCache
  })
});

entries.insert({ id: 'e1', text: 'Keep this' });
uiSettings.insert({ id: 'ui', theme: 'dark' });
previews.insert({ id: 'p1', html: '<p>draft</p>' });

const darkMode = uiSettings.findOne({ id: 'ui' })?.theme === 'dark';
const entryCount = entries.find({}).fetch().length;
```

Filenames are flat names only. `entries.json` is fine, `core/entries.json` is rejected. Each `base_dir` needs matching `fs:scope` permission, see [Storage-Configuration](Storage-Configuration).

## Encrypted settings store

Small stores work the same way, with `encrypt` and `decrypt` added. `enforceEncryption` throws at construction time if either function is missing, so a plaintext adapter cannot slip in.

```typescript
import { Collection } from '@signaldb/core';
import {
  createEncryption,
  createTauriFileSystemAdapter
} from '@pitzzahh/signaldb-adapter-tauri';

// In production read this from a dialog or the OS keychain.
// It is a placeholder here, never commit a real passphrase.
const { encrypt, decrypt } = createEncryption('user-supplied-passphrase-12plus');

interface Setting {
  id: string;
  key: string;
  value: string;
}

const settings = new Collection<Setting>({
  name: 'settings',
  persistence: createTauriFileSystemAdapter('settings.json', {
    encrypt,
    decrypt,
    security: { enforceEncryption: true }
  })
});

function setSetting(key: string, value: string): void {
  const existing = settings.findOne({ key });
  if (existing) {
    settings.updateOne({ key }, { $set: { value } });
  } else {
    settings.insert({ id: key, key, value });
  }
}

function getSetting(key: string, fallback = ''): string {
  return settings.findOne({ key })?.value ?? fallback;
}

setSetting('theme', 'dark');
const theme = getSetting('theme', 'light');
```

Writes use a fresh salt and IV, so identical settings produce different files. Tampered files fail decryption instead of loading. Plaintext fallback stays off, so there is no silent downgrade. Details are in [Security-Guide](Security-Guide).

## Related pages

[Home](Home), [Installation](Installation), [Quick-Start](Quick-Start), [Security-Guide](Security-Guide), [Storage-Configuration](Storage-Configuration), [Performance-Tips](Performance-Tips), [Troubleshooting](Troubleshooting), [Migration-Guide](Migration-Guide).
