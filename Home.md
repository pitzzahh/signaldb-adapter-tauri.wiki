# SignalDB Tauri Adapter Wiki

Welcome to the documentation for `@pitzzahh/signaldb-adapter-tauri` - a persistence adapter for SignalDB in Tauri applications.

## Getting Started

New to the SignalDB Tauri Adapter? Start here:

1. [**Installation**](https://github.com/pitzzahh/signaldb-adapter-tauri/wiki/Installation) - Install the adapter in your project
2. [**Quick Start**](https://github.com/pitzzahh/signaldb-adapter-tauri/wiki/Quick-Start) - Get up and running quickly
3. [**Basic Usage**](https://github.com/pitzzahh/signaldb-adapter-tauri/wiki/Basic-Usage) - Learn how to use the adapter

## What is SignalDB Tauri Adapter?

The SignalDB Tauri Adapter lets your Tauri applications save SignalDB data to local files. It's simple to use and works on Windows, macOS, and Linux.

### Key Features
- Easy integration with SignalDB
- Cross-platform file storage
- Optional data encryption
- TypeScript support
- Data validation and integrity checks

### ⚡ Performance Optimized
- Incremental updates for large datasets
- Atomic write operations
- Backup and recovery mechanisms
- Minimal memory footprint

### 🛠️ Developer Friendly
- Zero configuration required
- Comprehensive TypeScript support
- Detailed error messages
- Extensive documentation and examples

## 🚀 Quick Example

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

// Define your data type
interface User {
  id: string;
  name: string;
  email: string;
}

// Create the adapter
const adapter = createTauriFileSystemAdapter<User>('users.json');

// Create a collection with persistence
const users = new Collection<User>({
  persistence: adapter
});

// Your data is now automatically persisted!
users.insert({ id: '1', name: 'John Doe', email: 'john@example.com' });
```

## 📋 Prerequisites

Before getting started, ensure you have:

- **Tauri v2.x** installed and configured
- **SignalDB Core v1.x** in your project
- **Node.js 16+** or **Bun** as your runtime
- Basic knowledge of TypeScript/JavaScript

## 🤝 Community & Support

- 🐛 **Issues**: [GitHub Issues](https://github.com/pitzzahh/signaldb-adapter-tauri/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/pitzzahh/signaldb-adapter-tauri/discussions)
- ⭐ **Star the repo** if this adapter helps your project!

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/pitzzahh/signaldb-adapter-tauri/blob/main/LICENSE) file for details.

---

**Ready to get started?** Head over to the [Installation Guide](https://github.com/pitzzahh/signaldb-adapter-tauri/wiki/Installation) to set up the adapter in your project!
