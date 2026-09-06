# Storage configuration

One file per collection, in one base directory. The default fits most apps, overrides cover the rest.

See [Usage-Examples](Usage-Examples) for collection code and [Security-Guide](Security-Guide) for encrypted stores.

## Default location

With no options the adapter writes to `BaseDirectory.AppLocalData` under a flat filename.

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

const adapter = createTauriFileSystemAdapter('data.json');
```

That resolves to the app data folder for the current platform. No directories are created outside the configured `base_dir`, and no path separators are allowed in the filename.

## Platform paths

| Platform | Default folder |
|---|---|
| Linux | `~/.local/share/[app-name]/` |
| Windows | `%APPDATA%/[app-name]/` |
| macOS | `~/Library/Application Support/[app-name]/` |

`[app-name]` comes from the Tauri bundle identifier. Exact resolution is done by the fs plugin, these are the standard locations.

## Choosing a base directory

Pass `base_dir` with a `BaseDirectory` member. The key is snake case.

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

const settings = new Collection({
  name: 'settings',
  persistence: createTauriFileSystemAdapter('settings.json', {
    base_dir: BaseDirectory.AppConfig
  })
});

settings.insert({ id: 'theme', value: 'dark' });
const theme = settings.findOne({ id: 'theme' });
```

Config files belong in `AppConfig`, user data in `AppLocalData`, regenerable output in `AppCache`. Pick by lifetime, not by file size.

## Base directories for desktop apps

Short list of members used by desktop apps. Other `BaseDirectory` members exist but rarely fit app storage.

| Member | Good for |
|---|---|
| `AppLocalData` | Databases, user data, default store |
| `AppData` | Roaming app data |
| `AppConfig` | Settings and preferences |
| `AppCache` | Regenerable cache |
| `AppLog` | Log exports |
| `Document` | User visible documents |
| `Download` | User visible downloads |
| `Temp` | Short lived scratch files |

`AppLocalData` is the default. `Temp` and `AppCache` may be cleared by the OS, so keep only replaceable data there.

## Tauri filesystem permissions

Tauri v2 denies file access by default. Grant it in `src-tauri/capabilities/default.json`.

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

Widen the scope only for the directories the app uses. Add `$APPCONFIG/*` when a collection uses `AppConfig`, add `$APPCACHE/*` when one uses `AppCache`. Keep each entry under its own app folder.

## Flat filenames only

Filenames are flat, max 255 characters. Dotfiles are allowed.

* `core/users.json` is rejected, it contains a slash
* `../x.json` is rejected, it contains traversal
* `CON` is rejected, it is a reserved device name

Rules in full: no `..`, `/`, `\`, null bytes, newlines, control characters, `<`, `>`, `:`, `"`, `|`, `?`, `*`, trailing dots or spaces, or bare `.`. Windows reserved names `CON`, `PRN`, `AUX`, `NUL`, `COM1` to `COM9`, and `LPT1` to `LPT9` are rejected with or without an extension.

One file per collection keeps atomic rename and backup cleanup simple. Use distinct names like `entries.json`, `ui-settings.json`, and `preview-cache.json` instead of folders.

## Multiple collections in one app

Match each collection to the directory that fits its lifetime. This pattern covers data, settings, and cache without extra helpers.

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

const entries = new Collection({
  name: 'entries',
  persistence: createTauriFileSystemAdapter('entries.json', {
    base_dir: BaseDirectory.AppLocalData
  })
});

const uiSettings = new Collection({
  name: 'ui-settings',
  persistence: createTauriFileSystemAdapter('ui-settings.json', {
    base_dir: BaseDirectory.AppConfig
  })
});

const previews = new Collection({
  name: 'previews',
  persistence: createTauriFileSystemAdapter('preview-cache.json', {
    base_dir: BaseDirectory.AppCache
  })
});

entries.insert({ id: 'e1', text: 'Keep this' });
const saved = entries.find({}).fetch();
```

Writes go to a temp file then rename over the original, so a crash keeps the prior version. Saves run through a queue, a missing file loads as `{ items: [] }`, and backups stay off unless `security.createBackups` is set.

## Related pages

[Home](Home), [Installation](Installation), [Quick-Start](Quick-Start), [Usage-Examples](Usage-Examples), [Security-Guide](Security-Guide), [Performance-Tips](Performance-Tips), [Troubleshooting](Troubleshooting), [Migration-Guide](Migration-Guide).
