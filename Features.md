# APM Features

APM is designed to be a comprehensive and secure secret management solution. Below are the core features supported in the current version.

## 1. Supported Secret Types
APM supports a wide variety of secrets beyond just simple passwords:

*   **Passwords**: Standard account/username/password entries.
*   **TOTP**: Timed One-Time Passwords for 2FA.
*   **Tokens**: Specialized entries for API tokens, personal access tokens, etc. (includes a 'Type' field for categorization like GitHub, PyPI).
*   **SSH Keys**: Secure storage for private SSH keys with multi-line support.
*   **API Keys**: Label/Service/Key entries for developer tools.
*   **Wi-Fi Credentials**: SSID/Password/Security Type storage.
*   **Recovery Codes**: Multi-line lists of backup codes for various services.
*   **Secure Notes**: Encrypted multi-line text notes.

## 2. Smart Retrieval & Interaction
*   **Interactive Getting**: Running `pm get` without arguments allows you to browse entries by selecting a category.
*   **Fuzzy Search**: Provide a query (e.g., `pm get git`) to search across all secret types instantly.
*   **Instant Narrowing**: If a search matches exactly one entry, it is displayed immediately.
*   **Interactive Editing**: The `pm edit` command features a guided interface to update any field of an entry while preserving others.

## 3. Health & Auditing
*   **Vault Health Scan**: The `pm scan` command performs an offline analysis of your passwords, identifying weak ones and detecting reuse across different accounts.
*   **Encrypted Audit Log**: Every addition, deletion, or modification is logged within the vault itself. Use `pm audit` to see the full, tamper-evident history.

## 4. Portability
*   **Import/Export**: Move your data securely between devices using JSON (encrypted or plaintext), CSV, or TXT formats.
