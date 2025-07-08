# Usage Examples

This guide provides real-world examples and patterns for using the SignalDB Tauri adapter effectively.

## Basic Usage

### Simple Data Storage

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

interface User {
  id: string;
  name: string;
  email: string;
}

// Create a collection with filesystem persistence
const users = new Collection<User>({
  name: 'users',
  persistence: createTauriFileSystemAdapter('users.json')
});

// Insert data - automatically persisted
await users.insert({ id: '1', name: 'John Doe', email: 'john@example.com' });

// Find data
const user = users.findOne({ id: '1' });
console.log(user); // { id: '1', name: 'John Doe', email: 'john@example.com' }
```

### With TypeScript Types

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

interface Task {
  id: string;
  title: string;
  completed: boolean;
  createdAt: Date;
  tags: string[];
}

const tasks = new Collection<Task>({
  name: 'tasks',
  persistence: createTauriFileSystemAdapter<Task>('tasks.json')
});

// Full type safety
await tasks.insert({
  id: 'task-1',
  title: 'Learn SignalDB',
  completed: false,
  createdAt: new Date(),
  tags: ['learning', 'database']
});
```

## Advanced Patterns

### Multiple Collections

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

interface User {
  id: string;
  name: string;
  email: string;
}

interface Post {
  id: string;
  userId: string;
  title: string;
  content: string;
  createdAt: Date;
}

// Store in different files with appropriate base directories
const users = new Collection<User>({
  name: 'users',
  persistence: createTauriFileSystemAdapter('users.json', {
    base_dir: BaseDirectory.AppLocalData // Persistent user data
  })
});

const posts = new Collection<Post>({
  name: 'posts',
  persistence: createTauriFileSystemAdapter('posts.json', {
    base_dir: BaseDirectory.AppLocalData // Persistent app data
  })
});

// Configuration data
const appSettings = new Collection({
  name: 'app-settings',
  persistence: createTauriFileSystemAdapter('settings.json', {
    base_dir: BaseDirectory.AppConfig // Configuration files
  })
});

// Cache data
const cache = new Collection({
  name: 'cache',
  persistence: createTauriFileSystemAdapter('cache.json', {
    base_dir: BaseDirectory.AppCache // Temporary/cache data
  })
});

// Use together
const user = await users.insert({
  id: 'user-1',
  name: 'Jane Doe',
  email: 'jane@example.com'
});

await posts.insert({
  id: 'post-1',
  userId: user.id,
  title: 'My First Post',
  content: 'Hello, world!',
  createdAt: new Date()
});
```

### Configuration-Based Setup

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

interface AppConfig {
  collections: {
    name: string;
    filename: string;
    baseDir?: BaseDirectory;
  }[];
}

const config: AppConfig = {
  collections: [
    { name: 'users', filename: 'users.json', baseDir: BaseDirectory.AppData },
    { name: 'settings', filename: 'settings.json', baseDir: BaseDirectory.AppConfig },
    { name: 'cache', filename: 'cache.json', baseDir: BaseDirectory.AppCache }
  ]
};

// Create collections dynamically
const collections = config.collections.reduce((acc, { name, filename, baseDir }) => {
  acc[name] = new Collection({
    name,
    persistence: createTauriFileSystemAdapter(filename, {
      base_dir: baseDir || BaseDirectory.AppLocalData
    })
  });
  return acc;
}, {} as Record<string, Collection>);

// Use collections
await collections.users.insert({ id: '1', name: 'John', email: 'john@example.com' });
```

## Real-World Examples

### Todo Application

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

interface Todo {
  id: string;
  text: string;
  completed: boolean;
  createdAt: Date;
  updatedAt: Date;
  category: string;
  priority: 'low' | 'medium' | 'high';
}

class TodoManager {
  private todos: Collection<Todo>;

  constructor() {
    this.todos = new Collection<Todo>({
      name: 'todos',
      persistence: createTauriFileSystemAdapter('todos.json')
    });
  }

  async addTodo(text: string, category: string = 'general', priority: Todo['priority'] = 'medium'): Promise<Todo> {
    const todo: Todo = {
      id: crypto.randomUUID(),
      text,
      completed: false,
      createdAt: new Date(),
      updatedAt: new Date(),
      category,
      priority
    };

    await this.todos.insert(todo);
    return todo;
  }

  async toggleTodo(id: string): Promise<void> {
    const todo = this.todos.findOne({ id });
    if (todo) {
      await this.todos.updateOne(
        { id },
        { 
          $set: { 
            completed: !todo.completed,
            updatedAt: new Date()
          }
        }
      );
    }
  }

  async deleteTodo(id: string): Promise<void> {
    await this.todos.removeOne({ id });
  }

  getTodos(): Todo[] {
    return this.todos.find({});
  }

  getTodosByCategory(category: string): Todo[] {
    return this.todos.find({ category });
  }

  getActiveTodos(): Todo[] {
    return this.todos.find({ completed: false });
  }

  getCompletedTodos(): Todo[] {
    return this.todos.find({ completed: true });
  }
}

// Usage
const todoManager = new TodoManager();

await todoManager.addTodo('Learn SignalDB', 'learning', 'high');
await todoManager.addTodo('Build todo app', 'projects', 'medium');

const activeTodos = todoManager.getActiveTodos();
console.log(`You have ${activeTodos.length} active todos`);
```

### User Settings Manager

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
import { BaseDirectory } from '@tauri-apps/plugin-fs';

interface Setting {
  id: string;
  key: string;
  value: any;
  type: 'string' | 'number' | 'boolean' | 'object';
  category: string;
  updatedAt: Date;
}

class SettingsManager {
  private settings: Collection<Setting>;

  constructor() {
    this.settings = new Collection<Setting>({
      name: 'settings',
      persistence: createTauriFileSystemAdapter('settings.json', {
        base_dir: BaseDirectory.AppConfig
      })
    });
  }

  async set<T>(key: string, value: T, category: string = 'general'): Promise<void> {
    const type = typeof value as Setting['type'];
    const setting: Setting = {
      id: key,
      key,
      value,
      type,
      category,
      updatedAt: new Date()
    };

    const existing = this.settings.findOne({ key });
    if (existing) {
      await this.settings.updateOne({ key }, { $set: setting });
    } else {
      await this.settings.insert(setting);
    }
  }

  get<T>(key: string, defaultValue?: T): T {
    const setting = this.settings.findOne({ key });
    return setting ? setting.value : defaultValue;
  }

  getByCategory(category: string): Setting[] {
    return this.settings.find({ category });
  }

  async remove(key: string): Promise<void> {
    await this.settings.removeOne({ key });
  }

  async reset(): Promise<void> {
    await this.settings.removeMany({});
  }

  getAllSettings(): Setting[] {
    return this.settings.find({});
  }
}

// Usage
const settingsManager = new SettingsManager();

await settingsManager.set('theme', 'dark', 'appearance');
await settingsManager.set('autoSave', true, 'editor');
await settingsManager.set('maxRetries', 3, 'network');

const theme = settingsManager.get('theme', 'light');
const autoSave = settingsManager.get('autoSave', false);

console.log(`Current theme: ${theme}`);
console.log(`Auto-save enabled: ${autoSave}`);
```

### Data Migration Example

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

interface UserV1 {
  id: string;
  name: string;
  email: string;
}

interface UserV2 {
  id: string;
  firstName: string;
  lastName: string;
  email: string;
  createdAt: Date;
}

class UserMigration {
  private oldUsers: Collection<UserV1>;
  private newUsers: Collection<UserV2>;

  constructor() {
    this.oldUsers = new Collection<UserV1>({
      name: 'users_v1',
      persistence: createTauriFileSystemAdapter('users_v1.json')
    });

    this.newUsers = new Collection<UserV2>({
      name: 'users_v2',
      persistence: createTauriFileSystemAdapter('users_v2.json')
    });
  }

  async migrateUsers(): Promise<void> {
    const oldUsersData = this.oldUsers.find({});
    
    for (const oldUser of oldUsersData) {
      const [firstName, ...lastNameParts] = oldUser.name.split(' ');
      const lastName = lastNameParts.join(' ') || '';

      const newUser: UserV2 = {
        id: oldUser.id,
        firstName,
        lastName,
        email: oldUser.email,
        createdAt: new Date()
      };

      await this.newUsers.insert(newUser);
    }

    console.log(`Migrated ${oldUsersData.length} users`);
  }
}

// Usage
const migration = new UserMigration();
await migration.migrateUsers();
```

## Best Practices

### 1. Use Proper TypeScript Types

Always define interfaces for your data structures to get full type safety:

```typescript
interface User {
  id: string;
  name: string;
  email: string;
  createdAt: Date;
}

const users = new Collection<User>({
  name: 'users',
  persistence: createTauriFileSystemAdapter<User>('users.json')
});
```

### 2. Handle Errors Gracefully

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

const users = new Collection({
  name: 'users',
  persistence: createTauriFileSystemAdapter('users.json')
});

try {
  await users.insert({ id: '1', name: 'John', email: 'john@example.com' });
} catch (error) {
  console.error('Failed to insert user:', error);
  // Handle error appropriately
}
```

### 3. Use Appropriate Base Directories

Choose the right base directory for your use case:

```typescript
// For user data
const userData = createTauriFileSystemAdapter('userdata.json', {
  base_dir: BaseDirectory.AppLocalData
});

// For configuration
const config = createTauriFileSystemAdapter('config.json', {
  base_dir: BaseDirectory.AppConfig
});

// For cache
const cache = createTauriFileSystemAdapter('cache.json', {
  base_dir: BaseDirectory.AppCache
});
```

### 4. Optimize for Performance

For frequently updated collections, consider disabling backups:

```typescript
const highFrequencyCollection = new Collection({
  name: 'realtime_data',
  persistence: createTauriFileSystemAdapter('realtime.json', {
    security: {
      createBackups: false // Disable backups for better performance
    }
  })
});
```

## Common Patterns

### Reactive Data Updates

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

const users = new Collection({
  name: 'users',
  persistence: createTauriFileSystemAdapter('users.json')
});

// Listen to changes
users.on('added', (user) => {
  console.log('New user added:', user);
});

users.on('changed', (user) => {
  console.log('User updated:', user);
});

users.on('removed', (user) => {
  console.log('User removed:', user);
});
```

### Batch Operations

```typescript
const users = new Collection({
  name: 'users',
  persistence: createTauriFileSystemAdapter('users.json')
});

// Batch insert
const newUsers = [
  { id: '1', name: 'John', email: 'john@example.com' },
  { id: '2', name: 'Jane', email: 'jane@example.com' },
  { id: '3', name: 'Bob', email: 'bob@example.com' }
];

await users.insertMany(newUsers);
```

### Query Optimization

```typescript
const users = new Collection({
  name: 'users',
  persistence: createTauriFileSystemAdapter('users.json')
});

// Use indexes for better performance
users.createIndex('email');
users.createIndex('name');

// Optimized queries
const userByEmail = users.findOne({ email: 'john@example.com' });
const usersByName = users.find({ name: /^J/ });
```

## Troubleshooting

### Common Issues

1. **File Not Found**: Ensure the base directory exists and is writable
2. **Permission Errors**: Check Tauri permissions in your `tauri.conf.json`
3. **Data Corruption**: Use the security options to validate data integrity
4. **Performance Issues**: Disable backups for high-frequency updates

### Debug Mode

Enable debug logging for troubleshooting:

```typescript
const adapter = createTauriFileSystemAdapter('debug.json', {
  security: {
    propagateCallbackErrors: true // Enable error propagation for debugging
  }
});
```

This comprehensive guide should help you implement various patterns and use cases with the SignalDB Tauri adapter effectively.
