# Config Versioning

**Category:** Backup & Persistence  
**Difficulty:** Intermediate  
**Use Case:** Track configuration changes over time  
**Time to Implement:** ~10 minutes  

## Overview

Know what changed, when, and why. Git keeps a history of every commit so you can see exactly what your agent configuration looked like on any date.

## Check History

```bash
# See all commits
git log --oneline

# See changes to SOUL.md
git log -p SOUL.md

# See changes on specific date
git log --since="2026-02-01" --until="2026-02-10"
```

## Rollback

If something breaks:

```bash
# See specific file at older commit
git show abc123:SOUL.md

# Restore file to previous version
git checkout abc123 -- SOUL.md

# Restore entire repo to date
git checkout <date>

# Hard reset (be careful!)
git reset --hard abc123
```

## Tagging Milestones

Mark important versions:

```bash
# Tag a version
git tag -a v1.0 -m "First production version"

# List tags
git tag -l

# Checkout tag
git checkout v1.0
```

## Best Practices

- ✅ Meaningful commit messages
- ✅ Frequent small commits (not huge ones)
- ✅ Tag production versions
- ✅ Review changes before pushing
- ❌ Don't commit secrets
- ❌ Don't skip git

---

Next: [Disaster Recovery](03-disaster-recovery.md)
