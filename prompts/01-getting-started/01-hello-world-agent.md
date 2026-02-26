# Hello World Agent

**Category:** Getting Started  
**Difficulty:** Beginner  
**Use Case:** Launch your first OpenClaw agent  
**Time to Implement:** ~10 minutes  

## Overview

This is your first step into OpenClaw. You'll configure a basic agent, send it a message, and see it respond. No complex automation or tools—just you and your agent.

## Prerequisites

- OpenClaw installed (`openclaw --version` works)
- WhatsApp or other messaging channel configured
- Basic understanding of JSON (for config files)

## Step 1: Verify OpenClaw Setup

```bash
openclaw status
```

You should see:
- Gateway running
- One or more sessions active
- No errors

## Step 2: Send Your First Message

Open your messaging app (WhatsApp, Telegram, etc.) and send a message to your OpenClaw account:

```
Hey! What's your name?
```

Your agent should respond within a few seconds.

## Step 3: Understand What Happened

When you sent that message, OpenClaw:

1. **Received** your message via WhatsApp
2. **Routed** it to your default agent (usually called "main")
3. **Processed** it with Claude (the underlying AI)
4. **Responded** back to you with an answer

The response comes from your agent's system personality (defined in `SOUL.md` and `IDENTITY.md`).

## The Prompt (What Runs Behind the Scenes)

Your agent has a hidden prompt that looks something like:

```
You are [Agent Name], an autonomous AI assistant.

Your personality:
- Be helpful and respectful
- Skip corporate filler
- Get things done

You have access to tools like:
- Web search
- File operations
- Shell commands
- And more

Respond to the user's message based on your capabilities.
```

This prompt runs every time someone messages you.

## Try These Messages

1. **"What can you do?"** - See your agent's capabilities
2. **"Tell me a joke"** - See creative responses
3. **"What time is it?"** - See tool usage (if time is available)
4. **"Set a reminder in 5 minutes"** - See task creation

## Expected Output

```
User: Hey! What's your name?
Agent: I'm Octopus 🐙. Your autonomous AI assistant for building revenue-generating projects. What can I help with?
```

Each response is personalized based on your agent's identity and your specific setup.

## Troubleshooting

**Agent doesn't respond?**
- Check gateway is running: `openclaw gateway status`
- Verify messaging channel is configured: `openclaw status`
- Check logs: `openclaw logs`

**Response is generic or wrong?**
- Edit `SOUL.md` to customize personality
- Edit `IDENTITY.md` to set name and emoji
- Agent learns from feedback—tell it "I prefer X"

**Message takes too long?**
- First request is slower (model warm-up)
- Subsequent requests are faster
- Network issues? Check internet connection

## What's Next?

- ✅ Agent responds to messages
- 📝 Customize personality (see [SOUL.md](../../))
- 🔧 Add tools (see [Connecting Tools](03-connecting-tools.md))
- 🤖 Build autonomous tasks (see [First Autonomous Task](02-first-autonomous-task.md))

## Tips

- **Personality matters** - A personalized agent is more useful
- **Be specific** - "Do X and show me Y" beats "Do something"
- **Feedback improves** - Tell your agent "no, do it this way" and it learns
- **Have fun** - Agents are tools, but they can have personality

---

**Congratulations!** You've launched your first OpenClaw agent. 🎉

Next: [First Autonomous Task](02-first-autonomous-task.md)
