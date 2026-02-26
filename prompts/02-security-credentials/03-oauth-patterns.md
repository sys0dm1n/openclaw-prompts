# OAuth Patterns

**Category:** Security & Credentials  
**Difficulty:** Advanced  
**Use Case:** Secure OAuth 2.0 authentication flows  
**Time to Implement:** ~30 minutes  

## Overview

OAuth 2.0 is an industry-standard way to securely authenticate without sharing passwords. Use this when integrating with services like Google, GitHub, or custom APIs.

## When to Use OAuth

| Scenario | Use This |
|----------|----------|
| API key from provider | Simple API key |
| User grants you access | **OAuth 2.0** |
| Service account | OAuth with credentials |
| Rotating credentials | **OAuth** |

## OAuth Flow (Simplified)

```
1. User clicks "Login with Google"
2. You redirect to Google
3. User approves ("Yes, app can access...")
4. Google gives you a token
5. You use token to access Google API
6. Token expires, you refresh it
7. Repeat
```

## Storing OAuth Tokens Safely

**Where to store:**
- ✅ Bitwarden (encrypted)
- ✅ Environment variables (if secure)
- ❌ Files (unless encrypted)
- ❌ Config files
- ❌ Database (without encryption)

**In Bitwarden:**

```bash
bw create item '{
  "type": 1,
  "name": "GitHub OAuth",
  "login": {
    "username": "github-oauth",
    "password": "gho_16C7e42F292c6912E7710c838347Ae178B4a"
  },
  "notes": "GitHub OAuth token. Scopes: repo,user. Created: 2026-02-26. Expires: 2026-05-26"
}'
```

## OAuth Token Rotation

Tokens should be rotated just like API keys:

```bash
# Every 90 days (or per provider requirements)
1. Revoke old token at provider (e.g., GitHub settings)
2. Create new token
3. Update Bitwarden
4. Test access works
5. Delete old token
```

## Refresh Tokens

Some OAuth providers give you a "refresh token" (used to get new access tokens without user interaction):

```bash
# Store refresh token in Bitwarden
{
  "type": 1,
  "name": "Google OAuth Refresh Token",
  "login": {
    "username": "google-refresh",
    "password": "1//0gx... (refresh token)"
  },
  "notes": "Also need client_id and client_secret"
}
```

## Common OAuth Providers

| Provider | Pattern | Token Lifespan |
|----------|---------|---|
| **GitHub** | Personal access token | 1 year |
| **Google** | OAuth code flow | 1 hour (access) / refresh |
| **AWS** | Temporary credentials | 15 min - 1 hour |
| **Bitwarden** | OAuth client credentials | 90 min (default) |

## Real-World Example: GitHub OAuth

**Goal:** Let your agent access private GitHub repos

**Step 1: Create GitHub Token**
1. GitHub Settings → Developer settings → Personal access tokens
2. "Generate new token"
3. Scopes: `repo`, `user`
4. Expiration: 90 days
5. Copy token

**Step 2: Store in Bitwarden**
```bash
bw create item '{
  "type": 1,
  "name": "GitHub OAuth Token",
  "login": {
    "username": "github-token",
    "password": "ghp_your_token_here"
  },
  "notes": "Scopes: repo, user. Expires: 2026-05-26"
}'
```

**Step 3: Use in Agent**
```bash
# Get token from Bitwarden
GITHUB_TOKEN=$(bw get password "GitHub OAuth Token")

# Use it
curl -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/user/repos
```

## Security Best Practices

✅ **Do:**
- Rotate regularly (90 days max)
- Use minimal scopes (only what you need)
- Store in Bitwarden (encrypted)
- Monitor provider's audit logs
- Revoke immediately if compromised

❌ **Don't:**
- Share tokens
- Commit to git
- Log tokens
- Use for multiple purposes
- Skip rotation

## OAuth Scope Best Practices

GitHub example:

```
Minimal (most secure):
- repo:read (read-only access)
- user:email (just email)

More permissive:
- repo (read/write)
- user (all user data)

Avoid if possible:
- admin (full access)
- write (everything)
```

Always ask: "What's the minimum access I need?"

## Automated Token Refresh

For services with refresh tokens:

```bash
# Every 45 days, refresh the token
0 0 * * * agent-task: "Refresh OAuth tokens"

Agent task:
1. Get refresh token from Bitwarden
2. Call provider's refresh endpoint
3. Get new access token
4. Update Bitwarden
5. Test access works
6. Log completion
```

## Troubleshooting

**"Token expired"**
- Refresh using refresh token
- Or create new OAuth token
- Update Bitwarden

**"Unauthorized" (401)**
- Check token is valid
- Check scopes are correct
- Check token hasn't been revoked

**"Insufficient scopes"**
- Token doesn't have permission you need
- Create new token with correct scopes
- Update Bitwarden

## Audit OAuth Usage

Monthly audit:

```bash
# List all OAuth tokens
bw list items --search "OAuth"

# For each one:
- Check creation date
- Check expiration date
- Check if it's still used
- Check it has minimal scopes
```

---

**You're now a OAuth security expert!** 🔒

Next: Set up backup and persistence ([Backup section](../03-backup-persistence/)).
