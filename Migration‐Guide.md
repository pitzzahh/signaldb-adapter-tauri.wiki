# Migration Guide

This guide helps you migrate from other persistence adapters to the SignalDB Tauri adapter, upgrade between versions, and handle data migration scenarios.

## Migrating from Other Adapters

### 1. From Local Storage Adapter

If you're currently using a browser-based local storage adapter:

**Before (Browser Local Storage)**
```typescript
// Old browser-based approach
import { Collection } from '@signaldb/core';
import createLocalStorageAdapter from '@signaldb/localstorage';

const users = new Collection({
  name: 'users',
  persistence: createLocalStorageAdapter('users')
});
```

**After (Tauri File System)**
```typescript
// New Tauri-based approach
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

const users = new Collection({
  name: 'users',
  persistence: createTauriFileSystemAdapter('users.json')
});
```

**Migration Script**
```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import createLocalStorageAdapter from '@signaldb/localstorage';

async function migrateFromLocalStorage() {
  // Create temporary collection with old adapter
  const oldCollection = new Collection({
    name: 'users',
    persistence: createLocalStorageAdapter('users')
  });
  
  // Get all data from localStorage collection
  const allData = oldCollection.find({});
  
  // Create new collection with Tauri adapter
  const newCollection = new Collection({
    name: 'users',
    persistence: createTauriFileSystemAdapter('users.json')
  });
  
  // Insert all data to new collection
  if (allData.length > 0) {
    await newCollection.insertMany(allData);
    console.log(`Migrated ${allData.length} records from localStorage`);
  }
  
  // Optional: Clear localStorage data
  localStorage.removeItem('users');
}

// Run migration
await migrateFromLocalStorage();
```

### 2. From IndexedDB Adapter

**Before (IndexedDB)**
```typescript
import { Collection } from '@signaldb/core';
import createIndexedDBAdapter from '@signaldb/indexeddb';

const users = new Collection({
  name: 'users',
  persistence: createIndexedDBAdapter('myapp', 'users')
});
```

**After (Tauri File System)**
```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

const users = new Collection({
  name: 'users',
  persistence: createTauriFileSystemAdapter('users.json')
});
```

**Migration Script**
```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import createIndexedDBAdapter from '@signaldb/indexeddb';

async function migrateFromIndexedDB() {
  // Create temporary collection with old adapter
  const oldCollection = new Collection({
    name: 'users',
    persistence: createIndexedDBAdapter('myapp', 'users')
  });
  
  // Get all data
  const allData = oldCollection.find({});
  
  // Create new collection with Tauri adapter
  const newCollection = new Collection({
    name: 'users',
    persistence: createTauriFileSystemAdapter('users.json')
  });
  
  // Insert all data to new collection
  if (allData.length > 0) {
    await newCollection.insertMany(allData);
    console.log(`Migrated ${allData.length} records from IndexedDB`);
  }
}

// Run migration
await migrateFromIndexedDB();
```

### 3. From Memory Adapter

**Before (Memory Only)**
```typescript
import { Collection } from '@signaldb/core';

const users = new Collection({
  name: 'users'
  // No persistence - data lost on restart
});
```

**After (Persistent Storage)**
```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

const users = new Collection({
  name: 'users',
  persistence: createTauriFileSystemAdapter('users.json')
});
```

**Migration Benefits**
- Data survives app restarts
- Cross-platform compatibility
- Optional encryption support
- Backup capabilities

## Version Migration

### From v1.0.x to v2.0.x (Example)

**Breaking Changes (Hypothetical)**
```typescript
// v1.0.x
const adapter = createTauriFileSystemAdapter('data.json', {
  encryptFunction: async (data) => encrypt(data),
  decryptFunction: async (data) => decrypt(data)
});

// v2.0.x
const adapter = createTauriFileSystemAdapter('data.json', {
  encrypt: async (data) => encrypt(data), // Renamed
  decrypt: async (data) => decrypt(data), // Renamed
  security: {
    enforceEncryption: true // New security options
  }
});
```

**Migration Script**
```typescript
class VersionMigrator {
  async migrateV1ToV2(filename: string) {
    // Load data with v1.0.x adapter
    const v1Adapter = createTauriFileSystemAdapter(filename, {
      // v1.0.x configuration
    });
    
    const data = await v1Adapter.load();
    
    // Save with v2.0.x adapter
    const v2Adapter = createTauriFileSystemAdapter(filename, {
      encrypt: async (data) => this.encryptV2(data),
      decrypt: async (data) => this.decryptV2(data),
      security: {
        enforceEncryption: true,
        validateDecryptedData: true
      }
    });
    
    await v2Adapter.save(data);
    
    console.log('Migration from v1.0.x to v2.0.x completed');
  }
  
  private async encryptV2(data: any[]): Promise<string> {
    // v2.0.x encryption logic
    return JSON.stringify(data);
  }
  
  private async decryptV2(encrypted: string): Promise<any[]> {
    // v2.0.x decryption logic
    return JSON.parse(encrypted);
  }
}
```

## Data Structure Migration

### 1. Schema Evolution

**Old Schema**
```typescript
interface UserV1 {
  id: string;
  name: string;
  email: string;
}
```

**New Schema**
```typescript
interface UserV2 {
  id: string;
  firstName: string;
  lastName: string;
  email: string;
  createdAt: Date;
  updatedAt: Date;
}
```

**Migration Script**
```typescript
class SchemaMigrator {
  async migrateUserSchema(filename: string) {
    // Load old data
    const adapter = createTauriFileSystemAdapter(filename);
    const oldData: UserV1[] = await adapter.load();
    
    // Transform data
    const newData: UserV2[] = oldData.map(user => {
      const [firstName, ...lastNameParts] = user.name.split(' ');
      
      return {
        id: user.id,
        firstName,
        lastName: lastNameParts.join(' ') || '',
        email: user.email,
        createdAt: new Date(), // Default value
        updatedAt: new Date()
      };
    });
    
    // Save transformed data
    await adapter.save(newData);
    
    console.log(`Migrated ${newData.length} user records`);
  }
}
```

### 2. Data Type Migration

**Before (String IDs)**
```typescript
interface ItemV1 {
  id: string;
  value: string;
}
```

**After (Numeric IDs)**
```typescript
interface ItemV2 {
  id: number;
  value: string;
  legacyId?: string; // Keep for reference
}
```

**Migration Script**
```typescript
class DataTypeMigrator {
  async migrateStringToNumericIds(filename: string) {
    const adapter = createTauriFileSystemAdapter(filename);
    const oldData: ItemV1[] = await adapter.load();
    
    const newData: ItemV2[] = oldData.map((item, index) => ({
      id: index + 1, // Convert to numeric
      value: item.value,
      legacyId: item.id // Keep old ID for reference
    }));
    
    await adapter.save(newData);
    
    console.log(`Migrated ${newData.length} items to numeric IDs`);
  }
}
```

## Encryption Migration

### 1. Adding Encryption to Existing Data

**Before (Plain Text)**
```typescript
const adapter = createTauriFileSystemAdapter('data.json');
```

**After (Encrypted)**
```typescript
const adapter = createTauriFileSystemAdapter('data.json', {
  encrypt: async (data) => {
    const hasher = new Bun.CryptoHasher('sha256', 'secret-key');
    hasher.update(JSON.stringify(data));
    return hasher.digest('hex');
  },
  decrypt: async (encrypted) => {
    // Decrypt logic here
    return JSON.parse(encrypted);
  }
});
```

**Migration Script**
```typescript
class EncryptionMigrator {
  async addEncryptionToExistingData(filename: string, secretKey: string) {
    // Load plain text data
    const plainAdapter = createTauriFileSystemAdapter(filename);
    const data = await plainAdapter.load();
    
    // Create encrypted adapter
    const encryptedAdapter = createTauriFileSystemAdapter(filename, {
      encrypt: async (data) => {
        const hasher = new Bun.CryptoHasher('sha256', secretKey);
        hasher.update(JSON.stringify(data));
        return hasher.digest('hex');
      },
      decrypt: async (encrypted) => {
        // Decryption logic
        return JSON.parse(encrypted);
      }
    });
    
    // Save as encrypted
    await encryptedAdapter.save(data);
    
    console.log('Added encryption to existing data');
  }
}
```

### 2. Changing Encryption Methods

**Before (Simple Encryption)**
```typescript
const oldAdapter = createTauriFileSystemAdapter('data.json', {
  encrypt: async (data) => btoa(JSON.stringify(data)),
  decrypt: async (encoded) => JSON.parse(atob(encoded))
});
```

**After (Strong Encryption)**
```typescript
const newAdapter = createTauriFileSystemAdapter('data.json', {
  encrypt: async (data) => {
    const hasher = new Bun.CryptoHasher('sha256', 'strong-key');
    hasher.update(JSON.stringify(data));
    return hasher.digest('hex');
  },
  decrypt: async (encrypted) => {
    // Strong decryption logic
    return JSON.parse(encrypted);
  }
});
```

**Migration Script**
```typescript
class EncryptionUpgrader {
  async upgradeEncryption(filename: string, oldKey: string, newKey: string) {
    // Load with old encryption
    const oldAdapter = createTauriFileSystemAdapter(filename, {
      encrypt: async (data) => btoa(JSON.stringify(data)),
      decrypt: async (encoded) => JSON.parse(atob(encoded))
    });
    
    const data = await oldAdapter.load();
    
    // Save with new encryption
    const newAdapter = createTauriFileSystemAdapter(filename, {
      encrypt: async (data) => {
        const hasher = new Bun.CryptoHasher('sha256', newKey);
        hasher.update(JSON.stringify(data));
        return hasher.digest('hex');
      },
      decrypt: async (encrypted) => {
        // New decryption logic
        return JSON.parse(encrypted);
      }
    });
    
    await newAdapter.save(data);
    
    console.log('Upgraded encryption method');
  }
}
```

## File Location Migration

### 1. Moving Between Base Directories

**Before (AppCache)**
```typescript
const oldAdapter = createTauriFileSystemAdapter('data.json', {
  base_dir: BaseDirectory.AppCache
});
```

**After (AppLocalData)**
```typescript
const newAdapter = createTauriFileSystemAdapter('data.json', {
  base_dir: BaseDirectory.AppLocalData
});
```

**Migration Script**
```typescript
import { BaseDirectory } from '@tauri-apps/plugin-fs';

class LocationMigrator {
  async moveToNewLocation(
    filename: string,
    oldBaseDir: BaseDirectory,
    newBaseDir: BaseDirectory
  ) {
    // Load from old location
    const oldAdapter = createTauriFileSystemAdapter(filename, {
      base_dir: oldBaseDir
    });
    
    const data = await oldAdapter.load();
    
    // Save to new location
    const newAdapter = createTauriFileSystemAdapter(filename, {
      base_dir: newBaseDir
    });
    
    await newAdapter.save(data);
    
    console.log(`Moved ${filename} from ${oldBaseDir} to ${newBaseDir}`);
  }
}
```

### 2. Filename Changes

**Migration Script**
```typescript
class FilenameMigrator {
  async renameFile(oldFilename: string, newFilename: string) {
    // Load from old file
    const oldAdapter = createTauriFileSystemAdapter(oldFilename);
    const data = await oldAdapter.load();
    
    // Save to new file
    const newAdapter = createTauriFileSystemAdapter(newFilename);
    await newAdapter.save(data);
    
    // Optionally remove old file
    // await remove(oldFilename, { baseDir: BaseDirectory.AppLocalData });
    
    console.log(`Renamed ${oldFilename} to ${newFilename}`);
  }
}
```

## Automated Migration System

### 1. Migration Manager

```typescript
interface Migration {
  version: string;
  description: string;
  migrate: () => Promise<void>;
}

class MigrationManager {
  private migrations: Migration[] = [];
  private versionAdapter: ReturnType<typeof createTauriFileSystemAdapter>;
  
  constructor() {
    this.versionAdapter = createTauriFileSystemAdapter('version.json');
  }
  
  addMigration(migration: Migration): void {
    this.migrations.push(migration);
  }
  
  async getCurrentVersion(): Promise<string> {
    try {
      const versionData = await this.versionAdapter.load();
      return versionData[0]?.version || '0.0.0';
    } catch {
      return '0.0.0';
    }
  }
  
  async setVersion(version: string): Promise<void> {
    await this.versionAdapter.save([{ version, migratedAt: new Date() }]);
  }
  
  async runMigrations(): Promise<void> {
    const currentVersion = await this.getCurrentVersion();
    
    for (const migration of this.migrations) {
      if (this.shouldRunMigration(currentVersion, migration.version)) {
        console.log(`Running migration: ${migration.description}`);
        await migration.migrate();
        await this.setVersion(migration.version);
        console.log(`Migration completed: ${migration.version}`);
      }
    }
  }
  
  private shouldRunMigration(currentVersion: string, migrationVersion: string): boolean {
    // Simple version comparison (use semver library for production)
    return currentVersion < migrationVersion;
  }
}
```

### 2. Migration Usage

```typescript
const migrationManager = new MigrationManager();

// Add migrations
migrationManager.addMigration({
  version: '1.1.0',
  description: 'Add encryption to user data',
  migrate: async () => {
    const migrator = new EncryptionMigrator();
    await migrator.addEncryptionToExistingData('users.json', 'secret-key');
  }
});

migrationManager.addMigration({
  version: '1.2.0',
  description: 'Update user schema',
  migrate: async () => {
    const migrator = new SchemaMigrator();
    await migrator.migrateUserSchema('users.json');
  }
});

migrationManager.addMigration({
  version: '1.3.0',
  description: 'Move files to new location',
  migrate: async () => {
    const migrator = new LocationMigrator();
    await migrator.moveToNewLocation(
      'users.json',
      BaseDirectory.AppCache,
      BaseDirectory.AppLocalData
    );
  }
});

// Run all pending migrations
await migrationManager.runMigrations();
```

## Testing Migrations

### 1. Migration Tests

```typescript
import { expect, test } from 'bun:test';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

test('schema migration test', async () => {
  // Setup old data
  const adapter = createTauriFileSystemAdapter('migration-test.json');
  const oldData = [
    { id: '1', name: 'John Doe', email: 'john@example.com' }
  ];
  
  await adapter.save(oldData);
  
  // Run migration
  const migrator = new SchemaMigrator();
  await migrator.migrateUserSchema('migration-test.json');
  
  // Verify migration
  const newData = await adapter.load();
  
  expect(newData).toHaveLength(1);
  expect(newData[0]).toHaveProperty('firstName', 'John');
  expect(newData[0]).toHaveProperty('lastName', 'Doe');
  expect(newData[0]).toHaveProperty('email', 'john@example.com');
});
```

### 2. Rollback Testing

```typescript
class RollbackManager {
  async createBackup(filename: string): Promise<string> {
    const timestamp = Date.now();
    const backupFilename = `${filename}.backup.${timestamp}`;
    
    const originalAdapter = createTauriFileSystemAdapter(filename);
    const backupAdapter = createTauriFileSystemAdapter(backupFilename);
    
    const data = await originalAdapter.load();
    await backupAdapter.save(data);
    
    return backupFilename;
  }
  
  async rollback(filename: string, backupFilename: string): Promise<void> {
    const backupAdapter = createTauriFileSystemAdapter(backupFilename);
    const originalAdapter = createTauriFileSystemAdapter(filename);
    
    const backupData = await backupAdapter.load();
    await originalAdapter.save(backupData);
    
    console.log(`Rolled back ${filename} from ${backupFilename}`);
  }
}
```

## Migration Best Practices

### 1. Always Create Backups

```typescript
class SafeMigrator {
  async safelyMigrate(filename: string, migrationFn: () => Promise<void>): Promise<void> {
    const rollbackManager = new RollbackManager();
    
    try {
      // Create backup
      const backupFilename = await rollbackManager.createBackup(filename);
      console.log(`Backup created: ${backupFilename}`);
      
      // Run migration
      await migrationFn();
      
      console.log('Migration completed successfully');
    } catch (error) {
      console.error('Migration failed:', error);
      
      // Rollback option available
      throw error;
    }
  }
}
```

### 2. Validate Data After Migration

```typescript
class ValidationMigrator {
  async migrateWithValidation<T>(
    filename: string,
    migrationFn: () => Promise<void>,
    validator: (data: T[]) => boolean
  ): Promise<void> {
    await migrationFn();
    
    // Validate migrated data
    const adapter = createTauriFileSystemAdapter(filename);
    const data = await adapter.load();
    
    if (!validator(data)) {
      throw new Error('Migration validation failed');
    }
    
    console.log('Migration validation passed');
  }
}
```

### 3. Progressive Migration

```typescript
class ProgressiveMigrator {
  async migrateInBatches<T>(
    filename: string,
    batchSize: number,
    transformFn: (item: T) => T
  ): Promise<void> {
    const adapter = createTauriFileSystemAdapter(filename);
    const data = await adapter.load();
    
    const batches = [];
    for (let i = 0; i < data.length; i += batchSize) {
      batches.push(data.slice(i, i + batchSize));
    }
    
    const migratedData = [];
    
    for (const batch of batches) {
      const transformedBatch = batch.map(transformFn);
      migratedData.push(...transformedBatch);
      
      console.log(`Migrated batch: ${migratedData.length}/${data.length}`);
    }
    
    await adapter.save(migratedData);
  }
}
```

This comprehensive migration guide covers all aspects of moving to and upgrading the SignalDB Tauri adapter, ensuring smooth transitions and data integrity throughout the process.
