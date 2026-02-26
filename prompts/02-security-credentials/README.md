# Security & Credentials

Protect your agent and automate safely. This section covers best practices for managing secrets, API keys, and sensitive data.

## 📚 Prompts in This Section

1. **[Bitwarden Setup](01-bitwarden-setup.md)** - Secure credential storage
   - Store all API keys in Bitwarden
   - Encrypt at rest, access securely
   
2. **[API Key Management](02-api-key-management.md)** - Rotate and protect keys
   - Best practices for key storage
   - Rotation strategies
   
3. **[OAuth Patterns](03-oauth-patterns.md)** - Secure API authentication
   - OAuth 2.0 flows
   - Token management

## 🔒 Core Principles

1. **Never hardcode secrets** - Always use secure storage
2. **Encrypt everything** - At rest and in transit
3. **Rotate regularly** - Don't use the same key forever
4. **Audit access** - Know who accessed what and when
5. **Separate concerns** - Staging keys different from production

## Quick Start

Store your first API key in Bitwarden:

1. Open Bitwarden vault
2. Create new item for "API Key Name"
3. Store: username, password (the key), notes
4. Retrieve when needed: `bw get password "API Key Name"`

---

**Read [Bitwarden Setup](01-bitwarden-setup.md) to get started.** 🔐
