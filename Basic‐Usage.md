# Basic Usage

This guide shows you how to use the SignalDB Tauri Adapter in your application.

## Setting Up the Adapter

After installation, import and configure the adapter:

```javascript
import { Collection } from '@signaldb/core'
import { TauriAdapter } from '@pitzzahh/signaldb-adapter-tauri'

// Create the adapter
const adapter = new TauriAdapter({
  filename: 'my-data.json'  // File where data will be saved
})

// Create a collection with the adapter
const Posts = new Collection({
  persistence: adapter
})
```

## Basic Operations

### Adding Data
```javascript
// Insert a single item
Posts.insert({ title: 'My First Post', content: 'Hello world!' })

// Insert multiple items
Posts.insert([
  { title: 'Post 1', content: 'Content 1' },
  { title: 'Post 2', content: 'Content 2' }
])
```

### Reading Data
```javascript
// Find all items
const allPosts = Posts.find().fetch()

// Find specific items
const myPost = Posts.findOne({ title: 'My First Post' })

// Find with conditions
const recentPosts = Posts.find({ 
  createdAt: { $gt: new Date('2023-01-01') } 
}).fetch()
```

### Updating Data
```javascript
// Update one item
Posts.updateOne(
  { title: 'My First Post' },
  { $set: { content: 'Updated content!' } }
)

// Update multiple items
Posts.updateMany(
  { author: 'John' },
  { $set: { verified: true } }
)
```

### Deleting Data
```javascript
// Remove one item
Posts.removeOne({ title: 'My First Post' })

// Remove multiple items
Posts.removeMany({ published: false })
```

## File Storage

Your data is automatically saved to the file you specified (`my-data.json` in the example above). The file is created in your Tauri app's data directory.

## What's Next?

- Check the [Troubleshooting](Troubleshooting.md) guide if you run into issues
- See the [Quick Start](Quick-Start.md) for a complete example
- Review the [Installation](Installation.md) guide for setup details
