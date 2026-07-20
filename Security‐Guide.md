# Security Guide

This guide covers security best practices and encryption for the SignalDB Tauri adapter.

## Security Overview

The adapter provides multiple layers of security:

1. **Filename Validation** — Prevents path traversal attacks (rejects `..`, `/`, `\`, null bytes, and overly long names)
2. **Built-in AES-256-GCM Encryption** — Authenticated encryption via the Web Crypto API (available in all Tauri v2 webviews)
3. **Security Options** — Configurable policies: enforce encryption, disable plaintext fallback, custom data validators
4. **Atomic Writes** — Temp-file + rename pattern prevents data corruption on crash
5. **Backup Management** — Optional automatic backups with configurable retention

---

## Built-in Encryption (Recommended)

The adapter ships with a production-ready encryption utility using AES-256-GCM with PBKDF2 key derivation. This is the simplest and safest option.

### Simple Usage

```typescript
import { createTauriFileSystemAdapter, createEncryption } from '@pitzzahh/signaldb-adapter-tauri';

const { encrypt, decrypt } = createEncryption('your-strong-passphrase');

const adapter = createTauriFileSystemAdapter('secure-data.json', {
  encrypt,
  decrypt,
  security: {
    enforceEncryption: true,
    allowPlaintextFallback: false, // Never fall back to plaintext
  },
});
```

### Key Rotation

When you need to change passphrases, keep the old one around to read existing data:

```typescript
const { encrypt, decrypt } = createEncryption(
  {
    1: 'old-passphrase', // Kept for reading legacy data
    2: 'new-passphrase', // Used for all new writes
  },
  { version: 2 },
);

const adapter = createTauriFileSystemAdapter('secure-data.json', {
  encrypt,
  decrypt,
  security: { enforceEncryption: true, allowPlaintextFallback: false },
});
```

### Algorithm Details

| Detail | Value |
|---|---|
| Encryption | AES-256-GCM (authenticated — detects tampering) |
| Key derivation | PBKDF2 with SHA-256, 100,000 iterations (OWASP 2025) |
| Salt | 16 random bytes per encryption session |
| IV/Nonce | 12 random bytes per encryption operation |
| On-disk format | `v{version}:{base64(salt ‖ iv ‖ ciphertext+authTag)}` |

### Passphrase Guidance

- **Use high entropy.** A short dictionary word is the weakest link. Prefer 32+ random characters or a long passphrase.
- **Store the passphrase securely.** Environment variables, OS keychain, or a Tauri secure store plugin — never hardcode in source.
- **Key rotation.** Change passphrases periodically using the versioned passphrase map.

---

## Bring Your Own Encryption

If you need a different algorithm or have specific compliance requirements, supply your own `encrypt`/`decrypt` functions. They must match these signatures:

```typescript
type EncryptFunction<T> = (data: T[]) => Promise<string>;
type DecryptFunction<T> = (encrypted: string) => Promise<T[]>;
```

### Example: Web Crypto API (AES-256-GCM)

A minimal custom implementation using the Web Crypto API directly:

```typescript
async function createGcmEncryption(keyBytes: Uint8Array) {
  const key = await crypto.subtle.importKey(
    'raw',
    keyBytes,
    { name: 'AES-GCM' },
    false,
    ['encrypt', 'decrypt'],
  );

  return {
    encrypt: async <T>(data: T[]): Promise<string> => {
      const iv = crypto.getRandomValues(new Uint8Array(12));
      const plaintext = new TextEncoder().encode(JSON.stringify(data));
      const encrypted = await crypto.subtle.encrypt(
        { name: 'AES-GCM', iv },
        key,
        plaintext,
      );
      // Prepend IV to ciphertext, return as base64
      const combined = new Uint8Array(iv.byteLength + encrypted.byteLength);
      combined.set(iv);
      combined.set(new Uint8Array(encrypted), iv.byteLength);

      let binary = '';
      for (let i = 0; i < combined.byteLength; i++) {
        binary += String.fromCharCode(combined[i]);
      }
      return btoa(binary);
    },

    decrypt: async <T>(encrypted: string): Promise<T[]> => {
      const binary = atob(encrypted);
      const combined = new Uint8Array(binary.length);
      for (let i = 0; i < binary.length; i++) {
        combined[i] = binary.charCodeAt(i);
      }
      const iv = combined.slice(0, 12);
      const ciphertext = combined.slice(12);
      const decrypted = await crypto.subtle.decrypt(
        { name: 'AES-GCM', iv },
        key,
        ciphertext,
      );
      return JSON.parse(new TextDecoder().decode(decrypted));
    },
  };
}

// Usage
const keyBytes = crypto.getRandomValues(new Uint8Array(32)); // 256-bit key
const { encrypt, decrypt } = await createGcmEncryption(keyBytes);
```

### What NOT to do

```typescript
// ❌ Base64 is NOT encryption — data is fully readable
encrypt: async (data) => btoa(JSON.stringify(data)),
decrypt: async (encoded) => JSON.parse(atob(encoded))

// ❌ HMAC is signing, not encryption — data is still readable
encrypt: async (data) => {
  const json = JSON.stringify(data);
  const signature = new Bun.CryptoHasher('sha256', key).update(json).digest('hex');
  return JSON.stringify({ data: btoa(json), signature });
}
```

Base64 and HMAC provide **no confidentiality**. Anyone who reads the file can see the data. Use authenticated encryption (like AES-256-GCM) for data-at-rest protection.

---

## Security Options Reference

```typescript
interface SecurityOptions {
  /** Throw if encrypt/decrypt not provided (default: false) */
  enforceEncryption: boolean;

  /** Fall back to plaintext JSON if decryption fails (default: false).
   *  ⚠️ Enabling this weakens security — only use for migration periods. */
  allowPlaintextFallback: boolean;

  /** Validate decrypted data structure (default: true) */
  validateDecryptedData: boolean;

  /** Whether callback errors propagate to the caller (default: false) */
  propagateCallbackErrors: boolean;

  /** Custom type guard for decrypted data validation */
  dataValidator: <T>(data: unknown) => data is T[];

  /** Create backup files before each save (default: false) */
  createBackups: boolean;

  /** Max backup files to retain (default: 5) */
  maxBackups: number;
}
```

### Enforcing Encryption

For production apps handling sensitive data:

```typescript
const adapter = createTauriFileSystemAdapter('data.json', {
  encrypt,
  decrypt,
  security: {
    enforceEncryption: true,        // Require encryption
    allowPlaintextFallback: false,  // Never fall back
    validateDecryptedData: true,    // Always validate
  },
});
```

### Custom Data Validation

Add a type guard to catch corrupted or tampered data early:

```typescript
interface UserData {
  id: string;
  email: string;
  role: 'admin' | 'user';
}

function isUserDataArray(data: unknown): data is UserData[] {
  return Array.isArray(data) && data.every(item =>
    typeof item === 'object' &&
    item !== null &&
    typeof (item as any).id === 'string' &&
    typeof (item as any).email === 'string' &&
    ((item as any).role === 'admin' || (item as any).role === 'user')
  );
}

const adapter = createTauriFileSystemAdapter<UserData>('users.json', {
  encrypt,
  decrypt,
  security: {
    validateDecryptedData: true,
    dataValidator: isUserDataArray,
  },
});
```

---

## Filename Security

All filenames are validated to prevent path traversal:

```typescript
// ✅ Safe
createTauriFileSystemAdapter('users.json');
createTauriFileSystemAdapter('app-data.json');

// ❌ Rejected — throws Error
createTauriFileSystemAdapter('../../../etc/passwd');
createTauriFileSystemAdapter('data\\..\\config.json');
createTauriFileSystemAdapter('file\0hidden.txt');
```

**Rules:**
- Rejects `..`, `/`, `\`, null bytes (`\0`), newlines (`\n`, `\r`)
- Maximum filename length: 255 characters
- Must be a non-empty string

---

## Backup Strategy

Backups are **disabled by default** (designed for sync scenarios where the source of truth is external). Enable them for local-first apps:

```typescript
const adapter = createTauriFileSystemAdapter('data.json', {
  security: {
    createBackups: true,
    maxBackups: 10, // Keep last 10 backups
  },
});
```

Backups are created atomically before each save and stored alongside the data file with the pattern `{filename}.backup.{timestamp}.{uuid}`. Old backups are cleaned up automatically.

---

## Threat Model

| Threat | Protection |
|---|---|
| Path traversal | Filename validation rejects `..`, `/`, `\` |
| Data tampering | AES-256-GCM auth tag detection |
| Data corruption | Atomic writes, optional backups |
| Unauthorized read (at rest) | AES-256-GCM encryption |
| Race conditions | TOCTOU-safe reads, temp-file + rename pattern |
| Plaintext leakage | `enforceEncryption` option, `allowPlaintextFallback: false` |
| Replay attacks | Not applicable (local filesystem adapter) |
| Side-channel attacks | Not in scope (Web Crypto API, Tauri sandbox) |

---

## Reporting Vulnerabilities

Found a security issue? Please do **not** open a public GitHub issue. Email: [araopeterj@gmail.com](mailto:araopeterj@gmail.com) with subject line `[SECURITY] SignalDB Adapter Vulnerability Report`.

See the full [Security Policy](https://github.com/pitzzahh/signaldb-adapter-tauri/blob/main/SECURITY.md) for response timelines and severity classifications.
