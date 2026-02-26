# Connecting Tools

**Category:** Getting Started  
**Difficulty:** Intermediate  
**Use Case:** Use OpenClaw's powerful tools in your agent  
**Time to Implement:** ~20 minutes  

## Overview

Your agent can do much more than chat. OpenClaw gives agents access to tools like:

- 🔍 **Web Search** - Look up information online
- 📁 **File Operations** - Read, write, edit files
- 🖥️ **Shell Commands** - Run scripts and programs
- 🌐 **Browser Control** - Automate web interactions
- 🤖 **Image Analysis** - Understand visual content
- 📞 **Messaging** - Send messages to users
- And many more...

This prompt shows how to make your agent use these tools effectively.

## Prerequisites

- Completed: [First Autonomous Task](02-first-autonomous-task.md)
- API keys configured (Brave Search, etc.)
- Basic comfort with commands

## Available Tools (Quick Reference)

| Tool | What It Does | Example |
|------|-------------|---------|
| **web_search** | Search the internet | `web_search: "latest AI news 2026"` |
| **web_fetch** | Get content from a URL | `web_fetch: https://example.com` |
| **exec** | Run shell commands | `exec: "ls -la /Users/alain/"` |
| **browser** | Control a web browser | `browser: "click button, fill form"` |
| **image** | Analyze images | `image: describe this photo` |
| **message** | Send messages | `message: "To WhatsApp: Hey!"` |
| **read** | Read files | `read: /path/to/file.txt` |
| **write** | Write files | `write: /path/to/file.txt "content"` |
| **edit** | Edit files | `edit: /path/to/file.txt "find" "replace"` |

## Example 1: Web Search Task

**Prompt:**
```
Search for "OpenClaw best practices" and summarize the top 3 results.
```

**What Happens:**
1. Agent uses web_search tool
2. Gets 3-5 results
3. Fetches each URL
4. Summarizes findings
5. Reports back to you

**Your agent does this automatically.**

## Example 2: File Automation

**Prompt:**
```
Read my todo.txt file.
- Count total items
- List items due today
- Mark completed items as done
- Save the file
```

**What Happens:**
1. Agent reads todo.txt
2. Analyzes content
3. Updates file
4. Confirms completion

## Example 3: Combined Tools

**Prompt:**
```
Research task:
1. Search for "top 5 AI tools 2026"
2. For each tool, fetch its homepage
3. Extract pricing information
4. Create a comparison table
5. Save to research.md
6. Send summary via message
```

## How to Trigger Tool Use

You don't need to say "use the web_search tool." Just describe what you want:

❌ **Don't say:** "Execute the web_search function with query='..'"  
✅ **Do say:** "Find the latest news about X"

The agent is smart enough to know which tools to use.

## Configuring API Keys

Many tools need API keys. Store them securely in Bitwarden:

```bash
# Retrieve from Bitwarden when needed
bw get password "Brave Search API"
```

OpenClaw reads from Bitwarden automatically (if configured).

## Best Practices

1. **Be specific** - "Find pricing info" beats "search the web"
2. **One task per request** - "Do A, then B" is clearer than mixing them
3. **Show expected format** - "Create a CSV with columns: name, price, url"
4. **Error handling** - "If you can't find it, let me know why"

## Common Patterns

### Pattern 1: Daily Web Research

```
Every morning:
1. Search for "my industry news"
2. Get top 3 results
3. Summarize findings
4. Save to research.md
5. Send me summary
```

### Pattern 2: File Processing

```
Every Friday:
1. Read data.csv
2. Analyze columns A and B
3. Create summary stats
4. Append to stats.txt
5. Notify me when done
```

### Pattern 3: Web Automation

```
Monitor our competitor's website:
1. Visit competitor.com every hour
2. Check if pricing changed
3. If yes, notify me
4. Log all changes to changes.log
```

## Troubleshooting

**Agent says "tool not available"**
- Check tool is enabled in OpenClaw config
- Verify API keys are configured
- Some tools need additional setup

**API calls are slow**
- Parallel requests take time
- Consider splitting into multiple tasks
- Some APIs have rate limits

**Tool usage doesn't work as expected**
- Be more specific in your prompt
- Break into smaller steps
- Give examples of expected output

## Tips

- **Chain tools together** - One tool's output becomes another's input
- **Save results** - Use write/edit to keep findings organized
- **Set schedules** - Use cron to run regular research/monitoring
- **Error messages are helpful** - When a tool fails, it tells you why

## Next Steps

- ✅ Create responsive agents (done)
- ✅ Build autonomous tasks (done)
- ✅ Connect tools for powerful automation (done)
- 🔐 Secure everything (next: Security section)
- 💾 Set up backups (next: Backup section)

## Real-World Example

**Competitive Intelligence Agent:**

```
Every Monday morning:
1. Search for competitors' announcements
2. Fetch press release pages
3. Extract key information
4. Create comparison table
5. Identify threats & opportunities
6. Send summary to team

Result: 2 hours of work done by agent in seconds
```

---

**You're now a power user!** Your agent can do real work. 🎯

Next: Learn security best practices (Security section).
