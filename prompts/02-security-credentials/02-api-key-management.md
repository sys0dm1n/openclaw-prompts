# API Key Management

**Category:** Security & Credentials  
**Difficulty:** Intermediate  
**Use Case:** Rotate, protect, and audit your API keys  
**Time to Implement:** ~10 minutes (per key)  

## Overview

API keys are valuable. Bad actors want them. This prompt shows how to manage keys safely throughout their lifecycle: creation, storage, rotation, and retirement.

## Key Lifecycle

```
Create → Store → Use → Rotate → Retire
  1        2       3      4        5
```

## Step 1: Creation

When creating a new API key:

- ✅ Use official provider (GitHub, Brave, etc.)
- ✅ Give it a clear, descriptive name
- ✅ Add expiration date if possible (90 days is standard)
- ✅ Restrict permissions (read-only when possible, not full admin)
- ✅ Note the creation date

## Step 2: Storage

Once created:

```bash
# Store in Bitwarden (see Bitwarden Setup)
bw create item '{
  "type": 1,
  "name": "Service API Key",
  "login": {
    "username": "service-api",
    "password": "YOUR_KEY_HERE"
  },
  "notes": "Created: 2026-02-26. Expires: 2026-05-26. Permissions: read-only"
}'
```

## Step 3: Use Safely

When your agent uses the key:

✅ **Do:**
```bash
# Retrieve, use, never log
API_KEY=$(bw get password "Service API")
curl -H "Authorization: Bearer $API_KEY" https://api.service.com
```

❌ **Don't:**
```bash
# Never hardcode or log
API_KEY="xxx"
echo "Using key: $API_KEY"  # BAD!
curl ... -v  # Shows key in verbose output
```

## Step 4: Rotation (The Important Part)

Rotate keys regularly:

**Schedule:**
- Standard: Every 90 days
- High-security: Every 30 days
- Compromised: Immediately

**How to Rotate:**

1. Create new key in provider (don't delete old one yet)
2. Update Bitwarden with new key
3. Test that new key works
4. Update agent to use new key
5. Monitor for errors (24-48 hours)
6. Delete old key in provider
7. Note in Bitwarden: "Rotated 2026-05-26"

**Automation (via agent):**

```
Every 90 days:
1. Generate new API key in [service]
2. Update Bitwarden entry
3. Test API calls with new key
4. Delete old key
5. Log rotation in team channel
```

## Step 5: Retirement

When a key is no longer needed:

1. Stop using it (remove from code)
2. Delete from provider
3. Archive in Bitwarden (notes: "Retired 2026-05-26")
4. Keep for audit purposes (1 year minimum)

## Auditing Keys

Regularly review what keys you have:

```bash
# List all keys
bw list items --search "API"

# Check creation dates in notes
bw get item "Service API"
```

**Questions to ask:**
- Is this key still used?
- How long ago was it rotated?
- Who has access?
- Is it documented?

## Common Mistakes to Avoid

❌ **Key Reuse** - Don't use same key for multiple services  
❌ **No Rotation** - Never rotate = high compromise risk  
❌ **Full Permissions** - Don't give keys more access than needed  
❌ **Logging Keys** - Never print keys to logs  
❌ **Long Expiry** - 2+ years = too long  
❌ **No Documentation** - Record what, when, why  

## Best Practices

✅ **Document everything** - Creation date, rotation date, purpose  
✅ **Use scopes** - If possible, restrict what key can do  
✅ **Short expiry** - 90 days or less  
✅ **Monitor usage** - Watch for unusual activity  
✅ **Automate rotation** - Don't forget, use cron jobs  
✅ **Audit regularly** - Monthly key inventory  

## Real-World Example

**Brave Search API Rotation Schedule:**

```
Brave Search API Created: 2026-02-26
Expires: 2026-05-26 (90 days)

Rotation history:
- 2026-02-26: Initial creation
- 2026-05-26: First rotation (planned)
- 2026-08-24: Second rotation (planned)
- etc.
```

## Automated Rotation (Advanced)

Set up an agent to rotate keys automatically:

```
Every 90 days at midnight:
1. Check key creation date
2. If older than 85 days:
   a. Create new API key in provider
   b. Test it works
   c. Update Bitwarden
   d. Delete old key
   e. Log rotation
3. If any failures, notify ops team
```

## Compromised Key? What to Do

If a key is leaked or compromised:

1. **Immediately** - Delete the compromised key
2. **Within minutes** - Create new key, update Bitwarden
3. **Within hours** - Monitor provider's audit logs for unauthorized access
4. **Notify** - Tell provider if you think it was misused
5. **Review** - Check what the key had access to, was it used?
6. **Document** - Note in Bitwarden what happened

---

**Next:** Learn [OAuth Patterns](03-oauth-patterns.md) for more complex authentication. 🔑
