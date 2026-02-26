# Disaster Recovery

**Category:** Backup & Persistence  
**Difficulty:** Advanced  
**Use Case:** Recover agent from backups  
**Time to Implement:** ~30 minutes  

## Overview

Your machine crashes. You need to restore your agent from backups.

## Recovery Steps

1. **Clone backup repo:**
   ```bash
   git clone git@github.com:you/my-agent-backup.git restored-agent
   ```

2. **Copy to OpenClaw workspace:**
   ```bash
   cp -r restored-agent/* ~/.openclaw/workspace/
   ```

3. **Restore secrets (from Bitwarden):**
   ```bash
   bw get password "Brave Search API"
   # Manually restore to .env or config
   ```

4. **Verify agent works:**
   ```bash
   openclaw status
   ```

## Backup Testing

Test recovery monthly:

```bash
# Simulate disaster
cd /tmp
git clone git@github.com:you/my-agent-backup.git test-recovery
cd test-recovery

# Verify all important files
ls -la | grep -E "SOUL|IDENTITY|USER|AGENTS|memory"
```

---

Next: Explore [Memory & Learning](../04-memory-learning/)
