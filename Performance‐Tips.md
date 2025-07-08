# Performance Tips

This guide covers optimization strategies and best practices for maximizing performance when using the SignalDB Tauri adapter.

## Performance Overview

The SignalDB Tauri adapter's performance depends on several factors:

1. **File I/O Operations** - Reading/writing to disk
2. **Data Serialization** - JSON stringify/parse operations
3. **Encryption/Decryption** - Cryptographic operations
4. **Memory Usage** - Data structures and caching
5. **Collection Size** - Number of documents and data size

## File I/O Optimization

### 1. Disable Backups for High-Frequency Operations

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

// ✅ Good: Disable backups for frequently updated data
const highFrequencyAdapter = createTauriFileSystemAdapter('realtime-data.json', {
  security: {
    createBackups: false // Better performance for sync scenarios
  }
});

// ❌ Bad: Enabled backups for real-time data
const slowAdapter = createTauriFileSystemAdapter('realtime-data.json', {
  security: {
    createBackups: true, // Creates backup on every write
    maxBackups: 10 // Even more overhead
  }
});
```

### 2. Choose Optimal Storage Location

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

// ✅ Good: Use AppCache for temporary/frequently accessed data
const cacheAdapter = createTauriFileSystemAdapter('cache.json', {
  base_dir: BaseDirectory.AppCache // Usually fastest access
});

// ✅ Good: Use AppLocalData for persistent data
const persistentAdapter = createTauriFileSystemAdapter('data.json', {
  base_dir: BaseDirectory.AppLocalData // Good balance of speed and persistence
});

// ❌ Avoid: Network drives or slow storage
const slowAdapter = createTauriFileSystemAdapter('data.json', {
  base_dir: BaseDirectory.Document // Might be on slow storage
});
```

### 3. Batch Operations

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

const collection = new Collection({
  name: 'items',
  persistence: createTauriFileSystemAdapter('items.json')
});

// ✅ Good: Batch insert
const items = [
  { id: '1', name: 'Item 1' },
  { id: '2', name: 'Item 2' },
  { id: '3', name: 'Item 3' }
];
await collection.insertMany(items);

// ❌ Bad: Individual inserts
for (const item of items) {
  await collection.insert(item); // Multiple file writes
}
```

## Memory Optimization

### 1. Lazy Loading Collections

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

class LazyCollectionManager {
  private collections = new Map<string, Collection>();
  
  getCollection(name: string): Collection {
    if (!this.collections.has(name)) {
      this.collections.set(name, new Collection({
        name,
        persistence: createTauriFileSystemAdapter(`${name}.json`)
      }));
    }
    return this.collections.get(name)!;
  }
  
  // Unload unused collections
  unloadCollection(name: string): void {
    this.collections.delete(name);
  }
}

// Usage
const manager = new LazyCollectionManager();
const users = manager.getCollection('users'); // Loaded on first access
```

### 2. Data Pagination

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

class PaginatedCollection<T> {
  private collection: Collection<T>;
  private pageSize: number;
  
  constructor(name: string, pageSize: number = 100) {
    this.collection = new Collection<T>({
      name,
      persistence: createTauriFileSystemAdapter(`${name}.json`)
    });
    this.pageSize = pageSize;
  }
  
  getPage(page: number): T[] {
    const skip = page * this.pageSize;
    return this.collection.find({}, { 
      skip, 
      limit: this.pageSize 
    });
  }
  
  getTotalPages(): number {
    const total = this.collection.count();
    return Math.ceil(total / this.pageSize);
  }
}

// Usage
const users = new PaginatedCollection('users', 50);
const firstPage = users.getPage(0); // Load only 50 items
```

### 3. Memory-Efficient Data Structures

```typescript
interface LightweightUser {
  id: string;
  name: string;
  // Avoid large objects, nested arrays, or binary data
}

interface HeavyUser {
  id: string;
  name: string;
  profilePicture: ArrayBuffer; // ❌ Bad: Large binary data
  history: Array<{
    timestamp: Date;
    action: string;
    metadata: Record<string, any>;
  }>; // ❌ Bad: Large nested arrays
}

// ✅ Good: Separate heavy data into different collections
const users = new Collection<LightweightUser>({
  name: 'users',
  persistence: createTauriFileSystemAdapter('users.json')
});

const userMedia = new Collection<{ userId: string; data: ArrayBuffer }>({
  name: 'user-media',
  persistence: createTauriFileSystemAdapter('user-media.json')
});
```

## Encryption Performance

### 1. Optimize Encryption Operations

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

// ✅ Good: Use fast hash algorithms for non-sensitive data
const fastAdapter = createTauriFileSystemAdapter('cache.json', {
  encrypt: async (data) => {
    // Use fast hash for checksums
    const hash = Bun.hash(JSON.stringify(data));
    return hash.toString();
  },
  decrypt: async (encrypted) => {
    // Simple validation (not real encryption)
    return JSON.parse(encrypted);
  }
});

// ✅ Good: Use appropriate algorithms for sensitive data
const secureAdapter = createTauriFileSystemAdapter('sensitive.json', {
  encrypt: async (data) => {
    const jsonData = JSON.stringify(data);
    const hasher = new Bun.CryptoHasher('sha256', 'secret-key');
    hasher.update(jsonData);
    return hasher.digest('hex');
  },
  decrypt: async (encrypted) => {
    // Verify and decrypt
    return JSON.parse(encrypted);
  }
});
```

### 2. Conditional Encryption

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

interface User {
  id: string;
  name: string;
  email: string;
  sensitive?: boolean;
}

const conditionalAdapter = createTauriFileSystemAdapter('users.json', {
  encrypt: async (data: User[]) => {
    // Only encrypt if sensitive data is present
    const hasSensitiveData = data.some(user => user.sensitive);
    
    if (hasSensitiveData) {
      const hasher = new Bun.CryptoHasher('sha256', 'secret-key');
      hasher.update(JSON.stringify(data));
      return hasher.digest('hex');
    }
    
    // No encryption for non-sensitive data
    return JSON.stringify(data);
  },
  decrypt: async (encrypted: string) => {
    try {
      // Try parsing as JSON first (non-encrypted)
      return JSON.parse(encrypted);
    } catch {
      // Handle encrypted data
      return JSON.parse(encrypted);
    }
  }
});
```

## Query Performance

### 1. Use Indexes

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

const users = new Collection({
  name: 'users',
  persistence: createTauriFileSystemAdapter('users.json')
});

// ✅ Good: Create indexes for frequently queried fields
users.createIndex('email');
users.createIndex('name');
users.createIndex('department');

// Fast queries using indexes
const userByEmail = users.findOne({ email: 'john@example.com' });
const usersByDepartment = users.find({ department: 'engineering' });
```

### 2. Optimize Query Patterns

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

const collection = new Collection({
  name: 'items',
  persistence: createTauriFileSystemAdapter('items.json')
});

// ✅ Good: Specific queries
const activeUsers = collection.find({ status: 'active' });
const recentItems = collection.find({ 
  createdAt: { $gt: new Date('2023-01-01') } 
});

// ❌ Bad: Broad queries that return too much data
const allItems = collection.find({}); // Returns everything
const regexQuery = collection.find({ 
  name: { $regex: /.*/ } // Matches everything
});
```

### 3. Limit and Projection

```typescript
import { Collection } from '@signaldb/core';

const collection = new Collection({
  name: 'items',
  persistence: createTauriFileSystemAdapter('items.json')
});

// ✅ Good: Limit results
const topItems = collection.find({ status: 'active' }, { 
  limit: 10,
  sort: { createdAt: -1 }
});

// ✅ Good: Project only needed fields
const itemNames = collection.find({}, {
  fields: { name: 1, id: 1 } // Only return name and id
});
```

## Caching Strategies

### 1. In-Memory Caching

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

class CachedCollection<T> {
  private collection: Collection<T>;
  private cache = new Map<string, T>();
  private cacheExpiry = new Map<string, number>();
  private ttl: number;
  
  constructor(name: string, ttlMs: number = 5 * 60 * 1000) {
    this.collection = new Collection<T>({
      name,
      persistence: createTauriFileSystemAdapter(`${name}.json`)
    });
    this.ttl = ttlMs;
  }
  
  async findById(id: string): Promise<T | null> {
    // Check cache first
    const cached = this.cache.get(id);
    const expiry = this.cacheExpiry.get(id);
    
    if (cached && expiry && Date.now() < expiry) {
      return cached;
    }
    
    // Load from collection
    const item = this.collection.findOne({ id } as any);
    
    if (item) {
      this.cache.set(id, item);
      this.cacheExpiry.set(id, Date.now() + this.ttl);
    }
    
    return item;
  }
  
  clearCache(): void {
    this.cache.clear();
    this.cacheExpiry.clear();
  }
}
```

### 2. Query Result Caching

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

class QueryCacheManager<T> {
  private collection: Collection<T>;
  private queryCache = new Map<string, { data: T[]; timestamp: number }>();
  private cacheTtl = 5 * 60 * 1000; // 5 minutes
  
  constructor(name: string) {
    this.collection = new Collection<T>({
      name,
      persistence: createTauriFileSystemAdapter(`${name}.json`)
    });
  }
  
  find(query: any, options?: any): T[] {
    const cacheKey = JSON.stringify({ query, options });
    const cached = this.queryCache.get(cacheKey);
    
    if (cached && Date.now() - cached.timestamp < this.cacheTtl) {
      return cached.data;
    }
    
    const result = this.collection.find(query, options);
    this.queryCache.set(cacheKey, { data: result, timestamp: Date.now() });
    
    return result;
  }
  
  invalidateCache(): void {
    this.queryCache.clear();
  }
}
```

## Monitoring and Profiling

### 1. Performance Monitoring

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

class PerformanceMonitor {
  private metrics = new Map<string, { count: number; totalTime: number }>();
  
  private recordMetric(operation: string, time: number): void {
    const current = this.metrics.get(operation) || { count: 0, totalTime: 0 };
    this.metrics.set(operation, {
      count: current.count + 1,
      totalTime: current.totalTime + time
    });
  }
  
  createMonitoredAdapter(filename: string) {
    return createTauriFileSystemAdapter(filename, {
      encrypt: async (data) => {
        const start = performance.now();
        const result = JSON.stringify(data);
        this.recordMetric('encrypt', performance.now() - start);
        return result;
      },
      decrypt: async (encrypted) => {
        const start = performance.now();
        const result = JSON.parse(encrypted);
        this.recordMetric('decrypt', performance.now() - start);
        return result;
      }
    });
  }
  
  getMetrics(): Record<string, { avgTime: number; count: number }> {
    const result: Record<string, { avgTime: number; count: number }> = {};
    
    for (const [operation, metrics] of this.metrics) {
      result[operation] = {
        avgTime: metrics.totalTime / metrics.count,
        count: metrics.count
      };
    }
    
    return result;
  }
}

// Usage
const monitor = new PerformanceMonitor();
const adapter = monitor.createMonitoredAdapter('data.json');

// Later...
console.log(monitor.getMetrics());
```

### 2. Memory Usage Tracking

```typescript
class MemoryTracker {
  private collections = new Map<string, Collection>();
  
  addCollection(name: string, collection: Collection): void {
    this.collections.set(name, collection);
  }
  
  getMemoryUsage(): Record<string, number> {
    const usage: Record<string, number> = {};
    
    for (const [name, collection] of this.collections) {
      const data = collection.find({});
      const serialized = JSON.stringify(data);
      usage[name] = serialized.length; // Approximate memory usage
    }
    
    return usage;
  }
  
  logMemoryUsage(): void {
    const usage = this.getMemoryUsage();
    console.log('Memory Usage:', usage);
    
    const total = Object.values(usage).reduce((sum, size) => sum + size, 0);
    console.log(`Total: ${(total / 1024 / 1024).toFixed(2)} MB`);
  }
}
```

## Performance Best Practices

### 1. Collection Design

```typescript
// ✅ Good: Separate frequently accessed data
const userProfiles = new Collection({
  name: 'user-profiles',
  persistence: createTauriFileSystemAdapter('profiles.json')
});

const userSettings = new Collection({
  name: 'user-settings',
  persistence: createTauriFileSystemAdapter('settings.json')
});

// ❌ Bad: Mixing different access patterns
const everything = new Collection({
  name: 'everything',
  persistence: createTauriFileSystemAdapter('everything.json')
});
```

### 2. Data Structure Optimization

```typescript
interface OptimizedUser {
  id: string;
  name: string;
  email: string;
  // Keep it simple and flat
}

interface UnoptimizedUser {
  id: string;
  profile: {
    personal: {
      name: string;
      age: number;
      address: {
        street: string;
        city: string;
        country: string;
      };
    };
    professional: {
      company: string;
      position: string;
      skills: string[];
    };
  };
  // ❌ Bad: Deep nesting affects performance
}
```

### 3. Batch Processing

```typescript
class BatchProcessor<T> {
  private collection: Collection<T>;
  private batchSize: number;
  private batch: T[] = [];
  
  constructor(collection: Collection<T>, batchSize: number = 100) {
    this.collection = collection;
    this.batchSize = batchSize;
  }
  
  async add(item: T): Promise<void> {
    this.batch.push(item);
    
    if (this.batch.length >= this.batchSize) {
      await this.flush();
    }
  }
  
  async flush(): Promise<void> {
    if (this.batch.length > 0) {
      await this.collection.insertMany(this.batch);
      this.batch = [];
    }
  }
}

// Usage
const processor = new BatchProcessor(collection, 50);

for (let i = 0; i < 1000; i++) {
  await processor.add({ id: `item-${i}`, name: `Item ${i}` });
}

await processor.flush(); // Process remaining items
```

## Platform-Specific Optimizations

### 1. Windows Optimizations

```typescript
// Windows: Use shorter paths for better performance
const windowsOptimized = createTauriFileSystemAdapter('data.json', {
  base_dir: BaseDirectory.AppLocalData, // Shorter path than AppData
  security: {
    createBackups: false // NTFS can be slow with many files
  }
});
```

### 2. macOS Optimizations

```typescript
// macOS: Consider sandbox implications
const macosOptimized = createTauriFileSystemAdapter('data.json', {
  base_dir: BaseDirectory.AppLocalData, // Sandbox-safe
  security: {
    createBackups: true, // APFS handles multiple files well
    maxBackups: 5
  }
});
```

### 3. Linux Optimizations

```typescript
// Linux: Use XDG compliant paths
const linuxOptimized = createTauriFileSystemAdapter('data.json', {
  base_dir: BaseDirectory.AppLocalData, // ~/.local/share/
  security: {
    createBackups: false // Most Linux filesystems are fast
  }
});
```

## Performance Testing

```typescript
import { expect, test } from 'bun:test';

test('performance test', async () => {
  const adapter = createTauriFileSystemAdapter('perf-test.json');
  const testData = Array.from({ length: 1000 }, (_, i) => ({
    id: `item-${i}`,
    name: `Item ${i}`,
    value: Math.random()
  }));
  
  const start = performance.now();
  await adapter.save(testData);
  const saveTime = performance.now() - start;
  
  const loadStart = performance.now();
  await adapter.load();
  const loadTime = performance.now() - loadStart;
  
  console.log(`Save: ${saveTime.toFixed(2)}ms`);
  console.log(`Load: ${loadTime.toFixed(2)}ms`);
  
  expect(saveTime).toBeLessThan(100); // Should save within 100ms
  expect(loadTime).toBeLessThan(50);  // Should load within 50ms
});
```

This comprehensive performance guide should help you optimize your SignalDB Tauri adapter usage for maximum efficiency across different scenarios and platforms.
