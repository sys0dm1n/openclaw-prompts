# Daily Git Backup

**Category:** Backup & Persistence  
**Difficulty:** Beginner  
**Use Case:** Automated daily backups to GitHub  
**Time to Implement:** ~15 minutes  

## Overview

Your agent's configuration, memory, and scripts are valuable. Back them up daily to GitHub so you never lose them.

This prompt sets up a cron job that:
- Runs every day (e.g., 3 AM)
- Backs up your agent config
- Commits to GitHub
- Verifies success
- Notifies you of any errors

## Prerequisites

- GitHub repo created (`my-agent-backup`)
- SSH access to GitHub configured
- Basic git knowledge

## Step 1: Create GitHub Repo

On GitHub.com:
1. Create new repo: `my-agent-backup` (private recommended)
2. Add `.gitignore` to exclude secrets
3. Clone to your machine

## Step 2: Create Backup Script

Create `/Users/alain/.openclaw/workspace/scripts/daily-backup.sh`:

```bash
#!/bin/bash
# Daily backup to GitHub

REPO_DIR="/path/to/backup/repo"
cd "$REPO_DIR" || exit 1

# Copy agent config (avoid secrets)
cp -r ~/.openclaw/workspace/* .
rm -rf .git node_modules *.log

# Commit
git add .
git commit -m "Daily backup: $(date +%Y-%m-%d)"

# Push
git push origin main
```

## Step 3: Set Up Cron Job

```bash
# Run at 3 AM every day
0 3 * * * /Users/alain/.openclaw/workspace/scripts/daily-backup.sh
```

## Step 4: Test

```bash
# Run backup manually
/Users/alain/.openclaw/workspace/scripts/daily-backup.sh

# Check GitHub
# You should see new commit
```

## What Gets Backed Up?

✅ **Do backup:**
- SOUL.md, IDENTITY.md, USER.md (your personality)
- Memory files (agent learnings)
- Scripts and prompts
- Configuration (safe parts)

❌ **Don't backup:**
- `.env` files
- API keys
- Master passwords
- OAuth tokens
- .git folder

## .gitignore (Example)

```
# Secrets - NEVER COMMIT
.env*
*.secret
*token*
*apikey*
.bitwarden/

# Files
node_modules/
.DS_Store
*.log

# Large files
*.zip
*.tar.gz
```

## Error Handling

If backup fails:

```bash
# Check connection
git push --dry-run

# Fix git config
git config --global user.email "agent@example.com"
git config --global user.name "Agent Name"

# Verify SSH works
ssh -T git@github.com
```

## Notifications

Get notified when backup completes:

```bash
# Add to script
if [ $? -eq 0 ]; then
  echo "✅ Backup successful"
else
  echo "❌ Backup failed"
  # Send notification (WhatsApp, email, etc.)
fi
```

## Verify Backups Work

Monthly:
```bash
# Clone into temp directory
cd /tmp
git clone git@github.com:you/my-agent-backup.git test-restore

# Check files are there
ls -la test-restore/

# Verify important files exist
cat test-restore/SOUL.md
```

---

**Your agent is now backed up daily!** 💾

Next: [Config Versioning](02-config-versioning.md)
