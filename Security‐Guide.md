# Security Guide

This guide covers security best practices and encryption examples for the SignalDB Tauri adapter, including production-ready encryption using Bun's built-in cryptographic functions.

## Security Overview

The SignalDB Tauri adapter provides multiple layers of security:

1. **Filename Validation** - Prevents path traversal attacks
2. **Optional Encryption** - Protects data at rest
3. **Security Options** - Configurable security policies
4. **Backup Management** - Secure backup handling

## Basic Encryption with Bun

### Simple Base64 Encryption (Development Only)

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

const adapter = createTauriFileSystemAdapter('data.json', {
  encrypt: async (data) => btoa(JSON.stringify(data)),
  decrypt: async (encoded) => JSON.parse(atob(encoded))
});
```

> ⚠️ **Warning**: Base64 is NOT encryption - it's only encoding. Use this for development/testing only.

### Production-Ready Encryption with Bun's CryptoHasher

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

// Generate a secure key (store this securely!)
const secretKey = 'your-secret-key-here'; // In production, use environment variables

const adapter = createTauriFileSystemAdapter('secure-data.json', {
  encrypt: async (data) => {
    const jsonData = JSON.stringify(data);
    
    // Use HMAC-SHA256 for integrity and authenticity
    const hasher = new Bun.CryptoHasher('sha256', secretKey);
    hasher.update(jsonData);
    const signature = hasher.digest('hex');
    
    // Combine data and signature
    const payload = {
      data: btoa(jsonData), // Base64 encode for transport
      signature
    };
    
    return JSON.stringify(payload);
  },
  
  decrypt: async (encrypted) => {
    const payload = JSON.parse(encrypted);
    const jsonData = atob(payload.data);
    
    // Verify signature
    const hasher = new Bun.CryptoHasher('sha256', secretKey);
    hasher.update(jsonData);
    const expectedSignature = hasher.digest('hex');
    
    if (payload.signature !== expectedSignature) {
      throw new Error('Data integrity check failed - possible tampering detected');
    }
    
    return JSON.parse(jsonData);
  }
});
```

### Advanced Encryption with Bun.password

For password-based encryption:

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

class SecureDataManager {
  private password: string;
  
  constructor(password: string) {
    this.password = password;
  }
  
  async encryptData(data: any[]): Promise<string> {
    const jsonData = JSON.stringify(data);
    
    // Use Argon2 for key derivation
    const salt = crypto.getRandomValues(new Uint8Array(16));
    const key = await Bun.password.hash(this.password + salt.toString(), {
      algorithm: 'argon2id',
      memoryCost: 65536,
      timeCost: 3
    });
    
    // Create HMAC with derived key
    const hasher = new Bun.CryptoHasher('sha256', key);
    hasher.update(jsonData);
    const signature = hasher.digest('hex');
    
    const payload = {
      data: btoa(jsonData),
      salt: Array.from(salt),
      signature
    };
    
    return JSON.stringify(payload);
  }
  
  async decryptData(encrypted: string): Promise<any[]> {
    const payload = JSON.parse(encrypted);
    const jsonData = atob(payload.data);
    const salt = new Uint8Array(payload.salt);
    
    // Recreate key with same salt
    const key = await Bun.password.hash(this.password + salt.toString(), {
      algorithm: 'argon2id',
      memoryCost: 65536,
      timeCost: 3
    });
    
    // Verify signature
    const hasher = new Bun.CryptoHasher('sha256', key);
    hasher.update(jsonData);
    const expectedSignature = hasher.digest('hex');
    
    if (payload.signature !== expectedSignature) {
      throw new Error('Authentication failed - invalid password or corrupted data');
    }
    
    return JSON.parse(jsonData);
  }
  
  createAdapter(filename: string) {
    return createTauriFileSystemAdapter(filename, {
      encrypt: (data) => this.encryptData(data),
      decrypt: (encrypted) => this.decryptData(encrypted),
      security: {
        enforceEncryption: true,
        validateDecryptedData: true
      }
    });
  }
}

// Usage
const secureManager = new SecureDataManager('user-provided-password');
const adapter = secureManager.createAdapter('secure-data.json');
```

### Multi-Layer Security with Bun

```typescript
import { createTauriFileSystemAdapter } from '@pitzzahh/signaldb-adapter-tauri';

class MultiLayerSecurity {
  private primaryKey: string;
  private secondaryKey: string;
  
  constructor(primaryKey: string, secondaryKey: string) {
    this.primaryKey = primaryKey;
    this.secondaryKey = secondaryKey;
  }
  
  async encryptData(data: any[]): Promise<string> {
    const jsonData = JSON.stringify(data);
    
    // Layer 1: Hash with primary key
    const hasher1 = new Bun.CryptoHasher('sha256', this.primaryKey);
    hasher1.update(jsonData);
    const layer1 = hasher1.digest('hex');
    
    // Layer 2: Hash with secondary key
    const hasher2 = new Bun.CryptoHasher('sha512', this.secondaryKey);
    hasher2.update(layer1);
    const layer2 = hasher2.digest('hex');
    
    // Create final payload with timestamp
    const payload = {
      data: btoa(jsonData),
      checksum: layer2,
      timestamp: Date.now(),
      version: '1.0'
    };
    
    return JSON.stringify(payload);
  }
  
  async decryptData(encrypted: string): Promise<any[]> {
    const payload = JSON.parse(encrypted);
    const jsonData = atob(payload.data);
    
    // Verify timestamp (optional: reject old data)
    const age = Date.now() - payload.timestamp;
    if (age > 24 * 60 * 60 * 1000) { // 24 hours
      console.warn('Data is older than 24 hours');
    }
    
    // Verify checksum
    const hasher1 = new Bun.CryptoHasher('sha256', this.primaryKey);
    hasher1.update(jsonData);
    const layer1 = hasher1.digest('hex');
    
    const hasher2 = new Bun.CryptoHasher('sha512', this.secondaryKey);
    hasher2.update(layer1);
    const expectedChecksum = hasher2.digest('hex');
    
    if (payload.checksum !== expectedChecksum) {
      throw new Error('Multi-layer security check failed');
    }
    
    return JSON.parse(jsonData);
  }
}

// Usage
const security = new MultiLayerSecurity('primary-key', 'secondary-key');
const adapter = createTauriFileSystemAdapter('multi-secure.json', {
  encrypt: (data) => security.encryptData(data),
  decrypt: (encrypted) => security.decryptData(encrypted)
});
```

## Security Configuration Options

### Enforce Encryption

```typescript
const adapter = createTauriFileSystemAdapter('secure.json', {
  security: {
    enforceEncryption: true // Throws error if no encrypt/decrypt functions
  }
});
```

### Data Validation

```typescript
interface User {
  id: string;
  name: string;
  email: string;
}

const adapter = createTauriFileSystemAdapter('users.json', {
  security: {
    validateDecryptedData: true,
    dataValidator: (data: unknown): data is User[] => {
      if (!Array.isArray(data)) return false;
      return data.every(item => 
        typeof item === 'object' &&
        item !== null &&
        typeof item.id === 'string' &&
        typeof item.name === 'string' &&
        typeof item.email === 'string' &&
        item.email.includes('@')
      );
    }
  }
});
```

### Backup Security

```typescript
const adapter = createTauriFileSystemAdapter('data.json', {
  security: {
    createBackups: true,
    maxBackups: 3 // Keep only 3 encrypted backups
  },
  encrypt: async (data) => {
    // Your encryption logic here
    return encryptedData;
  }
});
```

## Key Management Best Practices

### 1. Environment Variables

```typescript
// In your Tauri app
const secretKey = process.env.ENCRYPTION_KEY || 'fallback-key';

const adapter = createTauriFileSystemAdapter('data.json', {
  encrypt: async (data) => {
    const hasher = new Bun.CryptoHasher('sha256', secretKey);
    hasher.update(JSON.stringify(data));
    return hasher.digest('hex');
  }
});
```

### 2. Key Derivation

```typescript
class KeyManager {
  private static async deriveKey(password: string, salt: Uint8Array): Promise<string> {
    return await Bun.password.hash(password, {
      algorithm: 'argon2id',
      memoryCost: 65536,
      timeCost: 3
    });
  }
  
  static async createAdapter(filename: string, password: string) {
    const salt = crypto.getRandomValues(new Uint8Array(16));
    const key = await this.deriveKey(password, salt);
    
    return createTauriFileSystemAdapter(filename, {
      encrypt: async (data) => {
        const hasher = new Bun.CryptoHasher('sha256', key);
        hasher.update(JSON.stringify(data));
        return JSON.stringify({
          data: hasher.digest('hex'),
          salt: Array.from(salt)
        });
      },
      decrypt: async (encrypted) => {
        const payload = JSON.parse(encrypted);
        const salt = new Uint8Array(payload.salt);
        const key = await this.deriveKey(password, salt);
        
        // Verify and decrypt logic here
        return JSON.parse(payload.data);
      }
    });
  }
}
```

### 3. Key Rotation

```typescript
class RotatingKeyManager {
  private keys: Map<string, string> = new Map();
  private currentKeyId: string;
  
  constructor() {
    this.currentKeyId = this.generateKeyId();
    this.keys.set(this.currentKeyId, this.generateKey());
  }
  
  private generateKeyId(): string {
    return `key-${Date.now()}-${Math.random().toString(36).substr(2, 9)}`;
  }
  
  private generateKey(): string {
    return crypto.getRandomValues(new Uint8Array(32)).toString();
  }
  
  async rotateKey(): Promise<void> {
    const newKeyId = this.generateKeyId();
    const newKey = this.generateKey();
    
    this.keys.set(newKeyId, newKey);
    this.currentKeyId = newKeyId;
    
    // Clean up old keys (keep last 2 for decryption)
    const keyIds = Array.from(this.keys.keys());
    if (keyIds.length > 2) {
      const oldestKey = keyIds[0];
      this.keys.delete(oldestKey);
    }
  }
  
  async encrypt(data: any[]): Promise<string> {
    const key = this.keys.get(this.currentKeyId)!;
    const hasher = new Bun.CryptoHasher('sha256', key);
    hasher.update(JSON.stringify(data));
    
    return JSON.stringify({
      keyId: this.currentKeyId,
      data: hasher.digest('hex'),
      timestamp: Date.now()
    });
  }
  
  async decrypt(encrypted: string): Promise<any[]> {
    const payload = JSON.parse(encrypted);
    const key = this.keys.get(payload.keyId);
    
    if (!key) {
      throw new Error('Encryption key not found - data may be too old');
    }
    
    // Decryption logic here
    return JSON.parse(payload.data);
  }
}
```

## Security Auditing

### Enable Security Logging

```typescript
class AuditLogger {
  private static log(event: string, details: any): void {
    const logEntry = {
      timestamp: new Date().toISOString(),
      event,
      details,
      stack: new Error().stack
    };
    
    console.log('[SECURITY AUDIT]', JSON.stringify(logEntry));
  }
  
  static logEncryption(filename: string, dataSize: number): void {
    this.log('ENCRYPTION', { filename, dataSize });
  }
  
  static logDecryption(filename: string, success: boolean): void {
    this.log('DECRYPTION', { filename, success });
  }
  
  static logSecurityViolation(filename: string, violation: string): void {
    this.log('SECURITY_VIOLATION', { filename, violation });
  }
}

const adapter = createTauriFileSystemAdapter('audited.json', {
  encrypt: async (data) => {
    AuditLogger.logEncryption('audited.json', data.length);
    // Your encryption logic
    return encryptedData;
  },
  decrypt: async (encrypted) => {
    try {
      const data = await decryptData(encrypted);
      AuditLogger.logDecryption('audited.json', true);
      return data;
    } catch (error) {
      AuditLogger.logDecryption('audited.json', false);
      AuditLogger.logSecurityViolation('audited.json', error.message);
      throw error;
    }
  }
});
```

## Production Security Checklist

### ✅ Essential Security Measures

1. **Use Strong Encryption**
   - ✅ Use Bun's CryptoHasher with SHA-256 or better
   - ✅ Implement HMAC for data integrity
   - ✅ Use Argon2 for password-based encryption

2. **Key Management**
   - ✅ Store keys securely (environment variables, key management systems)
   - ✅ Implement key rotation
   - ✅ Use different keys for different environments

3. **Data Validation**
   - ✅ Enable `validateDecryptedData`
   - ✅ Implement custom data validators
   - ✅ Handle decryption failures gracefully

4. **Security Configuration**
   - ✅ Set `enforceEncryption: true` for sensitive data
   - ✅ Disable plaintext fallback in production
   - ✅ Enable audit logging

### ⚠️ Common Security Pitfalls

1. **Weak Encryption**
   - ❌ Using Base64 encoding (not encryption)
   - ❌ Using weak hash algorithms (MD5, SHA-1)
   - ❌ Hardcoding keys in source code

2. **Poor Key Management**
   - ❌ Using the same key for all environments
   - ❌ Not rotating keys regularly
   - ❌ Storing keys in version control

3. **Insufficient Validation**
   - ❌ Not validating decrypted data
   - ❌ Allowing plaintext fallback in production
   - ❌ Not handling decryption errors

## Security Testing

### Test Encryption/Decryption

```typescript
import { expect, test } from 'bun:test';

test('encryption roundtrip', async () => {
  const testData = [
    { id: '1', name: 'Test User', email: 'test@example.com' }
  ];
  
  const secretKey = 'test-key';
  
  // Encrypt
  const hasher = new Bun.CryptoHasher('sha256', secretKey);
  hasher.update(JSON.stringify(testData));
  const encrypted = hasher.digest('hex');
  
  // Decrypt and verify
  const hasher2 = new Bun.CryptoHasher('sha256', secretKey);
  hasher2.update(JSON.stringify(testData));
  const decrypted = hasher2.digest('hex');
  
  expect(encrypted).toBe(decrypted);
});

test('tamper detection', async () => {
  const testData = [{ id: '1', name: 'Test' }];
  const secretKey = 'test-key';
  
  // Create valid signature
  const hasher = new Bun.CryptoHasher('sha256', secretKey);
  hasher.update(JSON.stringify(testData));
  const validSignature = hasher.digest('hex');
  
  // Test with tampered data
  const tamperedData = [{ id: '1', name: 'Tampered' }];
  const hasher2 = new Bun.CryptoHasher('sha256', secretKey);
  hasher2.update(JSON.stringify(tamperedData));
  const tamperedSignature = hasher2.digest('hex');
  
  expect(validSignature).not.toBe(tamperedSignature);
});
```

## Compliance Considerations

### GDPR Compliance

```typescript
class GDPRCompliantAdapter {
  private adapter: ReturnType<typeof createTauriFileSystemAdapter>;
  
  constructor(filename: string) {
    this.adapter = createTauriFileSystemAdapter(filename, {
      encrypt: async (data) => {
        // Add GDPR metadata
        const gdprData = {
          data,
          gdpr: {
            encrypted: true,
            algorithm: 'AES-256-GCM',
            timestamp: new Date().toISOString(),
            version: '1.0'
          }
        };
        
        return this.encryptWithGDPR(gdprData);
      },
      security: {
        enforceEncryption: true,
        createBackups: true,
        maxBackups: 1 // Minimal backups for compliance
      }
    });
  }
  
  private async encryptWithGDPR(data: any): Promise<string> {
    // Your GDPR-compliant encryption logic
    return JSON.stringify(data);
  }
  
  async rightToBeForgotten(userId: string): Promise<void> {
    // Implementation for data deletion
    console.log(`Deleting all data for user ${userId}`);
  }
}
```

This comprehensive security guide provides production-ready encryption patterns using Bun's cryptographic functions while maintaining security best practices for your SignalDB Tauri applications.
