# Self-Improving Agent

**Category:** Memory & Learning  
**Difficulty:** Intermediate  
**Use Case:** Agent that learns from your feedback  
**Time to Implement:** ~20 minutes  

## Overview

"No, do it this way." Three words that teach your agent. This prompt sets up a framework where your agent learns from explicit corrections and becomes smarter over time.

## The Learning System

```
1. You correct: "No, do it like this"
2. Agent logs correction
3. Agent applies it immediately
4. After 3 similar corrections → Agent asks to confirm as permanent rule
5. You confirm → Added to agent's permanent memory
```

## Implementation

See [OpenClaw Learning System](../../workspace/learning/LEARNING_SYSTEM.md) for the full framework.

**Key files:**
- HOT_MEMORY.md - Global rules
- CONTEXT_MEMORY.md - Domain-specific rules
- CORRECTION_LOG.md - Feedback tracking
- ARCHIVE.md - Retired patterns

## How to Teach Your Agent

### Correction Examples

✅ **"No, be more concise"**
→ Agent logs and becomes more concise going forward

✅ **"I prefer bullet points over paragraphs"**
→ Agent learns formatting preference

✅ **"Always include examples"**
→ Agent adds examples to responses

### Feedback Format

Any of these work:
- "No, do it this way instead"
- "I prefer X"
- "Always do Y"
- "Stop doing Z"

## Repetition Tracking

When the same correction appears 3 times:

```
Agent: "You've corrected me 3 times on this. Should I make it a permanent rule?
  - Global rule (apply everywhere)
  - Domain rule (apply only in [domain])
  - Case-by-case (keep as feedback)"
```

You choose, and the agent remembers.

## Weekly Maintenance

Every Friday at 9 AM:
- Deduplicate corrections
- Archive stale patterns
- Check for 3+ repetitions
- Send you a summary

---

**Read [Context Optimization](02-context-optimization.md) for token management.** 🧠
