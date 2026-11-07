# Usage examples

Three patterns that cover most apps. Each snippet runs against v4.0.0 as written. SignalDB writes are async, filenames stay flat, options use `base_dir`.

See [Quick-Start](Quick-Start) for setup and [Storage-Configuration](Storage-Configuration) for where files land.

## Prerequisites

Requirements are Node >= 18, Tauri v2, SignalDB core 2.x, and peers `@tauri-apps/api` 2.x plus `@tauri-apps/plugin-fs` 2.x.

The package has zero runtime dependencies, ships as a browser build, and is about 6.05 KB minified.

SignalDB writes are async. `insert` resolves to the new id, `insertMany` to the new ids, `updateOne` and `removeOne` to counts. `find` returns a cursor, so call `.fetch()` to get an array.

## Typed collection with async writes and cursor reads

Define an interface, attach the adapter through a data adapter, then use the collection directly.

```typescript
import { Collection, DefaultDataAdapter } from '@signaldb/core';
import { adapter } from '@pitzzahh/signaldb-adapter-tauri';

interface Note {
  id: string;
  title: string;
  body: string;
  createdAt: Date;
}

const dataAdapter = new DefaultDataAdapter({
  storage: () => adapter<Note>('notes.json')
});

const notes = new Collection<Note>('notes', dataAdapter);
await notes.ready();

await notes.insert({
  id: crypto.randomUUID(),
  title: 'First note',
  body: 'Hello from Tauri',
  createdAt: new Date()
});

const allNotes: Note[] = notes.find({}).fetch();
const first = notes.findOne({ title: 'First note' });

await notes.updateOne(
  { id: allNotes[0].id },
  { $set: { body: 'Edited in place' } }
);
```

`find({}).fetch()` returns every document. `findOne` returns one document or `undefined`. Each awaited write lands on disk before it resolves, so there is no background-save window.

## Multiple collections in different base directories

Give each collection its own flat file. Vary `base_dir` by data kind. Keep user data in `AppLocalData`, editable config in `AppConfig`, and regenerable data in `AppCache`.

```typescript
import { Collection, DefaultDataAdapter } from '@signaldb/core';
import { adapter } from '@pitzzahh/signaldb-adapter-tauri';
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

const dataAdapter = new DefaultDataAdapter({
  storage: (name) => {
    if (name === 'entries') return adapter('entries.json');
    if (name === 'ui-settings') {
      return adapter('ui-settings.json', { base_dir: BaseDirectory.AppConfig });
    }
    if (name === 'previews') {
      return adapter('preview-cache.json', { base_dir: BaseDirectory.AppCache });
    }
  }
});

const entries = new Collection<Entry>('entries', dataAdapter);
const uiSettings = new Collection<UiSettings>('ui-settings', dataAdapter);
const previews = new Collection<Preview>('previews', dataAdapter);
await Promise.all([entries.ready(), uiSettings.ready(), previews.ready()]);

await entries.insert({ id: 'e1', text: 'Keep this' });
await uiSettings.insert({ id: 'ui', theme: 'dark' });
await previews.insert({ id: 'p1', html: '<p>draft</p>' });

const darkMode = uiSettings.findOne({ id: 'ui' })?.theme === 'dark';
const entryCount = entries.find({}).fetch().length;
```

One data adapter can serve every collection: its `storage` function picks the file per collection name. Filenames are flat names only. `entries.json` is fine, `core/entries.json` is rejected. Each `base_dir` needs matching `fs:scope` permission, see [Storage-Configuration](Storage-Configuration).

## Encrypted settings store

Small stores work the same way, with `encrypt` and `decrypt` added. `enforceEncryption` throws at construction time if either function is missing, so a plaintext adapter cannot slip in.

```typescript
import { Collection, DefaultDataAdapter } from '@signaldb/core';
import { adapter } from '@pitzzahh/signaldb-adapter-tauri';
import { createEncryption } from '@pitzzahh/signaldb-adapter-tauri/encryption';

// In production read this from a dialog or the OS keychain.
// It is a placeholder here, never commit a real passphrase.
const { encrypt, decrypt } = createEncryption('user-supplied-passphrase-12plus');

interface Setting {
  id: string;
  key: string;
  value: string;
}

const dataAdapter = new DefaultDataAdapter({
  storage: () => adapter<Setting>('settings.json', {
    encrypt,
    decrypt,
    security: { enforceEncryption: true }
  })
});

const settings = new Collection<Setting>('settings', dataAdapter);
await settings.ready();

async function setSetting(key: string, value: string): Promise<void> {
  const existing = settings.findOne({ key });
  if (existing) {
    await settings.updateOne({ key }, { $set: { value } });
  } else {
    await settings.insert({ id: key, key, value });
  }
}

function getSetting(key: string, fallback = ''): string {
  return settings.findOne({ key })?.value ?? fallback;
}

await setSetting('theme', 'dark');
const theme = getSetting('theme', 'light');
```

Writes use a fresh salt and IV, so identical settings produce different files. Tampered files fail decryption instead of loading. Plaintext fallback stays off, so there is no silent downgrade. Details are in [Security-Guide](Security-Guide).

## Related pages

[Home](Home), [Installation](Installation), [Quick-Start](Quick-Start), [Security-Guide](Security-Guide), [Storage-Configuration](Storage-Configuration), [Performance-Tips](Performance-Tips), [Troubleshooting](Troubleshooting), [Migration-Guide](Migration-Guide).
