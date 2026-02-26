# First Autonomous Task

**Category:** Getting Started  
**Difficulty:** Beginner  
**Use Case:** Make your agent work independently on a task  
**Time to Implement:** ~15 minutes  

## Overview

Now that you have an agent responding to messages, let's make it do real work. This prompt shows how to give your agent a task that it completes on its own, without you watching over it.

## Prerequisites

- Completed: [Hello World Agent](01-hello-world-agent.md)
- Basic familiarity with OpenClaw commands
- 15 minutes of your time

## What You'll Build

An agent that:
1. Wakes up on a schedule (e.g., every morning)
2. Completes a task (e.g., check your calendar, summarize news)
3. Reports results back to you
4. Does all of this without you asking

## The Prompt

Send this to your agent (or set it as a cron job):

```
It's morning. Your job:

1. Check what happened overnight (read recent logs/messages)
2. Identify 1 important task I should know about
3. Summarize in 1-2 sentences max
4. Send me the update

Be concise. Skip the small stuff. Focus on what matters.
```

## How to Use (Option 1: Manual)

Send the prompt above to your agent via WhatsApp:

```
It's morning. Your job:
1. Check what happened overnight
2. Identify 1 important task
3. Summarize in 1-2 sentences
4. Send me the update
```

Your agent processes it and responds with findings.

## How to Use (Option 2: Automated - Cron Job)

Set up a daily cron job to run this automatically:

```bash
# Run at 9 AM every day
0 9 * * * openclaw cron add \
  --name "Morning Briefing" \
  --schedule "0 9 * * *" \
  --task "Morning briefing: check overnight activity, identify 1 key task, summarize for the user"
```

Result: You get a notification every morning without asking.

## Example Output

```
☀️ Morning Briefing

1 new email from your boss about the Q1 project
1 GitHub notification about your deployment
Everything else is quiet

Action: Reply if you need more details.
```

## Key Concept: Autonomy

This is where agents shine. Instead of:

```
You: "What happened last night?"
Agent: (responds)
You: "Now check my calendar"
Agent: (responds)
```

You set it up once and the agent keeps working:

```
Agent wakes up automatically → checks everything → reports to you
```

This is how you offload routine work to your agent.

## Building Your Own Tasks

Think about tasks you do every day:

- **Checking status** - "Any errors in my logs?"
- **Summarizing news** - "What happened in tech this week?"
- **Monitoring metrics** - "Is anything out of the ordinary?"
- **Reminder chasing** - "What's due today?"

Turn each into a prompt and schedule it.

## Tips

- **Be specific** - "Summarize in 1-2 sentences" beats "Tell me everything"
- **Set frequency** - Daily? Weekly? When needed?
- **Use cron for repetitive tasks** - So they happen without you
- **Use heartbeats for reactive tasks** - When you want immediate feedback

## Troubleshooting

**Agent doesn't complete the task?**
- Break it into smaller steps
- Give it tools it needs (e.g., if it needs to check logs, make sure it has access)
- Be explicit about what "done" means

**Task runs but doesn't notify you?**
- Ensure messaging channel is configured
- Check agent has your phone number/chat ID
- Verify notification permissions

**Too many notifications?**
- Adjust frequency (not every hour, maybe daily)
- Make task requirements more specific (fewer false positives)

## Next Steps

- ✅ Agent responds to messages (done)
- ✅ Agent completes autonomous tasks (done)
- 🔧 Add tools to make it more powerful (next: [Connecting Tools](03-connecting-tools.md))
- 🔐 Secure it with best practices (next: Security section)

## Real-World Example

**Morning Briefing Agent:**

```
Every morning at 9 AM:
1. Check unread emails (count by sender)
2. List overdue tasks
3. Check weather
4. Send summary via WhatsApp

Run time: ~30 seconds
Your time saved: ~5 minutes per day = 30+ hours per year
```

---

**Congratulations!** Your agent is now truly autonomous. 🚀

Next: [Connecting Tools](03-connecting-tools.md) to make it even more powerful.
