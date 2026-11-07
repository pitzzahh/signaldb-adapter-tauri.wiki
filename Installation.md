# Installation

Install the adapter, add peers, allow fs access, then check the import.

## Install the package

```bash
npm install @pitzzahh/signaldb-adapter-tauri
```

```bash
bun add @pitzzahh/signaldb-adapter-tauri
```

Use npm or bun. The package itself has zero runtime dependencies and ships as a browser build, about 6.05 KB minified.

## Install peers

```bash
npm install @signaldb/core @tauri-apps/api @tauri-apps/plugin-fs
```

Versions that work with v4.0.0:

| Package | Range |
|---|---|
| `@signaldb/core` | `2.x` |
| `@tauri-apps/api` | `2.x` |
| `@tauri-apps/plugin-fs` | `2.x` |
| Node | `>=18` |
| Tauri | `v2` |

Install peers once per app. Skip this step only if your `package.json` already lists them. If your app is still on `@signaldb/core` 1.x, install the 3.x line instead: `npm install @pitzzahh/signaldb-adapter-tauri@lts-3.1`.

## Grant filesystem access

```json
{
  "identifier": "main-capability",
  "windows": ["main"],
  "permissions": [
    "fs:allow-exists",
    "fs:allow-read-file",
    "fs:allow-write-file",
    "fs:allow-remove",
    "fs:allow-rename",
    "fs:allow-read-dir",
    {
      "identifier": "fs:scope",
      "allow": ["$APPLOCALDATA/*"]
    }
  ]
}
```

Put that block in `src-tauri/capabilities/default.json`. Tauri v2 denies fs access by default, so reads and writes fail without it. Keep the scope tight to `$APPLOCALDATA/*` so the adapter only touches its own directory.

## Verify import

```typescript
import { Collection, DefaultDataAdapter } from '@signaldb/core';
import { adapter } from '@pitzzahh/signaldb-adapter-tauri';

const dataAdapter = new DefaultDataAdapter({
  storage: () => adapter('verify.json')
});
const col = new Collection('verify', dataAdapter);
await col.ready();
const id = await col.insert({ id: '1' });
```

That snippet uses a flat filename and an awaited `insert` that resolves to the id. If TypeScript resolves both imports and `insert` returns `'1'`, the install is good.

## Still stuck

```bash
rm -rf node_modules package-lock.json
npm install
```

Clearing and reinstalling fixes most peer range mismatches. If fs calls still fail with permission errors, check the capability file path and scope first.

See [Troubleshooting](Troubleshooting) for permission errors, version mismatches, and corrupt file handling. For first use, continue with [Quick-Start](Quick-Start).
