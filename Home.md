# Home

Filesystem persistence for SignalDB in Tauri v2 apps, with optional AES-256-GCM encryption.

## Install

```bash
npm install @pitzzahh/signaldb-adapter-tauri
```

This package has zero runtime dependencies and ships as a browser build, about 6.05 KB minified. You also need the peers listed under Prerequisites.

## Minimal example

```typescript
import { Collection, DefaultDataAdapter } from '@signaldb/core';
import { adapter } from '@pitzzahh/signaldb-adapter-tauri';

const dataAdapter = new DefaultDataAdapter({
  storage: () => adapter('users.json')
});

const users = new Collection('users', dataAdapter);
await users.ready();

await users.insert({ name: 'John Doe', email: 'john@example.com' });
```

Collection writes are async and resolve after the file lands. `insert` resolves to the new id, `find` returns a cursor, so call `.fetch()` to get the array. The snippet above stores plaintext, which is fine for throwaway local state and not for secrets.

## Behavior notes

```typescript
// readAll() always resolves to an array
// [] when the file is missing
```

Writes go to a temp file then rename over the original, so a crash mid write keeps the prior version. Concurrent writes run through a queue in order. Writes submitted in the same tick share one file rewrite, applied in order.

Missing files read as `[]`. Corrupt plaintext JSON also reads as `[]`, with a loud `[DATA]` console warning. Encrypted read failures throw, unless you set `allowPlaintextFallback: true`, which carries downgrade risk.

Writes throw `refusing to write` when they cannot read current state, instead of overwriting with partial data. Backups are off by default. Empty writes (`insert([])`, removing ids that are not there) skip the file rewrite entirely. Indexes are built from the collection file on demand, so there are no sidecar index files.

Filenames are flat only, max 255 chars. No paths, no `..`, no `/` or `\`, no null, newlines, or control chars, no `<>:"|?*`, no trailing dots or spaces, no bare `.`, no Windows reserved names like `CON`, `PRN`, `AUX`, `NUL`, `COM1` to `COM9`, `LPT1` to `LPT9`. Dotfiles such as `.todos.json` are allowed.

## Prerequisites

| Requirement | Version |
|---|---|
| Node | >=18 |
| Tauri | v2 |
| SignalDB core | 2.x |
| `@tauri-apps/api` | 2.x |
| `@tauri-apps/plugin-fs` | 2.x |

Tauri v2 fs permissions belong in `src-tauri/capabilities/default.json` with a tight `$APPLOCALDATA/*` scope. See Installation for the exact block.

## Supported versions

| Adapter | SignalDB core | Status |
|---|---|---|
| 4.x | 2.x | Latest, recommended |
| 3.1.x | 1.x | Supported (`lts-3.1` tag on npm) |
| 3.0.x and older 2.x lines | 1.x | See SECURITY.md in the repo |

The 4.x on-disk format is identical to 3.x, so upgrading the package never requires a data migration. Full policy, including which old lines still get security fixes, is in [SECURITY.md](https://github.com/pitzzahh/signaldb-adapter-tauri/blob/main/SECURITY.md).

## Guides

- [Installation](Installation): peers, capability block, verify import.
- [Quick-Start](Quick-Start): single Todo flow, async API, one encryption sample.
- [Usage-Examples](Usage-Examples): patterns for common collection shapes.
- [Security-Guide](Security-Guide): encryption, key storage, fallback risks.
- [Storage-Configuration](Storage-Configuration): `base_dir` and file locations.
- [Performance-Tips](Performance-Tips): queues, atomic writes, backup tradeoffs.
- [Troubleshooting](Troubleshooting): permission errors, corrupt files, decrypt failures.
- [Migration-Guide](Migration-Guide): moving from 3.x, from browser storage, and from plaintext to encrypted stores.

## License

MIT. See LICENSE in the repo root.
