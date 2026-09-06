# Home

Filesystem persistence for SignalDB in Tauri v2 apps, with optional AES-256-GCM encryption.

## Install

```bash
npm install @pitzzahh/signaldb-adapter-tauri
```

This package has zero runtime dependencies and ships as a browser build, about 8.5KB minified. You also need the peers listed under Prerequisites.

## Minimal example

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

const users = new Collection({
  name: 'users',
  persistence: createTauriFileSystemAdapter('users.json')
});

users.insert({ name: 'John Doe', email: 'john@example.com' });
```

Collection methods stay sync. `insert` returns the stored doc directly, `find` returns a cursor, so call `.fetch()` to get the array. The snippet above stores plaintext, which is fine for throwaway local state and not for secrets.

## Behavior notes

```typescript
// load() always resolves to this shape
// { items: [] } when the file is missing
```

Writes go to a temp file then rename over the original, so a crash mid write keeps the prior version. Concurrent saves run through a queue in order.

Missing files load as `{ items: [] }`. Corrupt plaintext JSON also loads as `{ items: [] }`, with a loud `[DATA]` console warning. Encrypted read failures throw, unless you set `allowPlaintextFallback: true`, which carries downgrade risk.

`save()` throws `Refusing to save` when it cannot read current state, instead of overwriting with partial data. Backups are off by default. Change callbacks receive `structuredClone` copies, so `Date` and `Map` survive intact.

Filenames are flat only, max 255 chars. No paths, no `..`, no `/` or `\`, no null, newlines, or control chars, no `<>:"|?*`, no trailing dots or spaces, no bare `.`, no Windows reserved names like `CON`, `PRN`, `AUX`, `NUL`, `COM1` to `COM9`, `LPT1` to `LPT9`. Dotfiles such as `.todos.json` are allowed.

## Prerequisites

| Requirement | Version |
|---|---|
| Node | >=18 |
| Tauri | v2 |
| SignalDB core | 1.x |
| `@tauri-apps/api` | 2.x |
| `@tauri-apps/plugin-fs` | 2.x |

Tauri v2 fs permissions belong in `src-tauri/capabilities/default.json` with a tight `$APPLOCALDATA/*` scope. See Installation for the exact block.

## Guides

- [Installation](Installation): peers, capability block, verify import.
- [Quick-Start](Quick-Start): single Todo flow, sync API, one encryption sample.
- [Usage-Examples](Usage-Examples): patterns for common collection shapes.
- [Security-Guide](Security-Guide): encryption, key storage, fallback risks.
- [Storage-Configuration](Storage-Configuration): `base_dir` and file locations.
- [Performance-Tips](Performance-Tips): queues, atomic writes, backup tradeoffs.
- [Troubleshooting](Troubleshooting): permission errors, corrupt files, decrypt failures.
- [Migration-Guide](Migration-Guide): moving from plaintext to encrypted stores.

## License

MIT. See LICENSE in the repo root.
