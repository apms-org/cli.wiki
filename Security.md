# APM Security Model

Security is the primary directive of APM. The tool follows a "Zero Trust" and "Zero Knowledge" architecture.

## 1. Key Derivation (Argon2id)
APM uses **Argon2id**, the gold standard for password hashing, to derive keys from your master password.
*   **Parameters**: Time=3, Memory=128MB, Parallelism=4.
*   **Three-Layer Derivation**: A single KDF pass generates 96 bytes of key material, which is split into:
    *   **Encryption Key**: Used for the AES-GCM cipher.
    *   **Auth Key**: Used for the HMAC-SHA256 signature.
    *   **Validator Key**: Used for constant-time password verification without decrypting the data.

## 2. Authenticated Encryption
APM implements **AES-256-GCM** for data confidentiality. To provide maximum integrity, it follows an **Encrypt-then-MAC** approach:
1.  Data is encrypted with AES-GCM.
2.  The entire file (header, salt, validator, ciphertext) is signed using **HMAC-SHA256**.
3.  Any modification to the file—even a single bit—is detected during the HMAC check, and the vault will refuse to open.

## 3. Session Security
When you use `pm unlock`, APM creates a temporary session:
*   **Encrypted Storage**: The master password is encrypted with a session-specific key and stored in a restricted file.
*   **Restricted Permissions**: Session files are saved with `0600` equivalent permissions.
*   **Auto-Expiration**: Sessions automatically expire and are deleted based on the timeout you specify.

## 4. Operational Safety
*   **Local Only**: APM never makes network connections. Your data stays on your machine.
*   **Memory Hygiene**: Sensitive byte slices are explicitly overwritten (`Wipe()`) as soon as they are no longer needed.
*   **No Plaintext Leaks**: The master password is never stored on disk in plaintext or logged.
