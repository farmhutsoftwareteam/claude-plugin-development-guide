# Feature Architect Plugin

**Version**: 1.0.0
**Author**: munyamakosa

Comprehensive feature development plugin that combines external research, architecture design, scalability analysis, and thorough documentation to help you build production-ready features.

---

## Overview

The Feature Architect plugin enhances the standard feature development workflow by adding:
- **Architecture Research**: Web-based research of industry best practices and tech-specific patterns
- **Scalability Analysis**: Deep analysis of DRY violations, scaling concerns, and type safety
- **Comprehensive Documentation**: CLAUDE.md updates, feature specs, JSDoc, and API docs

### What Makes This Different?

| Feature | feature-dev Plugin | feature-architect Plugin |
|---------|-------------------|-------------------------|
| Codebase exploration | ✅ | ✅ |
| Architecture design | ✅ | ✅ |
| Code review | ✅ | ✅ |
| **Web research** | ❌ | ✅ |
| **Scalability analysis** | ❌ | ✅ |
| **DRY violation detection** | ❌ | ✅ |
| **Type safety analysis** | ❌ | ✅ |
| **Comprehensive documentation** | ❌ | ✅ |

---

## Quick Start

```bash
/add-feature Add user authentication with email and Google OAuth
```

That's it! The plugin will guide you through an 8-phase process to build a production-ready feature.

---

## Agents

The plugin includes three specialized agents that can be used individually or through the orchestrated workflow:

### 1. Architecture Researcher (🔵 Blue)

**Purpose**: Research industry best practices and technology-specific implementation patterns from the web.

**Capabilities**:
- Searches for 2026 best practices using WebSearch
- Retrieves full documentation pages with WebFetch
- Analyzes similar features in your codebase
- Synthesizes recommendations with sources
- Identifies security and performance considerations

**Use Manually**:
```
Launch architecture-researcher to research real-time chat patterns for React with Supabase
```

**Output**: Comprehensive research report with:
- Feature classification
- Multiple architectural approaches with trade-offs
- Tech-stack specific patterns (React/Next.js/Supabase/TanStack Query)
- Security considerations
- Performance strategies
- Recommended approach with rationale

---

### 2. Scalability Architect (🟣 Purple)

**Purpose**: Analyze code for maintainability, scalability, and architectural compliance.

**Capabilities**:
- Finds DRY violations and suggests abstractions (hooks, utilities, components)
- Identifies scalability issues (missing indexes, N+1 queries, unbounded queries)
- Detects type safety gaps (any types, missing validation)
- Verifies architecture compliance with CLAUDE.md
- Provides prioritized refactoring roadmap

**Use Manually**:
```
Launch scalability-architect to analyze the user dashboard feature for scaling concerns
```

**Output**: Detailed analysis report with:
- DRY violations with suggested abstractions
- Database, API, and frontend scalability concerns
- Type safety issues with fixes
- Architecture compliance check
- Prioritized refactoring roadmap with effort estimates

---

### 3. Documentation Writer (🔵 Cyan)

**Purpose**: Create all documentation types for a feature.

**Capabilities**:
- Updates CLAUDE.md with patterns and guidelines
- Generates feature specifications with Mermaid diagrams
- Creates JSDoc/TSDoc for code
- Writes API documentation with examples
- Follows existing documentation patterns

**Use Manually**:
```
Launch documentation-writer to document the payment processing feature
```

**Output**: Complete documentation package with:
- CLAUDE.md additions (ready to paste)
- Feature specification with architecture diagrams
- JSDoc templates for functions/components
- API documentation with curl examples

---

## The /add-feature Command

The main command orchestrates all agents through an 8-phase workflow.

### Workflow Overview

```
Phase 1: Discovery (5 min)
  └─> Understand requirements

Phase 2: Research (15 min) [PARALLEL]
  ├─> Web research (architecture-researcher)
  └─> Codebase analysis (code-explorer)

Phase 3: Architecture (10 min)
  └─> Design blueprint (code-architect)

Phase 4: Questions (5 min) [CRITICAL]
  └─> Resolve ambiguities

Phase 5: Implementation (30-60 min)
  └─> Build the feature

Phase 6: Quality (10 min) [PARALLEL]
  ├─> Scalability analysis (scalability-architect)
  └─> Code review (code-reviewer)

Phase 7: Documentation (10 min)
  └─> Create all docs (documentation-writer)

Phase 8: Summary (2 min)
  └─> Comprehensive report
```

**Total Time**: 80-110 minutes for production-ready feature

### Phase Details

#### Phase 1: Discovery
- Creates todo list for tracking
- Clarifies vague requirements
- Confirms understanding with user

#### Phase 2: Research & Pattern Discovery
**Runs in parallel**:
- `architecture-researcher` searches web for best practices
- `code-explorer` (from feature-dev) finds similar features in codebase

**Outputs**:
- Industry patterns with sources
- Existing codebase patterns
- Recommended approach
- Critical files to review

#### Phase 3: Architecture Design
- `code-architect` (from feature-dev) designs implementation
- Combines research insights + codebase patterns
- Presents architecture for user approval

#### Phase 4: Clarifying Questions
**CRITICAL PHASE** - Don't skip!
- Identifies all ambiguities
- Asks specific questions
- Waits for user answers before proceeding

#### Phase 5: Implementation
- Gets explicit user approval
- Reads all relevant files
- Implements following architecture blueprint
- Uses research best practices
- Updates todos as progressing

#### Phase 6: Quality Analysis
**Runs in parallel**:
- `scalability-architect` analyzes DRY, scaling, types, compliance
- `code-reviewer` (from feature-dev) finds bugs and convention issues

**Outputs**:
- Prioritized issues list
- Suggested fixes with code examples
- User decides what to fix now vs later

#### Phase 7: Documentation
- `documentation-writer` creates all documentation types
- CLAUDE.md updates
- Feature specifications
- JSDoc/TSDoc comments
- API documentation

#### Phase 8: Summary
Comprehensive summary including:
- What was built
- Research insights applied
- Architecture decisions made
- Quality improvements
- Files modified
- Documentation created
- Testing recommendations
- Next steps

---

## Usage Examples

### Example 1: Simple CRUD Feature

```bash
/add-feature Add a CRUD API for managing user tags
```

**What happens**:
1. Research: Finds REST API best practices, pagination patterns
2. Explore: Finds similar CRUD endpoints in codebase
3. Design: Creates API route + service + validation architecture
4. Questions: Asks about authorization, filtering, sorting
5. Implement: Builds Hono route with Zod validation
6. Analyze: Checks for pagination, indexes, type safety
7. Document: Creates API docs with curl examples
8. Summary: Reports everything built

**Time**: ~80 minutes

---

### Example 2: Complex Real-time Feature

```bash
/add-feature Add real-time presence tracking showing who's online in a workspace
```

**What happens**:
1. Research: Finds WebSocket/Supabase Realtime patterns, presence libraries
2. Explore: Finds existing real-time subscriptions in codebase
3. Design: Architecture for presence channel + UI indicator + cleanup
4. Questions: Asks about offline timeout, storage requirements, privacy
5. Implement: Builds presence system with Supabase Realtime
6. Analyze: Checks connection pooling, cleanup, memory leaks
7. Document: Creates architecture diagrams, integration guide
8. Summary: Reports implementation with monitoring recommendations

**Time**: ~110 minutes

---

### Example 3: Mobile Feature (Expo)

```bash
/add-feature Add biometric authentication for React Native app
```

**What happens**:
1. Research: Finds expo-local-authentication patterns, iOS/Android differences
2. Explore: Finds existing auth flows in app
3. Design: Integration with Supabase auth + biometric fallback
4. Questions: Asks about enrollment flow, fallback to password
5. Implement: Adds biometric auth with proper error handling
6. Analyze: Checks AsyncStorage usage, keychain security
7. Document: Documents iOS/Android testing, enrollment guide
8. Summary: Reports platform-specific considerations

**Time**: ~90 minutes

---

## Integration with Existing Plugins

### Works With feature-dev Plugin

The feature-architect plugin **complements** the existing `feature-dev` plugin:

**Reuses feature-dev agents**:
- `code-explorer` - For codebase pattern discovery
- `code-architect` - For architecture design
- `code-reviewer` - For code quality review

**Adds new capabilities**:
- `architecture-researcher` - Web research
- `scalability-architect` - Scalability + DRY analysis
- `documentation-writer` - Comprehensive docs

**When to use each**:

| Scenario | Use feature-dev | Use feature-architect |
|----------|----------------|----------------------|
| Standard feature with established patterns | ✅ | Optional |
| Complex feature needing research | ✅ | ✅ (Recommended) |
| Feature requiring documentation | ⚠️ Manual | ✅ Automated |
| Feature with scaling concerns | ⚠️ Manual review | ✅ Automated analysis |
| Quick prototype or fix | ✅ | ❌ Too heavy |

---

## Tech Stack Support

The plugin is optimized for these technologies:

### Frontend
- **React** 18/19 (Server Components, Client Components)
- **Next.js** 14/15+ (App Router, Server Actions)
- **Expo** / React Native (mobile apps)
- **TanStack Query** (server state)
- **Zustand** / Context (client state)
- **shadcn-ui** / Tailwind CSS (styling)

### Backend
- **Hono** (API framework)
- **Next.js API Routes**
- **Express**
- **Zod** (validation)

### Database & Services
- **Supabase** (PostgreSQL + auth + real-time + storage)
- **PostgreSQL** (direct)
- **Edge Functions**

### Type Safety
- **TypeScript** (strict mode)
- **Zod** schemas
- Generated types from Supabase

---

## Best Practices

### 1. Use for Non-Trivial Features

**Good for**:
- Features requiring research (new patterns, unfamiliar tech)
- Complex multi-file features
- Features needing comprehensive documentation
- Features with scaling requirements

**Not ideal for**:
- Simple bug fixes
- One-line changes
- Quick prototypes
- Well-understood patterns

### 2. Don't Skip Phase 4

Phase 4 (Clarifying Questions) is critical:
- Prevents implementation of wrong solution
- Resolves ambiguities upfront
- Saves time by avoiding rework

**Always answer all questions** before proceeding to implementation.

### 3. Review Agent Outputs

The agents provide recommendations, but you decide:
- Review research findings and confirm approach
- Review architecture design before implementation
- Review scalability issues and prioritize fixes
- Review documentation for accuracy

### 4. Fix Critical Issues

In Phase 6, prioritize:
- **Must fix**: Missing indexes, N+1 queries, type safety in critical paths
- **Should fix**: DRY violations with high duplication
- **Nice to have**: Minor optimizations, low-impact refactoring

### 5. Maintain Documentation

Keep documentation updated:
- Update CLAUDE.md when patterns change
- Update feature specs when functionality changes
- Keep API docs in sync with code

---

## Configuration

### Project Setup

For best results, ensure your project has:

1. **CLAUDE.md file** with project conventions
2. **Clear directory structure**
3. **TypeScript** with strict mode
4. **Consistent patterns** across codebase

### Agent Customization

You can customize agents by editing their markdown files:
- `.../agents/architecture-researcher.md` - Modify research approach
- `.../agents/scalability-architect.md` - Adjust analysis criteria
- `.../agents/documentation-writer.md` - Change documentation format

---

## Troubleshooting

### "Agent took too long"

**Cause**: Complex codebase or extensive research

**Solutions**:
- Use more specific feature descriptions
- Reduce scope of research (focus on specific tech)
- Run agents manually instead of full workflow

### "Documentation doesn't match my style"

**Cause**: Agent hasn't learned your documentation patterns

**Solutions**:
- Ensure CLAUDE.md exists with examples
- Provide sample documentation in project
- Edit agent output template in `documentation-writer.md`

### "Too many false positive issues"

**Cause**: Scalability agent being overly cautious

**Solutions**:
- Focus on high-priority issues only
- Adjust confidence thresholds in agent
- Use for complex features only

### "Research isn't finding relevant patterns"

**Cause**: Search queries not specific enough

**Solutions**:
- Provide more specific feature description
- Mention specific technologies (e.g., "with Supabase RLS")
- Run architecture-researcher manually with refined prompt

---

## Performance Tips

### Reduce Workflow Time

**Faster workflow** (~50 minutes):
- Skip manual agent invocations
- Use existing codebase patterns (skip web research)
- Minimal documentation (CLAUDE.md only)

**Full workflow** (~110 minutes):
- Complete research phase
- Comprehensive scalability analysis
- All documentation types

### Parallel Execution

Phases 2 and 6 run agents in parallel:
- **Phase 2**: Web research + codebase exploration (parallel)
- **Phase 6**: Scalability analysis + code review (parallel)

This saves ~10-15 minutes compared to sequential execution.

---

## Examples by Category

### Authentication Features
```bash
/add-feature Add magic link authentication with Supabase
/add-feature Add social login with Google and GitHub OAuth
/add-feature Add role-based access control (RBAC)
```

### Data Features
```bash
/add-feature Add infinite scroll pagination for posts feed
/add-feature Add real-time collaborative editing
/add-feature Add file upload with progress tracking
```

### Payment Features
```bash
/add-feature Add Stripe subscription billing
/add-feature Add one-time payment with receipt generation
/add-feature Add wallet system with transaction history
```

### Mobile Features
```bash
/add-feature Add push notifications with Expo
/add-feature Add offline mode with sync
/add-feature Add camera with image cropping
```

### AI Features
```bash
/add-feature Add AI chat with streaming responses
/add-feature Add document analysis with embeddings
/add-feature Add image generation gallery
```

---

## Comparison: feature-dev vs feature-architect

### Use feature-dev when:
- Feature is straightforward with clear patterns
- No need for external research
- Documentation is optional
- Speed is priority over thoroughness
- You're familiar with the implementation approach

### Use feature-architect when:
- Feature is complex or uses unfamiliar patterns
- Need to research best practices
- Comprehensive documentation required
- Scaling is a concern
- Building foundation for future features
- Want quality assurance (DRY, types, scalability)

### Use both when:
- Start with feature-dev for quick prototyping
- Then run scalability-architect to analyze
- Then run documentation-writer to document

---

## FAQ

**Q: Can I use individual agents without the full workflow?**
A: Yes! All three agents can be invoked manually:
```
Launch architecture-researcher to research {topic}
Launch scalability-architect to analyze {feature}
Launch documentation-writer to document {feature}
```

**Q: How is this different from feature-dev?**
A: It adds web research, scalability analysis, and automated documentation. feature-dev focuses on exploration and implementation. feature-architect adds quality assurance and documentation.

**Q: Do I need to answer all questions in Phase 4?**
A: Yes. The workflow will not proceed without answers. This prevents building the wrong solution.

**Q: Can I skip the documentation phase?**
A: Yes, you can decline when asked in Phase 7. However, future developers (including you) will appreciate the documentation.

**Q: Is this overkill for small features?**
A: Yes. Use regular development or feature-dev for simple features. This plugin is for non-trivial features that need research and documentation.

**Q: Can I customize the workflow?**
A: Yes, edit `commands/add-feature.md` to modify phases or add/remove steps.

**Q: What if the research finds outdated information?**
A: The agent always searches with "2026" to get latest info. If results are outdated, refine the feature description to be more specific.

---

## Version History

### v1.0.0 (2026-01-14)
- Initial release
- Three specialized agents (architecture-researcher, scalability-architect, documentation-writer)
- 8-phase orchestrated workflow
- Integration with feature-dev plugin agents
- Support for React/Next.js/Expo/Supabase/Hono tech stacks

---

## Support

For issues or feature requests, refer to the plugin repository or contact the author.

---

## License

This plugin is provided as-is for use with Claude Code.
