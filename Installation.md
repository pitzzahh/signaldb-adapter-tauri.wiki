# Installation Guide

This guide will walk you through installing and setting up the SignalDB Tauri Adapter in your project.

## 📋 Prerequisites

Before installing the adapter, ensure your project meets these requirements:

### Required Dependencies
- **Tauri v2.x** - The adapter is built for Tauri v2
- **SignalDB Core v1.x** - For reactive data collections
- **Node.js 16+** or **Bun** - JavaScript runtime

### Tauri Plugins
The adapter requires the following Tauri plugins:
- `@tauri-apps/plugin-fs` - For filesystem operations
- `@tauri-apps/api` - For Tauri API access

## 🚀 Quick Installation

### Step 1: Install the Adapter

Choose your preferred package manager:

```bash
# Using npm
npm install @pitzzahh/signaldb-adapter-tauri

# Using yarn
yarn add @pitzzahh/signaldb-adapter-tauri

# Using pnpm
pnpm add @pitzzahh/signaldb-adapter-tauri

# Using bun
bun add @pitzzahh/signaldb-adapter-tauri
```

### Step 2: Install Peer Dependencies

If you haven't already installed the required peer dependencies:

```bash
# Core SignalDB
npm install @signaldb/core

# Tauri dependencies
npm install @tauri-apps/api @tauri-apps/plugin-fs
```

### Step 3: Configure Tauri

Add the filesystem plugin to your Tauri configuration in `src-tauri/tauri.conf.json`:

```json
{
  "plugins": {
    "fs": {
      "all": true,
      "scope": ["$APPLOCALDATA/*"]
    }
  }
}
```

Or in your `src-tauri/Cargo.toml`:

```toml
[dependencies]
tauri-plugin-fs = "2.0"
```

And in your `src-tauri/src/main.rs`:

```rust
fn main() {
    tauri::Builder::default()
        .plugin(tauri_plugin_fs::init())
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

## 🔧 Detailed Setup

### For New Projects

If you're starting a new Tauri project:

```bash
# Create new Tauri project
npm create tauri-app@latest my-app
cd my-app

# Install SignalDB and the adapter
npm install @signaldb/core @pitzzahh/signaldb-adapter-tauri

# Install Tauri dependencies
npm install @tauri-apps/api @tauri-apps/plugin-fs
```

### For Existing Projects

If you're adding the adapter to an existing Tauri project:

1. **Install the adapter and dependencies**:
   ```bash
   npm install @pitzzahh/signaldb-adapter-tauri @signaldb/core
   ```

2. **Update your Tauri configuration** to include the filesystem plugin (see Step 3 above)

3. **Import and use** in your frontend code:
   ```typescript
   import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';
   ```

## 📦 Package.json Configuration

Here's an example `package.json` with all required dependencies:

```json
{
  "name": "my-tauri-app",
  "private": true,
  "version": "0.0.0",
  "dependencies": {
    "@signaldb/core": "^1.0.0",
    "@pitzzahh/signaldb-adapter-tauri": "^2.1.0",
    "@tauri-apps/api": "^2.0.0",
    "@tauri-apps/plugin-fs": "^2.4.0"
  },
  "devDependencies": {
    "@tauri-apps/cli": "^2.0.0"
  }
}
```

## 🛠️ Development Environment

### TypeScript Configuration

Ensure your `tsconfig.json` includes proper module resolution:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "allowSyntheticDefaultImports": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "strict": true
  }
}
```

### Vite Configuration

If using Vite (common with Tauri), your `vite.config.ts` should include:

```typescript
import { defineConfig } from 'vite';

export default defineConfig({
  clearScreen: false,
  server: {
    port: 1420,
    strictPort: true,
    watch: {
      ignored: ["**/src-tauri/**"]
    }
  },
  envPrefix: ['VITE_', 'TAURI_'],
  build: {
    target: 'esnext',
    minify: !process.env.TAURI_DEBUG ? 'esbuild' : false,
    sourcemap: !!process.env.TAURI_DEBUG
  }
});
```

## ✅ Verification

After installation, verify everything is working with a simple test:

```typescript
import { Collection } from '@signaldb/core';
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

// Test the installation
const adapter = createTauriFileSystemAdapter('test.json');
const collection = new Collection({ persistence: adapter });

console.log('✅ SignalDB Tauri Adapter installed successfully!');
```

## 🚨 Common Issues

### Module Not Found Errors

If you encounter module resolution errors:

1. **Clear your node_modules**:
   ```bash
   rm -rf node_modules package-lock.json
   npm install
   ```

2. **Check TypeScript configuration** for proper module resolution

3. **Verify Tauri version compatibility** - ensure you're using Tauri v2.x

### Permission Errors

If you get filesystem permission errors:

1. **Check Tauri permissions** in `tauri.conf.json`
2. **Verify the filesystem plugin** is properly configured
3. **Ensure base directory** is accessible

### Peer Dependency Warnings

If you see peer dependency warnings:

```bash
# Install all peer dependencies explicitly
npm install @signaldb/core@^1.0.0 @tauri-apps/api@^2.0.0 @tauri-apps/plugin-fs@^2.4.0
```

## 🎉 Next Steps

Once installed successfully:

1. 📖 **Read the [Quick Start Guide](Quick-Start.md)** to create your first collection
2. 🔧 **Explore [Configuration Options](Configuration.md)** to customize behavior
3. 🔐 **Learn about [Security & Encryption](Security.md)** for sensitive data
4. 📚 **Check out [Examples](Examples.md)** for real-world usage patterns

## 🆘 Need Help?

If you encounter any issues during installation:

- 🐛 **Report bugs**: [GitHub Issues](https://github.com/pitzzahh/signaldb-adapter-tauri/issues)
- 💬 **Ask questions**: [GitHub Discussions](https://github.com/pitzzahh/signaldb-adapter-tauri/discussions)
- 📧 **Contact**: araopeterj@gmail.com

---

**Ready to start using the adapter?** Continue to the [Quick Start Guide](Quick-Start.md)!
