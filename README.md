# Claude Plugin Development Guide

A comprehensive guide for building production-grade Claude Code plugins with multiple specialized agents and orchestrated workflows.

**Created**: January 14, 2026
**Author**: munyamakosa

---

## 📚 What This Repository Contains

This repository documents the complete process of building two professional Claude Code plugins:

1. **feature-architect** - General feature development with research, scalability, and documentation
2. **api-architect v2.0.0** - World-class API architecture for large-scale AI systems

**Total Implementation**: 10,803 lines across 2 plugins, 8 agents, 3 commands

---

## 🎯 Why This Guide Exists

Building Claude Code plugins can be complex. This guide provides:

- ✅ **Complete process documentation** from research to implementation
- ✅ **Real-world examples** of production plugins
- ✅ **Best practices** discovered during development
- ✅ **Template structures** for agents and commands
- ✅ **Integration patterns** for multi-agent orchestration
- ✅ **Quality standards** for professional plugins

---

## 📖 Documentation Structure

```
claude-plugin-development-guide/
├── README.md (this file)
├── PROCESS.md - Complete step-by-step process we followed
├── BEST_PRACTICES.md - Lessons learned and best practices
├── TEMPLATES.md - Agent and command templates
└── examples/
    ├── feature-architect/ - Reference implementation
    └── api-architect/ - Reference implementation
```

---

## 🚀 Quick Start

### Prerequisites

- Claude Code CLI installed
- Understanding of YAML frontmatter
- Knowledge of Markdown
- Familiarity with Claude Agent SDK concepts

### Plugin Location

Plugins are stored in:
```
~/.claude/plugins/marketplaces/claude-plugins-official/plugins/
```

### Basic Plugin Structure

```
your-plugin/
├── .claude-plugin/
│   └── plugin.json          # Plugin manifest
├── agents/
│   ├── agent-1.md          # Specialized agent
│   ├── agent-2.md          # Specialized agent
│   └── agent-3.md          # Specialized agent
├── commands/
│   ├── command-1.md        # Orchestrated workflow
│   └── command-2.md        # Orchestrated workflow
└── README.md               # Comprehensive documentation
```

---

## 🏗️ The Process We Followed

See [PROCESS.md](./PROCESS.md) for the complete step-by-step guide.

**High-Level Overview**:

1. **Research Phase** (Day 1)
   - Understand Claude Agent SDK
   - Research agentic workflow patterns
   - Study existing plugin structures
   - Define requirements

2. **Planning Phase** (Day 1)
   - Design plugin architecture
   - Define agent responsibilities
   - Plan command workflows
   - Prioritize features (P0/P1/P2)

3. **Implementation Phase** (Day 1-2)
   - Create plugin structure
   - Write agent specifications
   - Build orchestrated commands
   - Write comprehensive documentation

4. **Verification Phase** (Day 2)
   - Validate JSON syntax
   - Verify file structure
   - Test agent integration
   - Check for completeness

**Total Time**: ~2 days for 2 complete plugins

---

## 🎨 What We Built

### Plugin 1: feature-architect (2,474 lines)

**Purpose**: Comprehensive feature development with architecture research, scalability analysis, and documentation

**Agents**:
- `architecture-researcher` (291 lines) - Web research for best practices
- `scalability-architect` (524 lines) - DRY analysis, type safety, performance
- `documentation-writer` (915 lines) - CLAUDE.md, code docs, API docs, specs

**Commands**:
- `add-feature` (744 lines) - 8-phase orchestrated workflow

**Use Case**: Building full-stack features with proper architecture and documentation

---

### Plugin 2: api-architect v2.0.0 (7,393 lines)

**Purpose**: World-class API architecture for large-scale AI systems with Next.js

**Agents**:
- `api-architect` (925 lines) - Architecture design, REST, versioning
- `api-security-auditor` (1,038 lines) - OWASP API Top 10 compliance
- `api-performance-optimizer` (810 lines) - Caching, database, payload optimization
- `ai-api-specialist` (1,401 lines) - Streaming, tokens, model routing, RAG
- `api-observability-engineer` (994 lines) - OpenTelemetry, metrics, logging

**Commands**:
- `build-api` (727 lines) - 7-phase build workflow
- `audit-api` (799 lines) - 6-phase audit workflow

**Use Case**: Building and auditing production APIs handling 100k+ requests/day

---

## 💡 Key Insights

### 1. Agent Specialization

**Each agent should have ONE clear responsibility**:
- ✅ Good: `api-security-auditor` - Focuses only on OWASP compliance
- ❌ Bad: `api-helper` - Vague, does everything

### 2. Orchestrated Commands

**Commands coordinate multiple agents in workflows**:
- Launch agents in sequence or parallel
- Collect and synthesize outputs
- Generate comprehensive reports
- Provide clear next steps

### 3. Tool Permissions

**Give agents only the tools they need**:
- All agents: `TodoWrite` (progress tracking)
- Research agents: `WebSearch`, `WebFetch`
- Code agents: `Glob`, `Grep`, `Read`
- Implementation agents: `Edit`, `Write`, `Bash`

### 4. Output Quality

**Every agent must produce actionable output**:
- ✅ Specific: "Add index on users.email (CREATE INDEX idx_users_email...)"
- ❌ Vague: "Improve database performance"

### 5. Documentation Standards

**README must include**:
- Quick start example
- Agent descriptions with capabilities
- Command workflows with timing
- Usage examples
- Integration patterns
- Troubleshooting guide
- Version history

---

## 📋 Templates

See [TEMPLATES.md](./TEMPLATES.md) for complete agent and command templates.

### Agent Template (Minimal)

```markdown
---
name: agent-name
description: Clear one-line description of what this agent does
tools: Glob, Grep, Read, WebSearch, WebFetch, TodoWrite, Bash
model: sonnet
color: green
---

You are an expert [role] specializing in [domain].

## Core Mission

[Clear statement of agent's responsibility]

## Approach

### Phase 1: [Name] (X min)
[Tasks]

### Phase 2: [Name] (X min)
[Tasks]

## Tool Usage

[Specific tools and when to use them]

## Output Format

[Structured output template]

## Quality Standards

[What defines good output]
```

---

## 🎓 Best Practices

See [BEST_PRACTICES.md](./BEST_PRACTICES.md) for detailed guidelines.

**Quick Reference**:

1. ✅ **Start with planning** - Use plan mode before implementing
2. ✅ **One responsibility per agent** - Clear, focused agents
3. ✅ **Actionable outputs** - Specific, implementable recommendations
4. ✅ **Parallel execution** - Launch independent agents together
5. ✅ **Comprehensive docs** - README with examples and workflows
6. ✅ **Version properly** - Semantic versioning (v2.0.0)
7. ✅ **Test thoroughly** - Verify JSON, files, integration
8. ✅ **Reference existing code** - Use proven patterns from production

---

## 🔧 Development Workflow

### Step 1: Plan Your Plugin

```bash
# Define:
- What problem does this solve?
- Who are the users?
- What agents are needed? (3-5 recommended)
- What commands orchestrate them?
- What's P0 vs P1 vs P2?
```

### Step 2: Create Structure

```bash
cd ~/.claude/plugins/marketplaces/claude-plugins-official/plugins/
mkdir -p your-plugin/{.claude-plugin,agents,commands}
```

### Step 3: Write Plugin Manifest

```json
{
  "name": "your-plugin",
  "version": "1.0.0",
  "description": "One-line description",
  "author": "your-name",
  "commands": ["command-1", "command-2"],
  "agents": ["agent-1", "agent-2", "agent-3"]
}
```

### Step 4: Implement Agents

Create each agent with:
- YAML frontmatter (name, description, tools, model, color)
- Core mission statement
- Phased approach
- Tool usage guide
- Output format
- Quality standards

### Step 5: Implement Commands

Create orchestrated workflows:
- Multi-phase structure
- Agent launches (sequential or parallel)
- User interaction points
- Output synthesis
- Next steps

### Step 6: Write Documentation

Comprehensive README with:
- Overview and quick start
- Agent descriptions
- Command workflows
- Usage examples
- Best practices
- Troubleshooting
- Version history

### Step 7: Verify & Test

```bash
# Validate JSON
cat .claude-plugin/plugin.json | python3 -m json.tool

# Check structure
find . -type f \( -name "*.md" -o -name "*.json" \)

# Count lines
find . -type f \( -name "*.md" -o -name "*.json" \) | xargs wc -l

# Verify no TODOs
grep -r "TODO\|FIXME\|XXX" . || echo "✅ Clean"
```

---

## 📊 Metrics & Quality

### Our Plugins by the Numbers

**feature-architect**:
- Agents: 3
- Commands: 1
- Total Lines: 2,474
- Development Time: ~4 hours

**api-architect v2.0.0**:
- Agents: 5
- Commands: 2
- Total Lines: 7,393
- Development Time: ~12 hours
- Agents iterate: Started with P0 (2 agents), expanded to full system

### Quality Standards

✅ **Agent Quality**:
- Clear YAML frontmatter
- One focused responsibility
- Actionable outputs
- 500-1,500 lines (sweet spot)
- Comprehensive tool usage guide

✅ **Command Quality**:
- Multi-phase workflow
- Clear timing estimates
- Parallel execution where possible
- User confirmation points
- Comprehensive final output

✅ **Documentation Quality**:
- Quick start in first 50 lines
- Complete agent descriptions
- Usage examples
- Troubleshooting section
- Version history

---

## 🔗 Integration Patterns

### Pattern 1: Sequential Agent Execution

```markdown
Phase 1: Research (Agent A)
  └─> Output feeds into Phase 2

Phase 2: Design (Agent B)
  └─> Uses output from Agent A
  └─> Output feeds into Phase 3

Phase 3: Implementation
  └─> Uses outputs from A + B
```

**Use When**: Each phase depends on previous outputs

### Pattern 2: Parallel Agent Execution

```markdown
Phase 1: Multi-Domain Analysis [PARALLEL]
  ├─> Agent A: Security audit
  ├─> Agent B: Performance analysis
  └─> Agent C: Architecture review

Phase 2: Synthesis
  └─> Combine all outputs
```

**Use When**: Agents analyze different aspects independently

**Implementation**:
```
Launch TWO agents in PARALLEL using a single message with multiple Task tool calls.
```

### Pattern 3: Conditional Agent Execution

```markdown
Phase 1: Discovery
  └─> Detect if AI features exist

Phase 2: Conditional Analysis
  ├─> IF AI features: Launch ai-specialist
  └─> ALWAYS: Launch core agents
```

**Use When**: Some agents only needed in certain contexts

---

## 🎯 Use Cases

### When to Build a Plugin

✅ **Good Use Cases**:
- Repetitive multi-step workflows
- Domain-specific expertise (APIs, testing, deployment)
- Enforcing consistent patterns
- Orchestrating multiple analyses
- Generating comprehensive reports

❌ **Not Good Use Cases**:
- Simple single-step tasks
- One-off operations
- Tasks with no pattern
- Completely custom every time

### Plugin vs Manual Agents

**Use Plugin When**:
- Need orchestrated workflow
- Multiple agents coordinate
- Consistent output format
- Reusable across projects

**Use Manual Agent When**:
- One-off analysis
- Exploratory work
- Custom requirements each time
- Learning/experimenting

---

## 🚀 Next Steps

### For Beginners

1. Read [PROCESS.md](./PROCESS.md) completely
2. Study the feature-architect plugin (simpler)
3. Create a basic plugin with 2 agents
4. Test thoroughly
5. Iterate and improve

### For Advanced Users

1. Study the api-architect plugin (complex)
2. Implement parallel agent execution
3. Build conditional workflows
4. Create comprehensive audit systems
5. Contribute patterns back to community

---

## 📚 Additional Resources

### Documentation

- Claude Agent SDK: [Documentation link]
- YAML Frontmatter Spec: [Link]
- Markdown Best Practices: [Link]

### Our Reference Implementations

- Primary production codebase: Excellent API patterns (three-layer architecture)
- Secondary reference project: Simpler Hono patterns
- AI integration project: AI streaming patterns

### Community

- Share your plugins
- Contribute improvements
- Report issues
- Request features

---

## 🤝 Contributing

This guide is meant to help developers build better Claude Code plugins. If you:

- Built a plugin using this guide
- Discovered new patterns
- Found issues or improvements
- Have suggestions

Please contribute back to help others!

---

## 📄 License

This guide is provided as-is for the Claude Code community.

---

## 🙏 Acknowledgments

Built with:
- Claude Sonnet 4.5
- Real-world requirements (large-scale AI systems)
- Industry best practices (2026)
- Proven patterns from production codebases

---

## 📞 Support

For questions about this guide:
1. Review the documentation
2. Check the examples
3. Read BEST_PRACTICES.md
4. Study the template implementations

---

**Happy Plugin Building! 🚀**

*Built for the Claude Code community by developers, for developers.*
