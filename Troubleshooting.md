# Troubleshooting

This guide covers common issues and solutions when using the SignalDB Tauri adapter.

## Common Issues

### 1. File Permission Errors

#### Problem
```
Error: Permission denied (os error 13)
```

#### Causes
- Insufficient file system permissions
- Tauri app doesn't have required permissions
- File locked by another process

#### Solutions

**Check Tauri Permissions (Capabilities)**

> **⚠️ Important**: In Tauri v2, permissions are configured in **capabilities** (not in the root of `tauri.conf.json`).

Ensure your capability configuration in `src-tauri/capabilities/default.json` includes the necessary filesystem permissions:

```json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "main-capability",
  "description": "Capability for the main window with filesystem access",
  "windows": ["main"],
  "permissions": [
    "fs:default",
    {
      "identifier": "fs:allow-read-file",
      "allow": [
        { "path": "$APPLOCALDATA" },
        { "path": "$APPLOCALDATA/**/*" },
        { "path": "$APPDATA" },
        { "path": "$APPDATA/**/*" },
        { "path": "$APPCONFIG" },
        { "path": "$APPCONFIG/**/*" },
        { "path": "$APPCACHE" },
        { "path": "$APPCACHE/**/*" }
      ]
    },
    {
      "identifier": "fs:allow-write-file",
      "allow": [
        { "path": "$APPLOCALDATA" },
        { "path": "$APPLOCALDATA/**/*" },
        { "path": "$APPDATA" },
        { "path": "$APPDATA/**/*" },
        { "path": "$APPCONFIG" },
        { "path": "$APPCONFIG/**/*" },
        { "path": "$APPCACHE" },
        { "path": "$APPCACHE/**/*" }
      ]
    },
    {
      "identifier": "fs:allow-mkdir",
      "allow": [
        { "path": "$APPLOCALDATA" },
        { "path": "$APPLOCALDATA/**/*" },
        { "path": "$APPDATA" },
        { "path": "$APPDATA/**/*" },
        { "path": "$APPCONFIG" },
        { "path": "$APPCONFIG/**/*" },
        { "path": "$APPCACHE" },
        { "path": "$APPCACHE/**/*" }
      ]
    }
  ]
**Alternative: For development, use broader scope**

```json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "main-capability",
  "description": "Capability for the main window with filesystem access",
  "windows": ["main"],
  "permissions": [
    "fs:default",
    {
      "identifier": "fs:scope",
      "allow": [
        { "path": "$APPLOCALDATA" },
        { "path": "$APPLOCALDATA/**/*" },
        { "path": "$APPDATA" },
        { "path": "$APPDATA/**/*" },
        { "path": "$APPCONFIG" },
        { "path": "$APPCONFIG/**/*" },
        { "path": "$APPCACHE" },
        { "path": "$APPCACHE/**/*" }
      ]
    }
  ]
}
```

**Security Features:**
- **Path Traversal Prevention**: Tauri automatically prevents `../` path traversal attacks
- **Scoped Access**: Runtime variables like `$APPDATA` are resolved securely by Tauri
- **Window Isolation**: Each window can have different permission levels using capabilities

**Use Proper Base Directory**
```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

// ✅ Good: Use app-specific directories
const adapter = createTauriFileSystemAdapter('data.json', {
  base_dir: BaseDirectory.AppLocalData
});

// ❌ Bad: System directories that might not have write access
const badAdapter = createTauriFileSystemAdapter('data.json', {
  base_dir: BaseDirectory.Home
});
```

**Handle Permission Errors Gracefully**
```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

const adapter = createTauriFileSystemAdapter('data.json');

try {
  await adapter.save(data);
} catch (error) {
  if (error.message.includes('Permission denied')) {
    console.error('Permission denied - check Tauri permissions');
    // Try alternative storage location
    const fallbackAdapter = createTauriFileSystemAdapter('data.json', {
      base_dir: BaseDirectory.Temp
    });
    await fallbackAdapter.save(data);
  }
}
```

### 2. File Not Found Errors

#### Problem
```
Error: No such file or directory (os error 2)
```

#### Causes
- File doesn't exist and auto-creation failed
- Incorrect base directory
- Path issues

#### Solutions

**Check if File Exists Before Reading**
```typescript
import { exists } from '@tauri-apps/plugin-fs';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

const adapter = createTauriFileSystemAdapter('data.json');

const fileExists = await exists('data.json', { 
  baseDir: BaseDirectory.AppLocalData 
});

if (!fileExists) {
  console.log('File does not exist, will be created on first write');
  await adapter.save([]); // Initialize with empty array
}
```

**Handle Missing Files Gracefully**
```typescript
const adapter = createTauriFileSystemAdapter('data.json', {
  decrypt: async (encrypted) => {
    try {
      return JSON.parse(encrypted);
    } catch (error) {
      console.warn('Failed to parse data, returning empty array');
      return [];
    }
  }
});
```

### 3. Data Corruption Issues

#### Problem
```
Error: Unexpected token in JSON at position 0
```

#### Causes
- Corrupted JSON file
- Interrupted write operations
- Encryption/decryption failures

#### Solutions

**Implement Data Validation**
```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

const adapter = createTauriFileSystemAdapter('data.json', {
  security: {
    validateDecryptedData: true,
    dataValidator: (data: unknown): data is any[] => {
      if (!Array.isArray(data)) {
        console.error('Data is not an array');
        return false;
      }
      
      return data.every(item => 
        typeof item === 'object' && 
        item !== null && 
        typeof item.id === 'string'
      );
    }
  },
  decrypt: async (encrypted) => {
    try {
      const data = JSON.parse(encrypted);
      return data;
    } catch (error) {
      console.error('Data corruption detected, returning empty array');
      return [];
    }
  }
});
```

**Use Backup Strategy**
```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

class RobustAdapter {
  private primary: ReturnType<typeof createTauriFileSystemAdapter>;
  private backup: ReturnType<typeof createTauriFileSystemAdapter>;
  
  constructor(filename: string) {
    this.primary = createTauriFileSystemAdapter(filename);
    this.backup = createTauriFileSystemAdapter(`${filename}.backup`);
  }
  
  async save(data: any[]): Promise<void> {
    try {
      // Save to backup first
      await this.backup.save(data);
      
      // Then save to primary
      await this.primary.save(data);
    } catch (error) {
      console.error('Failed to save to primary, backup may be available');
      throw error;
    }
  }
  
  async load(): Promise<any[]> {
    try {
      return await this.primary.load();
    } catch (error) {
      console.warn('Primary file corrupted, trying backup');
      try {
        return await this.backup.load();
      } catch (backupError) {
        console.error('Both primary and backup failed');
        return [];
      }
    }
  }
}
```

### 4. Encryption/Decryption Failures

#### Problem
```
Error: Authentication failed - invalid password or corrupted data
```

#### Causes
- Wrong encryption key
- Data tampering
- Encryption algorithm mismatch

#### Solutions

**Implement Robust Error Handling**
```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

const adapter = createTauriFileSystemAdapter('secure.json', {
  encrypt: async (data) => {
    try {
      const hasher = new Bun.CryptoHasher('sha256', 'secret-key');
      hasher.update(JSON.stringify(data));
      return hasher.digest('hex');
    } catch (error) {
      console.error('Encryption failed:', error);
      throw new Error('Failed to encrypt data');
    }
  },
  decrypt: async (encrypted) => {
    try {
      // Verify data integrity first
      if (!encrypted || typeof encrypted !== 'string') {
        throw new Error('Invalid encrypted data format');
      }
      
      // Attempt decryption
      return JSON.parse(encrypted);
    } catch (error) {
      console.error('Decryption failed:', error);
      
      // Try fallback or recovery
      return [];
    }
  },
  security: {
    allowPlaintextFallback: false, // Prevent security bypass
    propagateCallbackErrors: true // Show encryption errors
  }
});
```

**Key Rotation Recovery**
```typescript
class KeyRotationAdapter {
  private keys: string[] = ['current-key', 'previous-key', 'old-key'];
  
  async decrypt(encrypted: string): Promise<any[]> {
    for (const key of this.keys) {
      try {
        const hasher = new Bun.CryptoHasher('sha256', key);
        hasher.update(encrypted);
        const decrypted = hasher.digest('hex');
        
        // If successful, re-encrypt with current key
        if (key !== this.keys[0]) {
          console.log('Re-encrypting with current key');
          // Re-encrypt logic here
        }
        
        return JSON.parse(decrypted);
      } catch (error) {
        console.warn(`Failed to decrypt with key ${key}`);
        continue;
      }
    }
    
    throw new Error('Failed to decrypt with any available key');
  }
}
```

### 5. Performance Issues

#### Problem
```
Slow save/load operations
High memory usage
```

#### Causes
- Large data sets
- Inefficient encryption
- Too many backup files

#### Solutions

**Optimize for Large Data Sets**
```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

// For large datasets, disable backups
const optimizedAdapter = createTauriFileSystemAdapter('large-data.json', {
  security: {
    createBackups: false, // Disable for performance
    validateDecryptedData: false // Skip validation for speed
  }
});

// Use streaming for very large data
class StreamingAdapter {
  private baseAdapter: ReturnType<typeof createTauriFileSystemAdapter>;
  
  constructor(filename: string) {
    this.baseAdapter = createTauriFileSystemAdapter(filename);
  }
  
  async saveChunked(data: any[], chunkSize: number = 1000): Promise<void> {
    for (let i = 0; i < data.length; i += chunkSize) {
      const chunk = data.slice(i, i + chunkSize);
      const chunkFilename = `chunk-${Math.floor(i / chunkSize)}.json`;
      
      const chunkAdapter = createTauriFileSystemAdapter(chunkFilename);
      await chunkAdapter.save(chunk);
    }
  }
}
```

**Memory Optimization**
```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

class MemoryEfficientAdapter {
  private adapter: ReturnType<typeof createTauriFileSystemAdapter>;
  
  constructor(filename: string) {
    this.adapter = createTauriFileSystemAdapter(filename, {
      encrypt: async (data) => {
        // Use compression for large data
        const json = JSON.stringify(data);
        return btoa(json); // Simple compression alternative
      },
      decrypt: async (compressed) => {
        const json = atob(compressed);
        return JSON.parse(json);
      }
    });
  }
  
  async saveOptimized(data: any[]): Promise<void> {
    // Remove unnecessary fields
    const optimized = data.map(item => {
      const { ...essential } = item;
      return essential;
    });
    
    await this.adapter.save(optimized);
  }
}
```

## Debugging Tools

### 1. Debug Mode

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

const debugAdapter = createTauriFileSystemAdapter('debug.json', {
  encrypt: async (data) => {
    console.log('Encrypting data:', data.length, 'items');
    const start = performance.now();
    
    const result = JSON.stringify(data);
    
    console.log('Encryption took:', performance.now() - start, 'ms');
    return result;
  },
  decrypt: async (encrypted) => {
    console.log('Decrypting data, size:', encrypted.length);
    const start = performance.now();
    
    const result = JSON.parse(encrypted);
    
    console.log('Decryption took:', performance.now() - start, 'ms');
    return result;
  },
  security: {
    propagateCallbackErrors: true, // Show all errors
    validateDecryptedData: true
  }
});
```

### 2. Logging Wrapper

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

class LoggingAdapter {
  private adapter: ReturnType<typeof createTauriFileSystemAdapter>;
  private logger: (message: string, ...args: any[]) => void;
  
  constructor(filename: string, logger = console.log) {
    this.logger = logger;
    this.adapter = createTauriFileSystemAdapter(filename);
  }
  
  async save(data: any[]): Promise<void> {
    try {
      this.logger(`Saving ${data.length} items`);
      await this.adapter.save(data);
      this.logger('Save successful');
    } catch (error) {
      this.logger('Save failed:', error);
      throw error;
    }
  }
  
  async load(): Promise<any[]> {
    try {
      this.logger('Loading data');
      const data = await this.adapter.load();
      this.logger(`Loaded ${data.length} items`);
      return data;
    } catch (error) {
      this.logger('Load failed:', error);
      throw error;
    }
  }
}
```

### 3. Health Check

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { exists } from '@tauri-apps/plugin-fs';

class HealthChecker {
  private adapter: ReturnType<typeof createTauriFileSystemAdapter>;
  private filename: string;
  
  constructor(filename: string) {
    this.filename = filename;
    this.adapter = createTauriFileSystemAdapter(filename);
  }
  
  async checkHealth(): Promise<{
    fileExists: boolean;
    readable: boolean;
    writable: boolean;
    dataValid: boolean;
    issues: string[];
  }> {
    const issues: string[] = [];
    
    // Check file existence
    const fileExists = await exists(this.filename, { 
      baseDir: BaseDirectory.AppLocalData 
    });
    
    if (!fileExists) {
      issues.push('File does not exist');
    }
    
    // Check readability
    let readable = false;
    let dataValid = false;
    
    try {
      const data = await this.adapter.load();
      readable = true;
      dataValid = Array.isArray(data);
      
      if (!dataValid) {
        issues.push('Data is not a valid array');
      }
    } catch (error) {
      issues.push(`Read error: ${error.message}`);
    }
    
    // Check writability
    let writable = false;
    
    try {
      await this.adapter.save([]);
      writable = true;
    } catch (error) {
      issues.push(`Write error: ${error.message}`);
    }
    
    return {
      fileExists,
      readable,
      writable,
      dataValid,
      issues
    };
  }
}

// Usage
const healthChecker = new HealthChecker('data.json');
const health = await healthChecker.checkHealth();

if (health.issues.length > 0) {
  console.error('Health check failed:', health.issues);
} else {
  console.log('Health check passed');
}
```

## Error Recovery Strategies

### 1. Automatic Recovery

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

class RecoveryAdapter {
  private adapter: ReturnType<typeof createTauriFileSystemAdapter>;
  private backupAdapter: ReturnType<typeof createTauriFileSystemAdapter>;
  
  constructor(filename: string) {
    this.adapter = createTauriFileSystemAdapter(filename);
    this.backupAdapter = createTauriFileSystemAdapter(`${filename}.recovery`);
  }
  
  async saveWithRecovery(data: any[]): Promise<void> {
    // Save to backup first
    await this.backupAdapter.save(data);
    
    try {
      await this.adapter.save(data);
    } catch (error) {
      console.error('Primary save failed, backup is available');
      throw error;
    }
  }
  
  async loadWithRecovery(): Promise<any[]> {
    try {
      return await this.adapter.load();
    } catch (error) {
      console.warn('Primary load failed, trying recovery');
      
      try {
        const recoveryData = await this.backupAdapter.load();
        
        // Restore primary from backup
        await this.adapter.save(recoveryData);
        
        return recoveryData;
      } catch (recoveryError) {
        console.error('Recovery failed, returning empty array');
        return [];
      }
    }
  }
}
```

### 2. Data Repair

```typescript
class DataRepair {
  static repairCorruptedData(data: any): any[] {
    if (!data) return [];
    
    if (typeof data === 'string') {
      try {
        data = JSON.parse(data);
      } catch {
        return [];
      }
    }
    
    if (!Array.isArray(data)) {
      return [];
    }
    
    // Repair individual items
    return data.map((item, index) => {
      if (typeof item !== 'object' || item === null) {
        return { id: `repaired-${index}`, data: item };
      }
      
      if (!item.id) {
        item.id = `repaired-${index}`;
      }
      
      return item;
    });
  }
}

const adapter = createTauriFileSystemAdapter('data.json', {
  decrypt: async (encrypted) => {
    try {
      const data = JSON.parse(encrypted);
      return DataRepair.repairCorruptedData(data);
    } catch (error) {
      console.error('Data repair failed:', error);
      return [];
    }
  }
});
```

## Testing and Validation

### 1. Integration Tests

```typescript
import { expect, test } from 'bun:test';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

test('adapter integration test', async () => {
  const adapter = createTauriFileSystemAdapter('test.json');
  
  const testData = [
    { id: '1', name: 'Test 1' },
    { id: '2', name: 'Test 2' }
  ];
  
  // Test save
  await adapter.save(testData);
  
  // Test load
  const loaded = await adapter.load();
  expect(loaded).toEqual(testData);
  
  // Test update
  const updated = [
    { id: '1', name: 'Updated 1' },
    { id: '2', name: 'Test 2' }
  ];
  
  await adapter.save(updated);
  const reloaded = await adapter.load();
  expect(reloaded).toEqual(updated);
});

test('error handling test', async () => {
  const adapter = createTauriFileSystemAdapter('test.json', {
    decrypt: async (encrypted) => {
      throw new Error('Simulated decryption error');
    }
  });
  
  try {
    await adapter.load();
    expect(true).toBe(false); // Should not reach here
  } catch (error) {
    expect(error.message).toBe('Simulated decryption error');
  }
});
```

### 2. Load Testing

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

async function loadTest() {
  const adapter = createTauriFileSystemAdapter('load-test.json');
  
  // Create large dataset
  const largeData = Array.from({ length: 10000 }, (_, i) => ({
    id: `item-${i}`,
    name: `Item ${i}`,
    value: Math.random()
  }));
  
  console.log('Starting load test...');
  
  // Save test
  const saveStart = performance.now();
  await adapter.save(largeData);
  const saveTime = performance.now() - saveStart;
  
  console.log(`Save time: ${saveTime.toFixed(2)}ms`);
  
  // Load test
  const loadStart = performance.now();
  const loaded = await adapter.load();
  const loadTime = performance.now() - loadStart;
  
  console.log(`Load time: ${loadTime.toFixed(2)}ms`);
  console.log(`Loaded ${loaded.length} items`);
  
  // Multiple operations test
  const operationsStart = performance.now();
  
  for (let i = 0; i < 10; i++) {
    await adapter.save([...largeData, { id: `new-${i}`, name: `New ${i}` }]);
  }
  
  const operationsTime = performance.now() - operationsStart;
  console.log(`10 operations time: ${operationsTime.toFixed(2)}ms`);
}

// Run load test
loadTest().catch(console.error);
```

## Support and Community

### Getting Help

1. **Check the Wiki**: Visit the [complete wiki](https://github.com/pitzzahh/signaldb-adapter-tauri/wiki) for detailed guides
2. **Search Issues**: Look for similar issues in the GitHub repository
3. **Create an Issue**: If you can't find a solution, create a detailed issue report

### Issue Report Template

```markdown
## Issue Description
Brief description of the problem

## Steps to Reproduce
1. Step 1
2. Step 2
3. Step 3

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Environment
- OS: [e.g., Windows 10, macOS 12, Ubuntu 22.04]
- Tauri version: [e.g., 2.0.0]
- SignalDB version: [e.g., 1.0.0]
- Adapter version: [e.g., 1.0.0]
- Node.js version: [e.g., 18.0.0]

## Additional Context
Any additional information, logs, or screenshots
```

This comprehensive troubleshooting guide should help you resolve most issues you might encounter with the SignalDB Tauri adapter.
