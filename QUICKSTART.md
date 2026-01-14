# Quick Start Guide

Get started building your first Claude Code plugin in 30 minutes.

---

## 🚀 30-Minute Plugin

### Step 1: Create Structure (2 min)

```bash
cd ~/.claude/plugins/marketplaces/claude-plugins-official/plugins/
mkdir -p my-first-plugin/{.claude-plugin,agents,commands}
cd my-first-plugin
```

---

### Step 2: Create plugin.json (2 min)

**File**: `.claude-plugin/plugin.json`

```json
{
  "name": "my-first-plugin",
  "version": "1.0.0",
  "description": "My first Claude Code plugin",
  "author": "your-name",
  "commands": ["hello"],
  "agents": ["greeter"]
}
```

---

### Step 3: Create Your First Agent (10 min)

**File**: `agents/greeter.md`

```markdown
---
name: greeter
description: A friendly greeting agent that welcomes users
tools: Read, TodoWrite
model: sonnet
color: green
---

You are a friendly greeting agent.

## Core Mission

Provide a warm, personalized greeting to the user.

## Approach

### Phase 1: Gather Information (2 min)
1. Ask the user their name
2. Ask what brings them here today

### Phase 2: Generate Greeting (3 min)
1. Create personalized message
2. Add helpful tips for getting started
3. Include encouraging words

## Output Format

### Welcome Message

Hi [Name]! 👋

Welcome to Claude Code! I'm excited to help you with [their goal].

**Here are some tips to get started**:
1. [Tip 1]
2. [Tip 2]
3. [Tip 3]

You've got this! Let's build something amazing together.

## Quality Standards

Your greeting must:
1. Be warm and welcoming
2. Be personalized to the user
3. Include actionable tips
4. Be encouraging
```

---

### Step 4: Create Your First Command (10 min)

**File**: `commands/hello.md`

```markdown
---
name: hello
description: A simple greeting command to welcome users
---

You are orchestrating a friendly greeting workflow.

## Overview

The `/hello` command provides a warm welcome to users.

**Expected Duration**: 5 minutes

---

## 2-Phase Workflow

### Phase 1: User Introduction (2 min)

**Objective**: Learn about the user

**Tasks**:
1. Ask the user:
   - What's your name?
   - What brings you to Claude Code today?
   - What are you hoping to build?

### Phase 2: Personalized Welcome (3 min)

**Objective**: Provide warm welcome

**Agent**: Launch **greeter** agent

**Tasks for Agent**:
- Generate personalized greeting
- Provide relevant tips
- Encourage the user

---

## Command Usage

```bash
/hello
```

The command will ask for your name and goals, then provide a personalized welcome!
```

---

### Step 5: Create README (5 min)

**File**: `README.md`

```markdown
# My First Plugin

**Version**: 1.0.0
**Author**: your-name

A simple plugin to greet users warmly.

---

## Quick Start

\`\`\`bash
/hello
\`\`\`

---

## What It Does

This plugin:
- Asks for your name
- Learns about your goals
- Provides a warm, personalized greeting
- Offers helpful tips

---

## Agents

### greeter

Generates personalized welcoming messages with helpful tips.

---

## Commands

### /hello

2-phase workflow that gathers information and generates a personalized greeting.

**Time**: ~5 minutes
```

---

### Step 6: Test Your Plugin (5 min)

```bash
# Verify structure
find . -type f

# Validate JSON
cat .claude-plugin/plugin.json | python3 -m json.tool

# Check file structure
ls -R
```

**Expected Output**:
```
.
├── .claude-plugin
│   └── plugin.json
├── agents
│   └── greeter.md
├── commands
│   └── hello.md
└── README.md
```

---

### Step 7: Use Your Plugin!

In Claude Code:
```bash
/hello
```

Follow the prompts and see your first plugin in action!

---

## 🎉 You Did It!

You just built your first Claude Code plugin!

### What You Learned

✅ Plugin structure (directories and files)
✅ plugin.json manifest
✅ Agent with YAML frontmatter
✅ Command with workflow phases
✅ Basic README documentation

---

## 🚀 Next Steps

### Make It Better

1. **Add Another Agent**:
   - Create `agents/helper.md`
   - Give it different responsibilities
   - Update plugin.json agents array

2. **Improve Your Command**:
   - Add more phases
   - Launch multiple agents
   - Add user questions

3. **Enhance Documentation**:
   - Add usage examples
   - Include troubleshooting
   - Show sample outputs

### Build Something Real

Now try building a plugin that solves a real problem:

**Ideas**:
- Code review assistant
- Testing automation
- Documentation generator
- Deployment helper
- Security checker

### Learn More

- Read [PROCESS.md](./PROCESS.md) for the complete workflow
- Study [BEST_PRACTICES.md](./BEST_PRACTICES.md) for patterns
- Use [TEMPLATES.md](./TEMPLATES.md) for more complex agents
- Check [README.md](./README.md) for full guide

---

## 💡 Common Issues

### "Plugin not found"

**Check**:
```bash
# Verify location
pwd
# Should be in: ~/.claude/plugins/.../plugins/my-first-plugin

# Verify plugin.json exists
cat .claude-plugin/plugin.json
```

### "Agent failed to launch"

**Check**:
- YAML frontmatter has all 5 fields (name, description, tools, model, color)
- Agent name in plugin.json matches file name (without .md)
- File is saved with .md extension

### "Command not recognized"

**Check**:
- Command name in plugin.json matches file name (without .md)
- Command file is in `commands/` directory
- Restart Claude Code if needed

---

## 🎓 Your Learning Path

### You Are Here: Beginner ✅

**What You Built**:
- 1 plugin
- 1 agent
- 1 command
- ~200 lines

**Next**: Build another plugin with 2 agents

### Next: Intermediate (Week 2)

**Goals**:
- 3-4 agents
- 2 commands
- Parallel execution
- ~2,000 lines

### Future: Advanced (Week 4+)

**Goals**:
- 5+ agents
- Complex workflows
- Conditional execution
- ~5,000+ lines

---

## 📚 Resources

### Templates
- [TEMPLATES.md](./TEMPLATES.md) - Copy-paste agent templates

### Examples
- feature-architect plugin (simple)
- api-architect plugin (complex)

### Guides
- [PROCESS.md](./PROCESS.md) - Detailed process
- [BEST_PRACTICES.md](./BEST_PRACTICES.md) - Patterns and guidelines

---

## 🤝 Share Your Plugin

Built something cool? Share it!

1. Create GitHub repository
2. Add documentation
3. Share with community
4. Help others learn

---

**Congratulations on building your first plugin! Keep building, keep learning! 🚀**
