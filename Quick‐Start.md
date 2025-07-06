# Quick Start Guide

Get up and running with the SignalDB Tauri Adapter in just a few minutes! This guide will show you how to create your first persistent collection.

## 🚀 Your First Persistent Collection

### Step 1: Import the Adapter

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
```

### Step 2: Define Your Data Type

```typescript
interface Todo {
  id: string;
  title: string;
  completed: boolean;
  createdAt: Date;
}
```

### Step 3: Create the Adapter

```typescript
// Basic adapter - data stored in app's local data directory
const adapter = createTauriFileSystemAdapter<Todo>('todos.json');
```

### Step 4: Create a Collection

```typescript
const todos = new Collection<Todo>({
  persistence: adapter
});
```

### Step 5: Use Your Collection

```typescript
// Add a todo - automatically persisted to disk
const newTodo = todos.insert({
  id: crypto.randomUUID(),
  title: 'Learn SignalDB Tauri Adapter',
  completed: false,
  createdAt: new Date()
});

// Find todos - loads from disk if needed
const allTodos = todos.find({}).fetch();
console.log('All todos:', allTodos);

// Update a todo - changes persisted automatically
todos.updateOne(
  { id: newTodo.id },
  { $set: { completed: true } }
);

// Delete a todo - removal persisted automatically
todos.removeOne({ id: newTodo.id });
```

## 🎯 Complete Working Example

Here's a complete example you can copy and paste:

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

// Define your data structure
interface User {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'user';
  createdAt: Date;
}

// Create the persistence adapter
const userAdapter = createTauriFileSystemAdapter<User>('users.json');

// Create a reactive collection with persistence
const users = new Collection<User>({
  persistence: userAdapter
});

// Example usage
async function demonstrateUsage() {
  // Insert users
  const admin = users.insert({
    id: '1',
    name: 'John Doe',
    email: 'john@example.com',
    role: 'admin',
    createdAt: new Date()
  });

  const regularUser = users.insert({
    id: '2',
    name: 'Jane Smith',
    email: 'jane@example.com',
    role: 'user',
    createdAt: new Date()
  });

  // Query users
  const allUsers = users.find({}).fetch();
  console.log('All users:', allUsers);

  const admins = users.find({ role: 'admin' }).fetch();
  console.log('Admin users:', admins);

  // Update a user
  users.updateOne(
    { id: '2' },
    { $set: { role: 'admin' } }
  );

  // Remove a user
  users.removeOne({ id: '1' });

  console.log('Final user count:', users.find({}).count());
}

// Run the demo
demonstrateUsage().catch(console.error);
```

## 🔧 Adding Configuration

You can customize the adapter behavior with options:

```typescript
import { BaseDirectory } from '@tauri-apps/plugin-fs';

const adapter = createTauriFileSystemAdapter<Todo>('todos.json', {
  // Store in documents directory instead of app local data
  base_dir: BaseDirectory.Document,
  
  // Security options
  security: {
    validateDecryptedData: true,
    allowPlaintextFallback: false
  }
});
```

## 🔐 Adding Encryption

Protect sensitive data with custom encryption:

```typescript
// Simple encryption functions (use a proper library in production!)
const encrypt = async (data: any): Promise<string> => {
  const jsonString = JSON.stringify(data);
  // Use your preferred encryption library here
  return btoa(jsonString); // Base64 encoding (NOT secure!)
};

const decrypt = async <T>(encrypted: string): Promise<T> => {
  // Use your preferred decryption library here
  const jsonString = atob(encrypted); // Base64 decoding
  return JSON.parse(jsonString);
};

const secureAdapter = createTauriFileSystemAdapter<Todo>('secure-todos.json', {
  encrypt,
  decrypt,
  security: {
    enforceEncryption: true,
    validateDecryptedData: true
  }
});
```

## 🎮 Interactive Example

Here's a Vue.js component example:

```vue
<template>
  <div class="todo-app">
    <h1>Todo App with Persistence</h1>
    
    <form @submit.prevent="addTodo">
      <input 
        v-model="newTodoTitle" 
        placeholder="Enter a new todo"
        required
      />
      <button type="submit">Add Todo</button>
    </form>

    <ul>
      <li v-for="todo in todos" :key="todo.id">
        <input 
          type="checkbox" 
          :checked="todo.completed"
          @change="toggleTodo(todo.id)"
        />
        <span :class="{ completed: todo.completed }">
          {{ todo.title }}
        </span>
        <button @click="removeTodo(todo.id)">Delete</button>
      </li>
    </ul>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive } from 'vue';
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

interface Todo {
  id: string;
  title: string;
  completed: boolean;
  createdAt: Date;
}

// Create persistent collection
const adapter = createTauriFileSystemAdapter<Todo>('todos.json');
const todoCollection = new Collection<Todo>({ persistence: adapter });

// Reactive state
const newTodoTitle = ref('');
const todos = reactive(todoCollection.find({}).fetch());

// Watch for changes and update reactive state
todoCollection.find({}).observe((newTodos) => {
  todos.splice(0, todos.length, ...newTodos);
});

// Methods
function addTodo() {
  if (newTodoTitle.value.trim()) {
    todoCollection.insert({
      id: crypto.randomUUID(),
      title: newTodoTitle.value.trim(),
      completed: false,
      createdAt: new Date()
    });
    newTodoTitle.value = '';
  }
}

function toggleTodo(id: string) {
  const todo = todoCollection.findOne({ id });
  if (todo) {
    todoCollection.updateOne(
      { id },
      { $set: { completed: !todo.completed } }
    );
  }
}

function removeTodo(id: string) {
  todoCollection.removeOne({ id });
}
</script>

<style scoped>
.completed {
  text-decoration: line-through;
  opacity: 0.6;
}
</style>
```

## 📱 React Example

And here's the same example in React:

```tsx
import React, { useState, useEffect } from 'react';
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

interface Todo {
  id: string;
  title: string;
  completed: boolean;
  createdAt: Date;
}

// Create persistent collection
const adapter = createTauriFileSystemAdapter<Todo>('todos.json');
const todoCollection = new Collection<Todo>({ persistence: adapter });

export default function TodoApp() {
  const [todos, setTodos] = useState<Todo[]>([]);
  const [newTodoTitle, setNewTodoTitle] = useState('');

  useEffect(() => {
    // Initial load
    setTodos(todoCollection.find({}).fetch());

    // Watch for changes
    const observer = todoCollection.find({}).observe((newTodos) => {
      setTodos([...newTodos]);
    });

    return () => observer.stop();
  }, []);

  const addTodo = (e: React.FormEvent) => {
    e.preventDefault();
    if (newTodoTitle.trim()) {
      todoCollection.insert({
        id: crypto.randomUUID(),
        title: newTodoTitle.trim(),
        completed: false,
        createdAt: new Date()
      });
      setNewTodoTitle('');
    }
  };

  const toggleTodo = (id: string) => {
    const todo = todoCollection.findOne({ id });
    if (todo) {
      todoCollection.updateOne(
        { id },
        { $set: { completed: !todo.completed } }
      );
    }
  };

  const removeTodo = (id: string) => {
    todoCollection.removeOne({ id });
  };

  return (
    <div className="todo-app">
      <h1>Todo App with Persistence</h1>
      
      <form onSubmit={addTodo}>
        <input 
          value={newTodoTitle}
          onChange={(e) => setNewTodoTitle(e.target.value)}
          placeholder="Enter a new todo"
          required
        />
        <button type="submit">Add Todo</button>
      </form>

      <ul>
        {todos.map(todo => (
          <li key={todo.id}>
            <input 
              type="checkbox" 
              checked={todo.completed}
              onChange={() => toggleTodo(todo.id)}
            />
            <span className={todo.completed ? 'completed' : ''}>
              {todo.title}
            </span>
            <button onClick={() => removeTodo(todo.id)}>Delete</button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

## 🎯 Key Concepts

### Automatic Persistence
- **No manual save required** - all changes are automatically persisted
- **Atomic operations** - data integrity is guaranteed
- **Instant availability** - data is immediately available after restart

### Reactive Updates
- **Real-time synchronization** - UI updates automatically when data changes
- **Observer pattern** - watch for specific queries or all changes
- **Cross-component sync** - multiple components stay in sync automatically

### File Storage
- **Local filesystem** - data stored in app's secure directory
- **Human-readable format** - JSON files for easy debugging
- **Cross-platform** - works on Windows, macOS, and Linux

## ⚡ Performance Tips

1. **Use specific queries** instead of loading all data
2. **Implement pagination** for large datasets
3. **Consider encryption overhead** for sensitive data
4. **Use indexes** for frequently queried fields

## 🚀 Next Steps

Now that you have a working example:

1. 📖 **Learn about [Configuration Options](Configuration.md)** to customize behavior
2. 🔐 **Explore [Security & Encryption](Security.md)** for sensitive data
3. 🎯 **Read [Best Practices](Best-Practices.md)** for production applications
4. 🔍 **Check [API Reference](API-Reference.md)** for advanced features

## 🆘 Troubleshooting

### Data Not Persisting?
- Check Tauri filesystem permissions
- Verify the adapter is properly configured
- Look for console errors

### Performance Issues?
- Consider using indexes for large datasets
- Implement pagination for big collections
- Check if encryption is causing overhead

### Type Errors?
- Ensure proper TypeScript configuration
- Check that data types match interface definitions
- Verify peer dependencies are installed

---

**Need more examples?** Check out the [Examples](Examples.md) page for real-world use cases!
