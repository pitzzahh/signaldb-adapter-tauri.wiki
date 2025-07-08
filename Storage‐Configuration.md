# Storage Configuration

This guide covers how to configure custom storage locations, manage directories, and optimize file storage for your SignalDB Tauri applications.

## Base Directory Options

The adapter uses Tauri's `BaseDirectory` enum to determine where files are stored. Here are all available options:

### Available Base Directories

The following directories are available via Tauri's `BaseDirectory` enum:

| Directory | Enum Value | Description | Use Case |
|-----------|------------|-------------|----------|
| `AppLocalData` | `15` | App-specific local data directory | User data, databases, persistent storage |
| `AppData` | `14` | App-specific data directory | Application data files |
| `AppConfig` | `13` | App configuration directory | Settings, preferences, configuration files |
| `AppCache` | `16` | App cache directory | Temporary cache, computed data |
| `AppLog` | `17` | App logs directory | Application logs, debug information |
| `Audio` | `1` | User's audio directory | Audio files |
| `Cache` | `2` | System cache directory | System-wide cache |
| `Config` | `3` | System config directory | System-wide configuration |
| `Data` | `4` | System data directory | System-wide data |
| `Desktop` | `18` | User's desktop directory | Desktop files |
| `Document` | `6` | User's documents directory | User documents |
| `Download` | `7` | User's downloads directory | Downloaded files |
| `Executable` | `19` | Executable directory | Application executables |
| `Font` | `20` | Font directory | System fonts |
| `Home` | `21` | User's home directory | User home folder |
| `LocalData` | `5` | Local data directory | Local application data |
| `Picture` | `8` | User's pictures directory | Images, photos |
| `Public` | `9` | Public directory | Shared public files |
| `Resource` | `11` | App resource directory | Application resources, assets |
| `Runtime` | `22` | Runtime directory | Runtime data, temporary files |
| `Temp` | `12` | Temporary directory | Temporary files |
| `Template` | `23` | Template directory | File templates |
| `Video` | `10` | User's videos directory | Video files |

> **Note**: Platform-specific paths are automatically resolved by Tauri. For detailed platform mappings, refer to the [Tauri path API documentation](https://v2.tauri.app/reference/javascript/api/namespacepath/).

## Basic Configuration

### Default Configuration

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

// Uses AppLocalData by default
const adapter = createTauriFileSystemAdapter('data.json');
```

### Custom Base Directory

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

const adapter = createTauriFileSystemAdapter('config.json', {
  base_dir: BaseDirectory.AppConfig
});
```

## Recommended Storage Patterns

### 1. Application Data Structure

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

class AppStorage {
  // User data - persistent across app versions
  static userData = createTauriFileSystemAdapter('users.json', {
    base_dir: BaseDirectory.AppLocalData
  });
  
  // Configuration - settings and preferences
  static config = createTauriFileSystemAdapter('config.json', {
    base_dir: BaseDirectory.AppConfig
  });
  
  // Cache - temporary data that can be regenerated
  static cache = createTauriFileSystemAdapter('cache.json', {
    base_dir: BaseDirectory.AppCache
  });
  
  // Logs - debugging and audit information
  static logs = createTauriFileSystemAdapter('app-logs.json', {
    base_dir: BaseDirectory.AppLog
  });
  
  // Temporary data - cleared on restart
  static temp = createTauriFileSystemAdapter('temp-data.json', {
    base_dir: BaseDirectory.Temp
  });
}
```

### 2. Environment-Based Configuration

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

class EnvironmentStorage {
  private static getBaseDir(): BaseDirectory {
    const env = process.env.NODE_ENV || 'development';
    
    switch (env) {
      case 'production':
        return BaseDirectory.AppLocalData;
      case 'development':
        return BaseDirectory.AppCache; // Easier to clear during development
      case 'testing':
        return BaseDirectory.Temp; // Temporary for tests
      default:
        return BaseDirectory.AppLocalData;
    }
  }
  
  static createAdapter(filename: string) {
    return createTauriFileSystemAdapter(filename, {
      base_dir: this.getBaseDir()
    });
  }
}

// Usage
const userAdapter = EnvironmentStorage.createAdapter('users.json');
const configAdapter = EnvironmentStorage.createAdapter('config.json');
```

### 3. User-Specific Storage

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

class UserStorage {
  constructor(private userId: string) {}
  
  // User-specific data
  getUserDataAdapter(filename: string) {
    return createTauriFileSystemAdapter(`user-${this.userId}-${filename}`, {
      base_dir: BaseDirectory.AppLocalData
    });
  }
  
  // User preferences
  getUserConfigAdapter(filename: string) {
    return createTauriFileSystemAdapter(`user-${this.userId}-${filename}`, {
      base_dir: BaseDirectory.AppConfig
    });
  }
  
  // User cache
  getUserCacheAdapter(filename: string) {
    return createTauriFileSystemAdapter(`user-${this.userId}-${filename}`, {
      base_dir: BaseDirectory.AppCache
    });
  }
}

// Usage
const userStorage = new UserStorage('user123');
const userProjects = userStorage.getUserDataAdapter('projects.json');
const userSettings = userStorage.getUserConfigAdapter('settings.json');
```

## Advanced Storage Management

### 1. Storage Quotas and Limits

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

class QuotaManager {
  private maxFileSize: number;
  private maxFiles: number;
  
  constructor(maxFileSize: number = 10 * 1024 * 1024, maxFiles: number = 100) {
    this.maxFileSize = maxFileSize; // 10MB default
    this.maxFiles = maxFiles;
  }
  
  createAdapter(filename: string, baseDir: BaseDirectory = BaseDirectory.AppLocalData) {
    return createTauriFileSystemAdapter(filename, {
      base_dir: baseDir,
      encrypt: async (data) => {
        const serialized = JSON.stringify(data);
        
        // Check size limit
        if (serialized.length > this.maxFileSize) {
          throw new Error(`Data size (${serialized.length}) exceeds limit (${this.maxFileSize})`);
        }
        
        // Check file count (simplified - in practice, you'd implement proper file counting)
        console.log(`Storing ${serialized.length} bytes in ${filename}`);
        
        return serialized;
      },
      decrypt: async (encrypted) => {
        return JSON.parse(encrypted);
      }
    });
  }
}

// Usage
const quotaManager = new QuotaManager(5 * 1024 * 1024, 50); // 5MB, 50 files
const adapter = quotaManager.createAdapter('limited-data.json');
```

### 2. Multi-Location Storage

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

class MultiLocationStorage {
  private primary: ReturnType<typeof createTauriFileSystemAdapter>;
  private backup: ReturnType<typeof createTauriFileSystemAdapter>;
  
  constructor(filename: string) {
    this.primary = createTauriFileSystemAdapter(filename, {
      base_dir: BaseDirectory.AppLocalData
    });
    
    this.backup = createTauriFileSystemAdapter(`backup-${filename}`, {
      base_dir: BaseDirectory.AppCache
    });
  }
  
  async save(data: any[]): Promise<void> {
    try {
      // Save to primary location
      await this.primary.save(data);
      
      // Save backup copy
      await this.backup.save(data);
    } catch (error) {
      console.error('Failed to save to primary location:', error);
      
      // Try backup location only
      await this.backup.save(data);
    }
  }
  
  async load(): Promise<any[]> {
    try {
      // Try primary first
      return await this.primary.load();
    } catch (error) {
      console.warn('Primary location failed, trying backup:', error);
      
      // Fallback to backup
      return await this.backup.load();
    }
  }
}
```

### 3. Storage Migration

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';
import { exists } from '@tauri-apps/plugin-fs';

class StorageMigrator {
  async migrateStorage(
    oldFilename: string,
    newFilename: string,
    oldBaseDir: BaseDirectory = BaseDirectory.AppLocalData,
    newBaseDir: BaseDirectory = BaseDirectory.AppLocalData
  ): Promise<void> {
    // Check if old file exists
    const oldExists = await exists(oldFilename, { baseDir: oldBaseDir });
    if (!oldExists) {
      console.log('No old file to migrate');
      return;
    }
    
    // Create adapters
    const oldAdapter = createTauriFileSystemAdapter(oldFilename, {
      base_dir: oldBaseDir
    });
    
    const newAdapter = createTauriFileSystemAdapter(newFilename, {
      base_dir: newBaseDir
    });
    
    try {
      // Load from old location
      const data = await oldAdapter.load();
      
      // Save to new location
      await newAdapter.save(data);
      
      // Optionally remove old file
      // await remove(oldFilename, { baseDir: oldBaseDir });
      
      console.log(`Successfully migrated from ${oldFilename} to ${newFilename}`);
    } catch (error) {
      console.error('Migration failed:', error);
      throw error;
    }
  }
}

// Usage
const migrator = new StorageMigrator();
await migrator.migrateStorage(
  'old-data.json',
  'new-data.json',
  BaseDirectory.AppCache,
  BaseDirectory.AppLocalData
);
```

## File Organization Strategies

### 1. Hierarchical Structure

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

class HierarchicalStorage {
  // Core data
  static users = createTauriFileSystemAdapter('core/users.json', {
    base_dir: BaseDirectory.AppLocalData
  });
  
  static projects = createTauriFileSystemAdapter('core/projects.json', {
    base_dir: BaseDirectory.AppLocalData
  });
  
  // User preferences
  static userPrefs = createTauriFileSystemAdapter('prefs/user-settings.json', {
    base_dir: BaseDirectory.AppConfig
  });
  
  static appPrefs = createTauriFileSystemAdapter('prefs/app-settings.json', {
    base_dir: BaseDirectory.AppConfig
  });
  
  // Cache
  static uiCache = createTauriFileSystemAdapter('cache/ui-state.json', {
    base_dir: BaseDirectory.AppCache
  });
  
  static dataCache = createTauriFileSystemAdapter('cache/computed-data.json', {
    base_dir: BaseDirectory.AppCache
  });
}
```

### 2. Date-Based Storage

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

class DateBasedStorage {
  static createDatedAdapter(prefix: string, baseDir: BaseDirectory = BaseDirectory.AppLocalData) {
    const date = new Date().toISOString().split('T')[0]; // YYYY-MM-DD
    const filename = `${prefix}-${date}.json`;
    
    return createTauriFileSystemAdapter(filename, {
      base_dir: baseDir
    });
  }
  
  static createHourlyAdapter(prefix: string, baseDir: BaseDirectory = BaseDirectory.AppCache) {
    const date = new Date();
    const dateStr = date.toISOString().split('T')[0]; // YYYY-MM-DD
    const hour = date.getHours().toString().padStart(2, '0');
    const filename = `${prefix}-${dateStr}-${hour}.json`;
    
    return createTauriFileSystemAdapter(filename, {
      base_dir: baseDir
    });
  }
}

// Usage
const dailyLogs = DateBasedStorage.createDatedAdapter('logs');
const hourlyMetrics = DateBasedStorage.createHourlyAdapter('metrics');
```

### 3. Feature-Based Storage

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

class FeatureStorage {
  // Authentication feature
  static auth = {
    users: createTauriFileSystemAdapter('auth/users.json', {
      base_dir: BaseDirectory.AppLocalData
    }),
    sessions: createTauriFileSystemAdapter('auth/sessions.json', {
      base_dir: BaseDirectory.AppCache
    }),
    tokens: createTauriFileSystemAdapter('auth/tokens.json', {
      base_dir: BaseDirectory.AppLocalData
    })
  };
  
  // Project management feature
  static projects = {
    data: createTauriFileSystemAdapter('projects/data.json', {
      base_dir: BaseDirectory.AppLocalData
    }),
    settings: createTauriFileSystemAdapter('projects/settings.json', {
      base_dir: BaseDirectory.AppConfig
    }),
    cache: createTauriFileSystemAdapter('projects/cache.json', {
      base_dir: BaseDirectory.AppCache
    })
  };
  
  // Analytics feature
  static analytics = {
    events: createTauriFileSystemAdapter('analytics/events.json', {
      base_dir: BaseDirectory.AppLog
    }),
    metrics: createTauriFileSystemAdapter('analytics/metrics.json', {
      base_dir: BaseDirectory.AppLocalData
    })
  };
}
```

## Performance Optimization

### 1. Storage Location by Access Pattern

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

class PerformanceOptimizedStorage {
  // Frequently accessed data - use fastest storage
  static createHighPerformanceAdapter(filename: string) {
    return createTauriFileSystemAdapter(filename, {
      base_dir: BaseDirectory.AppCache, // Usually fastest
      security: {
        createBackups: false // No backups for performance
      }
    });
  }
  
  // Rarely accessed data - use stable storage
  static createStableAdapter(filename: string) {
    return createTauriFileSystemAdapter(filename, {
      base_dir: BaseDirectory.AppLocalData,
      security: {
        createBackups: true,
        maxBackups: 3
      }
    });
  }
  
  // Configuration data - balance of performance and stability
  static createConfigAdapter(filename: string) {
    return createTauriFileSystemAdapter(filename, {
      base_dir: BaseDirectory.AppConfig,
      security: {
        createBackups: true,
        maxBackups: 1
      }
    });
  }
}
```

### 2. Lazy Loading Storage

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

class LazyStorageManager {
  private adapters: Map<string, ReturnType<typeof createTauriFileSystemAdapter>> = new Map();
  
  getAdapter(name: string, filename: string, baseDir: BaseDirectory = BaseDirectory.AppLocalData) {
    if (!this.adapters.has(name)) {
      this.adapters.set(name, createTauriFileSystemAdapter(filename, {
        base_dir: baseDir
      }));
    }
    
    return this.adapters.get(name)!;
  }
  
  // Preload critical adapters
  async preload(criticalAdapters: string[]): Promise<void> {
    const promises = criticalAdapters.map(name => {
      const adapter = this.adapters.get(name);
      return adapter?.load();
    });
    
    await Promise.all(promises);
  }
}

// Usage
const storage = new LazyStorageManager();

// Lazy creation
const users = storage.getAdapter('users', 'users.json');
const projects = storage.getAdapter('projects', 'projects.json');

// Preload critical data
await storage.preload(['users', 'projects']);
```

## Storage Best Practices

### 1. Choose Appropriate Base Directory

```typescript
// ✅ Good: Use AppLocalData for user data
const userData = createTauriFileSystemAdapter('users.json', {
  base_dir: BaseDirectory.AppLocalData
});

// ✅ Good: Use AppConfig for settings
const settings = createTauriFileSystemAdapter('settings.json', {
  base_dir: BaseDirectory.AppConfig
});

// ✅ Good: Use AppCache for temporary data
const cache = createTauriFileSystemAdapter('cache.json', {
  base_dir: BaseDirectory.AppCache
});

// ❌ Bad: Using Document for app data
const badExample = createTauriFileSystemAdapter('app-data.json', {
  base_dir: BaseDirectory.Document // Users can accidentally delete this
});
```

### 2. File Naming Conventions

```typescript
// ✅ Good: Descriptive, hierarchical names
const userProfiles = createTauriFileSystemAdapter('users/profiles.json');
const appSettings = createTauriFileSystemAdapter('config/app-settings.json');
const uiCache = createTauriFileSystemAdapter('cache/ui-state.json');

// ❌ Bad: Generic names
const data1 = createTauriFileSystemAdapter('data.json');
const file2 = createTauriFileSystemAdapter('file.json');
```

### 3. Storage Lifecycle Management

```typescript
class StorageLifecycleManager {
  private adapters: Map<string, any> = new Map();
  
  async initialize(): Promise<void> {
    // Initialize all adapters
    console.log('Initializing storage...');
  }
  
  async cleanup(): Promise<void> {
    // Clean up cache files
    console.log('Cleaning up temporary storage...');
  }
  
  async backup(): Promise<void> {
    // Create backups of important data
    console.log('Creating storage backups...');
  }
  
  async restore(): Promise<void> {
    // Restore from backups if needed
    console.log('Restoring from backups...');
  }
}
```

## Platform-Specific Considerations

### Windows

```typescript
// Windows-specific storage considerations
const windowsAdapter = createTauriFileSystemAdapter('data.json', {
  base_dir: BaseDirectory.AppLocalData // Maps to %APPDATA%
});

// Consider Windows path length limits (260 characters)
const shortFilename = createTauriFileSystemAdapter('data.json'); // ✅ Good
const longFilename = createTauriFileSystemAdapter('very-long-filename-that-might-cause-issues.json'); // ⚠️ Be careful
```

### macOS

```typescript
// macOS-specific storage considerations
const macAdapter = createTauriFileSystemAdapter('data.json', {
  base_dir: BaseDirectory.AppLocalData // Maps to ~/Library/Application Support/
});

// Consider macOS sandbox restrictions
const sandboxSafeAdapter = createTauriFileSystemAdapter('data.json', {
  base_dir: BaseDirectory.AppLocalData // Always safe in sandbox
});
```

### Linux

```typescript
// Linux-specific storage considerations
const linuxAdapter = createTauriFileSystemAdapter('data.json', {
  base_dir: BaseDirectory.AppLocalData // Maps to ~/.local/share/
});

// Consider XDG Base Directory specification
const xdgCompliantConfig = createTauriFileSystemAdapter('config.json', {
  base_dir: BaseDirectory.AppConfig // Maps to ~/.config/
});
```

This comprehensive guide covers all aspects of storage configuration for your SignalDB Tauri applications, helping you choose the right storage locations and patterns for your specific needs.
