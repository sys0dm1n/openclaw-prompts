# Bitwarden Setup for OpenClaw

**Category:** Security & Credentials  
**Difficulty:** Beginner  
**Use Case:** Securely store and manage all API keys  
**Time to Implement:** ~15 minutes  

## Overview

Bitwarden is a password manager that works perfectly with OpenClaw. Store all your API keys, OAuth tokens, and credentials in one encrypted vault. Your agent can retrieve them securely when needed.

## Why Bitwarden?

✅ **Encrypted** - All data encrypted, even Bitwarden staff can't see it  
✅ **Free** - Bitwarden free tier is excellent  
✅ **CLI Access** - Perfect for agents and automation  
✅ **Cross-platform** - Desktop, mobile, browser, CLI  
✅ **Auditable** - See who accessed what and when  

## Setup (5 Minutes)

### Step 1: Create a Bitwarden Account

Visit https://vault.bitwarden.com and sign up with:
- Strong email (you'll use this for backup)
- **STRONG master password** (minimum 12 characters, uppercase, numbers, symbols)

Example: `MyAwesome!Pwd2026@OpenClaw`

Save your master password somewhere safe (but NOT in git, NOT in code).

### Step 2: Get Your API Key

1. Log into vault.bitwarden.com
2. Go: Settings → Security → Keys → API key
3. Click "View"
4. Copy your `client_id` and `client_secret`
5. **Save these** for your local setup (not in git)

### Step 3: Configure OpenClaw

Store your Bitwarden API key locally (NOT in git):

```bash
# Create a secure local file (in .gitignore)
cat > ~/.openclaw-bw-credentials <<'EOF'
export BW_SERVER="https://vault.bitwarden.com"
export BW_CLIENT_ID="user.your-id-here"
export BW_CLIENT_SECRET="your-secret-here"
EOF

chmod 600 ~/.openclaw-bw-credentials

# Source it when needed
source ~/.openclaw-bw-credentials
```

### Step 4: Verify Setup

```bash
# List all items in vault
bw list items

# Retrieve a specific password
bw get password "MyAPIKey"
```

## Storing Your First API Key

### In Bitwarden (Web UI)

1. Log into vault.bitwarden.com
2. Click "+ Add Item"
3. Choose "Login"
4. Fill in:
   - **Name:** "Brave Search API" (clear, descriptive)
   - **Username:** "brave-api" (or any identifier)
   - **Password:** Paste your actual API key
   - **Notes:** "Brave Search API for web search. Created: Feb 2026. Expires: never"
5. Save

### Via CLI

```bash
# First, unlock your vault
export BW_SESSION=$(bw unlock <master-password> --raw)

# Create a new item
bw create item '{
  "type": 1,
  "name": "Brave Search API",
  "login": {
    "username": "brave-api",
    "password": "BSAzZwUqHQmXIcuzflWJ-jd-g19c8qB"
  },
  "notes": "API key for web search"
}'
```

## Retrieving Credentials in Your Agent

### Option 1: Manually

When your agent needs a credential:

```
Hey agent, what's my Brave API key?
bw get password "Brave Search API"
```

### Option 2: In Scripts

```bash
# Get password and use it
API_KEY=$(bw get password "Brave Search API")

# Use in your agent's task
curl -H "Authorization: $API_KEY" https://api.example.com
```

### Option 3: In Prompts

```
Before you search the web:
1. Retrieve: bw get password "Brave Search API"
2. Use it for requests
3. Never log the key
```

## Best Practices

✅ **DO:**
- Use long, random passwords
- Add notes about when/where key is used
- Rotate keys regularly (monthly if possible)
- Keep master password safe
- Use strong master password (16+ chars)

❌ **DON'T:**
- Share master password
- Commit Bitwarden credentials to git
- Log or print API keys
- Reuse keys across services
- Ignore key rotation

## Organizing Your Vault

Create folders to keep things organized:

```
🔐 Vault
├── 📁 APIs
│   ├── Brave Search API
│   ├── OpenAI API Key
│   └── Anthropic API Key
├── 📁 OAuth
│   ├── GitHub OAuth
│   ├── Google OAuth
│   └── Bitwarden OAuth
├── 📁 Services
│   ├── Twilio API
│   ├── AWS Access Keys
│   └── Database Password
└── 📁 Personal
    ├── Bank Login
    ├── Email Master Password
    └── Backup Codes
```

## Troubleshooting

**"bw: command not found"**
- Install: `brew install bitwarden-cli`

**"Vault is locked"**
- Unlock: `export BW_SESSION=$(bw unlock --raw)`

**"Item not found"**
- List items: `bw list items`
- Search: `bw list items --search "API"`

**"Permission denied"**
- Check file permissions: `chmod 600 ~/.openclaw-bw-credentials`

## Security Checklist

- [ ] Master password is strong (16+ chars)
- [ ] Master password stored safely (memorized or in physical vault)
- [ ] API key file is in .gitignore
- [ ] No credentials in environment variables (use Bitwarden instead)
- [ ] Regular key rotation scheduled (monthly?)
- [ ] Access logs reviewed occasionally

## Next Steps

- ✅ Store API keys in Bitwarden (done)
- 📋 [API Key Management](02-api-key-management.md) - Rotation strategies
- 🔑 [OAuth Patterns](03-oauth-patterns.md) - Secure OAuth flows

---

**Your credentials are now secure.** 🔒

Next: Learn how to rotate keys safely ([API Key Management](02-api-key-management.md)).
