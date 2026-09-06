# Installation

Install the adapter, add peers, allow fs access, then check the import.

## Install the package

```bash
npm install @pitzzahh/signaldb-adapter-tauri
```

```bash
bun add @pitzzahh/signaldb-adapter-tauri
```

Use npm or bun. The package itself has zero runtime dependencies and ships as a browser build, about 8.5KB minified.

## Install peers

```bash
npm install @signaldb/core @tauri-apps/api @tauri-apps/plugin-fs
```

Versions that work with v2.4.0:

| Package | Range |
|---|---|
| `@signaldb/core` | `1.x` |
| `@tauri-apps/api` | `2.x` |
| `@tauri-apps/plugin-fs` | `2.x` |
| Node | `>=18` |
| Tauri | `v2` |

Install peers once per app. Skip this step only if your `package.json` already lists them.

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
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { Collection } from '@signaldb/core';

const adapter = createTauriFileSystemAdapter('verify.json');
const col = new Collection({ name: 'verify', persistence: adapter });
col.insert({ id: '1' });
```

That snippet uses a flat filename and sync `insert`. If TypeScript resolves both imports and `insert` returns a doc without `await`, the install is good.

## Still stuck

```bash
rm -rf node_modules package-lock.json
npm install
```

Clearing and reinstalling fixes most peer range mismatches. If fs calls still fail with permission errors, check the capability file path and scope first.

See [Troubleshooting](Troubleshooting) for permission errors, version mismatches, and corrupt file handling. For first use, continue with [Quick-Start](Quick-Start).
