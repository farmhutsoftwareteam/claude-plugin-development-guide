# Best Practices for Claude Plugin Development

Comprehensive guidelines and patterns discovered while building production-grade Claude Code plugins.

**Based on**: 10,803 lines across 2 plugins, 8 agents, 3 commands
**Experience**: Real-world large-scale AI systems

---

## 🎯 Core Principles

### 1. Single Responsibility Principle

**Each agent should do ONE thing exceptionally well.**

✅ **Good Examples**:
```
api-security-auditor → Only handles OWASP security compliance
api-performance-optimizer → Only handles performance optimization
```

❌ **Bad Examples**:
```
api-helper → Does everything (too broad)
feature-maker → Unclear what it does
```

**Why It Matters**:
- Easier to maintain
- Clearer outputs
- Better reusability
- Simpler debugging

---

### 2. Actionable Outputs

**Every agent must produce specific, implementable recommendations.**

✅ **Good Output**:
```
## Database Optimization

**Issue**: Missing index on users.email
**Impact**: Query time 500ms → 50ms (90% faster)
**Fix**:
```sql
CREATE INDEX idx_users_email ON users(email);
```
**Priority**: P0 (blocks scale)
```

❌ **Bad Output**:
```
The database needs optimization.
Consider adding indexes.
Performance could be better.
```

**Why It Matters**:
- Users know exactly what to do
- No ambiguity
- Measurable impact
- Clear priorities

---

### 3. Quantified Recommendations

**Always quantify expected improvements when possible.**

✅ **Good Examples**:
- "Response time: 800ms → 150ms (81% faster)"
- "Throughput: 50 req/s → 500 req/s (10x)"
- "Cost savings: $500/month (30% reduction)"
- "Error rate: 5% → 0.5% (90% reduction)"

❌ **Bad Examples**:
- "Much faster"
- "Better performance"
- "Improved reliability"
- "More efficient"

**Why It Matters**:
- Justifies implementation effort
- Helps prioritize fixes
- Sets clear expectations
- Enables ROI calculation

---

## 📐 Agent Design Patterns

### Pattern 1: Research Agent

**Purpose**: Gather information from web and codebase

**Structure**:
```markdown
Phase 1: Understand Context (5 min)
Phase 2: Web Research (10 min)
Phase 3: Codebase Analysis (10 min)
Phase 4: Synthesize Findings (5 min)
```

**Tools Needed**:
- WebSearch (find best practices)
- WebFetch (read documentation)
- Glob/Grep (analyze existing code)
- Read (study files)
- TodoWrite (track progress)

**Output Format**:
```markdown
## Research Report: [Topic]

### Key Findings
1. [Finding with source]
2. [Finding with source]

### Recommended Approaches
1. [Approach with pros/cons]
2. [Approach with pros/cons]

### Code Examples
[Concrete examples]

### Sources
- [Source 1 with URL]
- [Source 2 with URL]
```

**Example**: `architecture-researcher` agent

---

### Pattern 2: Analysis Agent

**Purpose**: Analyze existing code for issues

**Structure**:
```markdown
Phase 1: Scan Codebase (5 min)
Phase 2: Identify Issues (10 min)
Phase 3: Prioritize Findings (5 min)
Phase 4: Generate Report (5 min)
```

**Tools Needed**:
- Glob (find files)
- Grep (search patterns)
- Read (analyze specific files)
- Bash (run analysis commands)
- TodoWrite (track analysis)

**Output Format**:
```markdown
## Analysis Report: [Domain]

### Issues Found

**Critical (P0)**:
1. [Issue] - Impact: [describe] - Fix: [specific steps]

**High (P1)**:
1. [Issue] - Impact: [describe] - Fix: [specific steps]

**Medium/Low**:
1. [Issue] - Impact: [describe] - Fix: [specific steps]

### Quick Wins
[High-impact, low-effort fixes]

### Implementation Priority
[Ordered list with rationale]
```

**Example**: `scalability-architect`, `api-security-auditor` agents

---

### Pattern 3: Implementation Agent

**Purpose**: Generate code or configuration

**Structure**:
```markdown
Phase 1: Understand Requirements (5 min)
Phase 2: Design Solution (10 min)
Phase 3: Generate Code (15 min)
Phase 4: Create Documentation (5 min)
```

**Tools Needed**:
- Read (understand context)
- Write (create new files)
- Edit (modify existing files)
- Bash (run setup commands)
- TodoWrite (track progress)

**Output Format**:
```markdown
## Implementation Guide: [Feature]

### Files Created
- [file 1 with purpose]
- [file 2 with purpose]

### Files Modified
- [file with changes]

### Setup Steps
1. [Step with command]
2. [Step with command]

### Testing
[How to verify it works]

### Next Steps
[What to do after]
```

**Example**: `documentation-writer` agent

---

### Pattern 4: Audit Agent

**Purpose**: Comprehensive assessment with scoring

**Structure**:
```markdown
Phase 1: Checklist Assessment (10 min)
Phase 2: Detailed Analysis (15 min)
Phase 3: Scoring (5 min)
Phase 4: Recommendations (10 min)
```

**Tools Needed**:
- Grep (find patterns)
- Read (deep analysis)
- WebSearch (compare to standards)
- Bash (run tests)
- TodoWrite (track audit)

**Output Format**:
```markdown
## Audit Report: [Domain]

### Overall Score: X/100

### Checklist Results
- [Item 1]: ✅/❌/⚠️
- [Item 2]: ✅/❌/⚠️

### Findings by Severity
**Critical**: [count]
**High**: [count]
**Medium**: [count]
**Low**: [count]

### Detailed Findings
[Each with issue, impact, fix, priority]

### Action Plan
[Prioritized roadmap]
```

**Example**: `api-security-auditor`, `api-observability-engineer` agents

---

## 🎭 Command Orchestration Patterns

### Pattern 1: Sequential Workflow

**Use When**: Each phase depends on previous outputs

```markdown
Phase 1: Discovery
  └─> Gather requirements

Phase 2: Research (uses Phase 1 output)
  └─> Launch research agent

Phase 3: Design (uses Phase 1 + 2 outputs)
  └─> Launch design agent

Phase 4: Implementation (uses all previous outputs)
  └─> Build the feature

Phase 5: Documentation
  └─> Document what was built
```

**Example**: `/add-feature` command

**Best Practices**:
- Clear input/output contracts between phases
- Store intermediate results
- Allow user review between phases
- Provide phase timing estimates

---

### Pattern 2: Parallel Workflow

**Use When**: Phases are independent

```markdown
Phase 1: Discovery
  └─> Understand scope

Phase 2: Parallel Analysis [LAUNCH IN PARALLEL]
  ├─> Agent A: Security audit
  ├─> Agent B: Performance analysis
  └─> Agent C: Architecture review

Phase 3: Synthesis
  └─> Combine all findings
```

**Example**: `/audit-api` command (Security + Performance in parallel)

**Implementation**:
```markdown
Launch TWO agents in PARALLEL using a single message with multiple Task tool calls.

Example:
[Launch api-security-auditor AND api-performance-optimizer simultaneously]
```

**Best Practices**:
- Ensure agents truly don't depend on each other
- Launch in single message (not sequential messages)
- Collect all outputs before synthesis
- Provide combined progress indicator

---

### Pattern 3: Conditional Workflow

**Use When**: Some agents only needed in certain cases

```markdown
Phase 1: Discovery
  └─> Detect features (AI present? Caching exists?)

Phase 2: Core Analysis [ALWAYS]
  ├─> Agent A: Architecture
  └─> Agent B: Security

Phase 3: Conditional Analysis
  ├─> IF AI features exist: Launch ai-specialist
  ├─> IF high traffic: Launch performance-optimizer
  └─> IF production: Launch observability-engineer

Phase 4: Synthesis
  └─> Combine relevant findings
```

**Example**: `/audit-api` command (AI agent only if AI features exist)

**Best Practices**:
- Clear detection logic
- Explain why agents were/weren't launched
- Graceful handling of missing features
- Don't penalize for features not being present

---

## 📝 Documentation Standards

### README.md Structure

**Required Sections** (in order):

1. **Header** (50 lines):
   - Plugin name, version, author
   - One-line description
   - Overview paragraph
   - Comparison table (vs standard development)

2. **Quick Start** (20 lines):
   - Single command example
   - Expected result
   - Time estimate

3. **Agents** (100-200 lines each):
   - Purpose statement
   - Capabilities list
   - Manual usage example
   - Output description

4. **Commands** (100-150 lines each):
   - Workflow diagram (phases)
   - Timing estimates
   - What you get
   - Usage examples

5. **Usage Examples** (200-300 lines):
   - Simple use case
   - Complex use case
   - Manual agent usage

6. **Integration** (100 lines):
   - Works with (other plugins)
   - Tech stack support
   - Reference architectures

7. **Best Practices** (100 lines):
   - When to use what
   - Common patterns
   - Tips and tricks

8. **Troubleshooting** (100 lines):
   - Common issues
   - Solutions
   - How to get help

9. **What's Included** (50 lines):
   - Checklist of features
   - Current capabilities

10. **Version History** (50 lines):
    - Versions with dates
    - Features per version
    - Future enhancements

**Total**: ~800-1,000 lines for comprehensive README

---

### Agent Documentation

**YAML Frontmatter** (required):
```yaml
---
name: agent-name
description: Clear one-line description (< 150 chars)
tools: Glob, Grep, Read, WebSearch, WebFetch, TodoWrite, Bash
model: sonnet
color: green|red|yellow|purple|cyan
---
```

**Body Structure**:
1. Mission statement (50 lines)
2. Phased approach (200-400 lines)
3. Tool usage guide (100-200 lines)
4. Code examples (300-600 lines)
5. Output format (100-200 lines)
6. Quality standards (50 lines)

**Total**: 800-1,500 lines per agent (sweet spot: 900-1,000)

---

### Command Documentation

**Structure**:
1. Overview (50 lines)
2. Workflow diagram (100 lines)
3. Phase-by-phase details (400-600 lines)
4. Output format (100 lines)
5. Usage examples (100 lines)
6. Notes (50 lines)

**Total**: 700-900 lines per command

---

## 🛠️ Tool Usage Guidelines

### WebSearch

**Use For**:
- Latest best practices (2026)
- Framework documentation
- Industry standards
- Comparison research

**Search Query Patterns**:
```
✅ Good: "Next.js API route performance optimization 2026"
✅ Good: "OWASP API Security Top 10 2023"
❌ Bad: "how to make api"
❌ Bad: "best practices"
```

**Best Practices**:
- Include year (2026)
- Be specific (not vague)
- Include framework/tech names
- Search for official docs first

---

### WebFetch

**Use For**:
- Reading specific documentation
- Fetching referenced articles
- Getting code examples
- Checking current standards

**Best Practices**:
- Verify URL before fetching
- Have clear prompt for extraction
- Handle redirects gracefully
- Cache frequently accessed content

---

### Glob

**Use For**:
- Finding files by pattern
- Discovering file structure
- Locating specific file types

**Pattern Examples**:
```
✅ "**/*.ts" - All TypeScript files
✅ "api/**/*.ts" - TypeScript in api/
✅ "*.config.{js,ts}" - Config files
❌ "*" - Too broad
```

**Best Practices**:
- Use specific patterns
- Limit to relevant directories
- Sort by modification time
- Don't glob binary files

---

### Grep

**Use For**:
- Finding code patterns
- Detecting issues
- Searching for specific usage

**Pattern Examples**:
```
✅ Good: "supabase.from|db.query|prisma." (database queries)
✅ Good: "any\s+=" (any type assignments)
❌ Bad: "function" (too common)
❌ Bad: "TODO" (unless specifically looking for TODOs)
```

**Best Practices**:
- Use regex for flexibility
- Add context with -A/-B/-C
- Filter by file type (-t)
- Use output_mode appropriately

---

### Read

**Use For**:
- Understanding specific files
- Getting implementation details
- Checking existing patterns

**Best Practices**:
- Read whole file when possible
- Use offset/limit for huge files
- Read referenced files for context
- Don't read binary files

---

### TodoWrite

**Use For**:
- Tracking multi-phase work
- Showing progress to user
- Organizing complex tasks

**Best Practices**:
- Create todos at start
- Update frequently
- Mark completed immediately
- One in_progress at a time
- Clear, action-oriented descriptions

---

### Bash

**Use For**:
- Running tests
- Validation (JSON, syntax)
- Git operations
- Installation commands

**DON'T Use For**:
- File reading (use Read)
- File searching (use Glob/Grep)
- File editing (use Edit/Write)

**Best Practices**:
- Quote paths with spaces
- Chain with && for dependencies
- Use parallel for independent commands
- Provide clear descriptions

---

## 🎨 Agent Naming Conventions

### Agent Names

**Pattern**: `[domain]-[role]`

✅ **Good Examples**:
- `api-architect` (domain: api, role: architect)
- `api-security-auditor` (domain: api, role: security-auditor)
- `architecture-researcher` (domain: architecture, role: researcher)

❌ **Bad Examples**:
- `helper` (too vague)
- `api-helper` (what kind of help?)
- `make-api` (sounds like command)

### Command Names

**Pattern**: `[verb]-[noun]`

✅ **Good Examples**:
- `build-api` (verb: build, noun: api)
- `audit-api` (verb: audit, noun: api)
- `add-feature` (verb: add, noun: feature)

❌ **Bad Examples**:
- `api` (missing verb)
- `do-stuff` (too vague)
- `make-it-good` (unclear)

### File Names

**Pattern**: Match agent/command names exactly

```
agents/api-architect.md → name: api-architect
commands/build-api.md → name: build-api
```

---

## 🎯 Quality Standards

### Agent Quality Checklist

- [ ] Has YAML frontmatter (5 fields)
- [ ] Clear mission statement
- [ ] Phased approach (3-7 phases)
- [ ] Specific tool usage guide
- [ ] Code examples for key patterns
- [ ] Structured output format
- [ ] Quality standards defined
- [ ] 800-1,500 lines (complete but focused)

### Command Quality Checklist

- [ ] Multi-phase workflow (5-8 phases)
- [ ] Timing estimates per phase
- [ ] Clear agent launches
- [ ] User confirmation points
- [ ] Parallel execution where applicable
- [ ] Comprehensive final output
- [ ] 700-900 lines

### README Quality Checklist

- [ ] Quick start in first 50 lines
- [ ] All agents described
- [ ] All commands described
- [ ] Usage examples (3+)
- [ ] Best practices section
- [ ] Troubleshooting section
- [ ] Version history
- [ ] 800-1,000 lines

### Plugin Quality Checklist

- [ ] Valid plugin.json
- [ ] All declared files exist
- [ ] No status markers (P0/P1/P2, Coming Soon)
- [ ] Consistent version numbers
- [ ] No TODO/FIXME markers
- [ ] YAML frontmatter valid
- [ ] Comprehensive documentation

---

## ⚠️ Common Pitfalls

### Pitfall 1: Vague Agent Responsibilities

❌ **Problem**:
```
Agent: "api-helper"
Description: "Helps with APIs"
```

✅ **Solution**:
```
Agent: "api-security-auditor"
Description: "Ensure OWASP API Security Top 10 compliance with comprehensive security auditing"
```

---

### Pitfall 2: Missing Quantification

❌ **Problem**:
```
"The API will be faster after optimization."
```

✅ **Solution**:
```
"Expected improvement: Response time 800ms → 150ms (81% faster)"
```

---

### Pitfall 3: Incomplete Output Format

❌ **Problem**:
```
Generate a report about the security issues.
```

✅ **Solution**:
```markdown
## Security Audit Report

### OWASP Compliance
1. Broken Object-Level Authorization: ✅/❌
...

### Critical Issues (P0)
1. [Issue] - Impact: [X] - Fix: [specific code]
...
```

---

### Pitfall 4: Tool Misuse

❌ **Problem**:
```
Use Bash to read files: cat file.txt
```

✅ **Solution**:
```
Use Read tool to read files: Read(file_path="/path/to/file.txt")
```

---

### Pitfall 5: No Progress Tracking

❌ **Problem**:
Agent does complex work without updates.

✅ **Solution**:
```
Use TodoWrite at start:
- Phase 1: Analyze code
- Phase 2: Find issues
- Phase 3: Generate report

Update after each phase.
```

---

### Pitfall 6: Sequential When Parallel

❌ **Problem**:
```
Phase 1: Security audit (20 min)
Phase 2: Performance audit (20 min)
Total: 40 min
```

✅ **Solution**:
```
Phase 1: Security + Performance audit [PARALLEL] (20 min)
Total: 20 min (50% faster)
```

---

### Pitfall 7: Inconsistent Documentation

❌ **Problem**:
- plugin.json says v2.0.0
- README says v1.0.0
- README says "Coming Soon" for implemented features

✅ **Solution**:
- Update all files simultaneously
- Remove status markers when features complete
- Verify consistency before release

---

## 📊 Success Metrics

### How to Know Your Plugin is Good

**User Experience**:
- ✅ User runs one command, gets complete result
- ✅ Output is immediately actionable
- ✅ Clear next steps provided
- ✅ Examples cover main use cases
- ✅ Troubleshooting answers common questions

**Code Quality**:
- ✅ All agents have single responsibility
- ✅ Commands orchestrate efficiently
- ✅ Parallel execution where applicable
- ✅ Error handling comprehensive
- ✅ No hardcoded values

**Documentation Quality**:
- ✅ Quick start works immediately
- ✅ Examples are copy-pasteable
- ✅ All features documented
- ✅ Version history clear
- ✅ Best practices included

**Technical Quality**:
- ✅ JSON validates
- ✅ YAML frontmatter complete
- ✅ File structure correct
- ✅ No broken references
- ✅ Consistent naming

---

## 🚀 Advanced Patterns

### Pattern: Iterative Refinement

**Use Case**: Agent needs to refine output based on analysis

```markdown
Phase 1: Initial Analysis
Phase 2: Deep Dive (on issues found)
Phase 3: Refinement
Phase 4: Final Report
```

### Pattern: User Feedback Loop

**Use Case**: Need user input mid-workflow

```markdown
Phase 1: Generate Options
Phase 2: Ask User to Choose (AskUserQuestion)
Phase 3: Implement Choice
Phase 4: Verify with User
```

### Pattern: Cascading Agents

**Use Case**: Output of Agent A becomes input to Agent B

```markdown
Phase 1: Agent A (Architecture)
  └─> Outputs architecture.json

Phase 2: Agent B (Security)
  └─> Reads architecture.json
  └─> Outputs security-plan.json

Phase 3: Agent C (Implementation)
  └─> Reads both files
  └─> Implements securely
```

---

## 💡 Pro Tips

### Tip 1: Reference Existing Code

Always analyze user's existing codebase for patterns:
```markdown
Phase 1: Read CLAUDE.md for conventions
Phase 2: Find best examples (production codebase)
Phase 3: Follow established patterns
```

### Tip 2: Web Research First

Research before implementing:
```markdown
Phase 1: Research 2026 best practices
Phase 2: Apply to user's context
Phase 3: Generate implementation
```

### Tip 3: Quantify Everything

Turn vague into specific:
- "Faster" → "200ms → 50ms (75% faster)"
- "Better" → "Error rate 5% → 0.5% (90% reduction)"
- "Optimized" → "Cost $500/mo → $350/mo (30% savings)"

### Tip 4: Code Examples Over Theory

Show, don't tell:
```typescript
// ❌ BAD: Vulnerable to BOLA
// ✅ GOOD: Check ownership
const post = await db.posts.findUnique({
  where: { id: postId, userId: user.id }
});
```

### Tip 5: Parallel by Default

If agents don't depend on each other, run parallel:
```
Launch api-security-auditor AND api-performance-optimizer [PARALLEL]
```

---

## 🎓 Learning Path

### Beginner (Week 1)

1. Build simple plugin (2 agents, 1 command)
2. Focus on clear outputs
3. Use sequential workflow only
4. Write basic README

### Intermediate (Week 2-3)

1. Add 3rd agent
2. Implement parallel execution
3. Add conditional logic
4. Comprehensive documentation

### Advanced (Week 4+)

1. Build complex plugin (5+ agents)
2. Multi-command orchestration
3. Conditional agent execution
4. Production-ready quality

---

**Follow these practices to build professional, production-grade Claude Code plugins!**
