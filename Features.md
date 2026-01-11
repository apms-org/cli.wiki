# APM Features

APM is designed to be a secure-first, local-first password manager with seamless cloud portability.

## Secure Cloud Portability
- **Custom Retrieval Keys**: Choose your own mnemonic key for public vault retrieval.
- **Anonymous Pulls**: Download your vault on a new machine using only your key—no OAuth or signing in required.
- **Encrypted Credential Storage**: All cloud API credentials and tokens are stored inside your encrypted vault, making it fully portable and safe from disk-based discovery.
- **Auto-Sync**: Background watcher ensures your cloud copy is always up to date.

## Robust Architecture
- **Diverse Support**: Manage Passwords, TOTCs, SSH Keys, Wi-Fi Secrets, Secure Notes, and more.
- **Audit Logging**: Every access is logged and encrypted within the vault.
- **Memory Hygiene**: Automatic buffer wiping and ephemeral sessions.
- **Platform Agnostic**: Works on Windows, macOS, and Linux with native clipboard support.

## Zero Trust Philosophy
Everything in APM is local-first. Cloud features are optional and designed to maintain maximum privacy through end-to-end encryption.