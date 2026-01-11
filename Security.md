# APM Security Model

The APM security architecture is built on the principle of "Reliable Inaccessibility." Your data is only accessible when you explicitly provide the Master Password.

## Key Principles
- **End-to-End Encryption**: Data is encrypted locally before being uploaded to any cloud service.
- **Double Authentication**: Uses Argon2id for key derivation and HMAC-SHA256 for integrity verification.
- **Secure Sessions**: Temporary sessions (via `pm mode unlock`) reside in volatile memory or restricted system storage.
- **Credential Portability**: Cloud tokens are tied to the vault encryption, not the host machine.

## Crytographic Primitives
- **KDF**: Argon2id (128MB, 3 iterations)
- **Symmetric**: AES-256-GCM
- **Mac**: HMAC-SHA256
- **Validation**: Hash-based constant-time comparison.

## Cloud Security
Public retrieval keys allow anyone with the key to download the vault blob. However, the blob remains perfectly secure behind your Master Password. This balance provides recovery flexibility without sacrificing privacy.