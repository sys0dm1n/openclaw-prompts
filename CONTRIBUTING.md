# Contributing to OpenClaw Prompts

Welcome! We're excited you want to contribute. This guide will help you get started.

## 📋 Before You Start

- Read the [Code of Conduct](CODE_OF_CONDUCT.md)
- Check [existing prompts](prompts/) to avoid duplicates
- Ensure your prompt has been tested with OpenClaw

## 🚀 How to Contribute

### Option 1: Add a New Prompt (Most Common)

1. **Fork the repo** and create a new branch:
   ```bash
   git checkout -b add/my-awesome-prompt
   ```

2. **Create your prompt file** using the template below:
   ```bash
   cp prompts/00-template.md prompts/XX-category/YY-your-prompt-name.md
   ```

3. **Fill in the template** (see below)

4. **Test your prompt** - Make sure it actually works with OpenClaw

5. **Commit and push**:
   ```bash
   git add prompts/
   git commit -m "Add: Your prompt description"
   git push origin add/my-awesome-prompt
   ```

6. **Open a Pull Request** - Link any relevant issues, provide context

### Option 2: Improve an Existing Prompt

- Find the prompt in `prompts/`
- Edit it directly (fix typos, improve clarity, add examples)
- Submit a PR with the change
- Explain what you improved in the PR description

### Option 3: Report Issues

- Found a bug or prompt that doesn't work?
- Open an issue with:
  - What you tried
  - What you expected
  - What happened instead
  - Your OpenClaw version

## 📝 Prompt Template

```markdown
# Prompt Title

**Category:** Getting Started / Security / Backup / Memory / etc.  
**Difficulty:** Beginner / Intermediate / Advanced  
**Use Case:** What is this for?  
**Time to Implement:** ~5-15 minutes  

## Overview

One-paragraph summary of what this prompt does and why it's useful.

## Prerequisites

- OpenClaw installed and configured
- (Any specific skills, API keys, or setup needed)

## The Prompt

```
[Paste your actual prompt here]
[This is what you'd send to your OpenClaw agent]
```

## How to Use

1. Step 1: Description
2. Step 2: Description
3. Step 3: Description

### Example Output

```
Expected result or screenshot of what happens
```

## Tips & Tricks

- Best practice 1
- Best practice 2
- Common gotcha and how to fix it

## Variations

- **For beginners**: Simplified version
- **For advanced users**: Enhanced version with more features
- **For [specific use case]**: Tailored version

## Related Prompts

- [Other relevant prompt](../path/to/prompt.md)
- [Another related prompt](../path/to/prompt.md)

## Questions?

Ask in [Discussions](https://github.com/sys0dm1n/openclaw-prompts/discussions) or open an issue.

## Contributors

- @your-github-handle
```

## 📋 Checklist Before Submitting

- [ ] Prompt is tested and actually works
- [ ] Follows the template above
- [ ] Has clear title and description
- [ ] Includes prerequisites
- [ ] Includes step-by-step instructions
- [ ] Includes at least one example or expected output
- [ ] Grammar and spelling are correct
- [ ] No proprietary secrets (API keys, passwords, etc.)
- [ ] Links to related prompts are correct

## 🎨 Style Guide

### Writing Style
- **Clear & direct** - Get to the point
- **Beginner-friendly** - Explain jargon
- **Practical** - Real examples, not theory
- **Honest** - Include limitations and gotchas

### File Naming
```
01-basic-example.md        # Clear, lowercase, hyphenated
02-advanced-version.md     # Numbering helps with ordering
```

### Code Blocks
```markdown
# Use syntax highlighting
\`\`\`bash
bw login user@example.com
\`\`\`

\`\`\`python
import openai
\`\`\`

\`\`\`json
{"config": "example"}
\`\`\`
```

## 🏆 Review Process

1. **Submission** - You open a PR
2. **Initial Review** - We check:
   - Does it follow the template?
   - Is the prompt clear and useful?
   - Are there any security concerns?
3. **Community Feedback** - Others can comment and suggest improvements
4. **Approval** - Once approved, we merge and celebrate! 🎉

## 💡 Ideas for Contributions

Not sure what to add? Here are ideas:

- **Your best prompt** - Something that saved you time or solved a problem
- **Improved version** - Take an existing prompt and make it better
- **Specific use case** - "I needed this for X and here's how I did it"
- **Bug fix** - Found an error? Fix it!
- **Documentation** - Clarify confusing sections
- **Translations** - Help non-English speakers

## ❓ Questions?

- 📖 **How OpenClaw works?** Check [OpenClaw Docs](https://docs.openclaw.ai)
- 💬 **Need help writing a prompt?** Open a [Discussion](https://github.com/sys0dm1n/openclaw-prompts/discussions)
- 🐛 **Found a bug?** Open an [Issue](https://github.com/sys0dm1n/openclaw-prompts/issues)

## 📜 License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).

---

**Thank you for contributing!** Your prompts help the entire community. 🙏
