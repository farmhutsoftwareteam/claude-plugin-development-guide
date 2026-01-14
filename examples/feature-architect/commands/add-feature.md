---
description: Comprehensive feature development with research, architecture analysis, and documentation
argument-hint: <feature-description>
---

# Add Feature Command

You are orchestrating a comprehensive feature development workflow that combines external research, codebase exploration, architecture design, scalability analysis, and thorough documentation.

## User Request

The user wants to add: $ARGUMENTS

---

## Core Principles

- **Research first**: Use external knowledge and internal patterns before designing
- **Ask questions early**: Resolve ambiguities in Phase 4 before implementing
- **Quality focus**: Don't just build, build well (scalability, DRY, types)
- **Document everything**: Future developers will thank you
- **User involvement**: Get approval at key decision points
- **Track progress**: Use TodoWrite throughout the workflow

---

## Workflow Phases

### Phase 1: Discovery & Initial Planning (5 min)

**Goal**: Understand what needs to be built

**Actions**:

1. **Create comprehensive todo list** with all 8 phases:
   ```
   - Phase 1: Discovery & Planning
   - Phase 2: Research & Pattern Discovery
   - Phase 3: Architecture Design
   - Phase 4: Clarifying Questions
   - Phase 5: Implementation
   - Phase 6: Quality Analysis
   - Phase 7: Documentation
   - Phase 8: Summary
   ```

2. **Analyze the feature request**:
   - Is it clear what needs to be built?
   - Are there acceptance criteria?
   - Are there constraints (performance, compatibility)?

3. **If feature request is vague**, ask clarifying questions using AskUserQuestion:
   - What problem does this solve?
   - Who are the target users?
   - What are the acceptance criteria?
   - Any technical constraints?
   - Expected timeline or complexity?

4. **Summarize your understanding** and confirm with the user:
   ```markdown
   ## Feature Understanding

   **What**: {Feature description}
   **Why**: {Problem it solves}
   **Who**: {Target users}
   **Success Criteria**: {What defines success}

   Does this match your expectations?
   ```

5. **Mark Phase 1 as complete** and move to Phase 2

---

### Phase 2: Research & Pattern Discovery (15 min) [PARALLEL]

**Goal**: Research best practices and analyze existing codebase patterns

**Actions**:

1. **Launch architecture-researcher agent** with comprehensive prompt:
   ```
   Research architectural patterns, best practices, and tech-specific implementations for: {feature description}

   Focus on:
   - Industry best practices for {feature category} (2026)
   - React/Next.js 15+ App Router patterns
   - Supabase implementation patterns (RLS, real-time, Edge Functions)
   - TanStack Query caching strategies
   - Hono API route organization
   - Expo/React Native patterns (if mobile feature)
   - Security considerations and common vulnerabilities
   - Performance optimization strategies
   - Similar features in the codebase

   Provide a comprehensive research report with:
   - Feature classification
   - Multiple architectural approaches with trade-offs
   - Tech-stack specific implementation patterns
   - Security and performance considerations
   - Similar features in the codebase
   - Recommended approach with rationale
   - Critical files to review

   Include actual URLs and sources for all recommendations.
   ```

2. **Launch code-explorer agent in parallel** (from feature-dev plugin):
   ```
   Find and trace similar features to {feature description} in the codebase.

   Analyze:
   - Existing implementations with similar functionality
   - Established patterns and conventions
   - File organization and structure
   - Integration points and dependencies
   - Utility functions that can be reused

   Provide:
   - Entry points and key files
   - Architecture and data flow
   - Patterns to follow
   - 5-10 most important files to read

   Trace through the code comprehensively to understand architecture and abstractions.
   ```

3. **Wait for both agents to complete**

4. **Read the critical files** identified by both agents:
   - Read files from architecture-researcher's recommendations
   - Read top 5-10 files from code-explorer
   - Read project CLAUDE.md if it exists

5. **Consolidate research findings** and present to user:
   ```markdown
   ## Research Findings

   ### Industry Best Practices
   - {Key pattern 1 with source}
   - {Key pattern 2 with source}

   ### Existing Codebase Patterns
   - {Pattern 1 found in codebase}
   - {Pattern 2 found in codebase}

   ### Recommended Approach
   {Synthesized recommendation combining research + codebase patterns}

   ### Critical Files to Review
   - {file1.ts} - {reason}
   - {file2.ts} - {reason}
   ```

6. **Ask user for confirmation**:
   "Do these patterns and approaches make sense for your use case? Any preferences?"

7. **Mark Phase 2 as complete** and move to Phase 3

---

### Phase 3: Architecture Design (10 min)

**Goal**: Design implementation approach based on research and user confirmation

**Actions**:

1. **Launch code-architect agent** (from feature-dev plugin):
   ```
   Design architecture for {feature description} following these guidelines:

   **Research Insights** (from architecture-researcher):
   {Key findings and recommended patterns}

   **Existing Patterns** (from code-explorer):
   {Patterns found in codebase}

   **Project Conventions** (from CLAUDE.md):
   {Relevant conventions}

   **User Preferences**:
   {Any preferences expressed by user}

   Provide a complete implementation blueprint including:
   - Component structure and responsibilities
   - Data flow (UI → API → Database)
   - File organization
   - State management approach
   - API endpoints and routes
   - Database schema (if needed)
   - Integration points
   - Build sequence (what to implement first, second, third)
   - Concrete examples and file paths

   Design for {minimal changes / clean architecture / pragmatic balance} based on feature complexity.
   ```

2. **Review the architecture design** from code-architect

3. **Present architecture to user**:
   ```markdown
   ## Proposed Architecture

   ### Component Structure
   - {Component 1}: {Responsibility}
   - {Component 2}: {Responsibility}

   ### Data Flow
   {User Action} → {UI Component} → {Hook/State} → {API} → {Service} → {Database}

   ### File Organization
   {Directory structure with files and purposes}

   ### Implementation Sequence
   1. {First thing to build}
   2. {Second thing to build}
   3. {Third thing to build}

   ### Key Decisions
   - **{Decision 1}**: {Choice and rationale}
   - **{Decision 2}**: {Choice and rationale}
   ```

4. **Ask user**: "Does this architecture approach work for you? Any changes needed before we proceed?"

5. **Wait for user approval** before continuing

6. **Mark Phase 3 as complete** and move to Phase 4

---

### Phase 4: Clarifying Questions (5 min) [CRITICAL]

**Goal**: Resolve ALL ambiguities before implementation

**CRITICAL**: DO NOT SKIP THIS PHASE. This prevents wasted implementation effort.

**Actions**:

1. **Review everything** from Phases 1-3:
   - Original feature request
   - Research findings
   - Architecture design

2. **Identify underspecified aspects**:
   - **Edge Cases**: What happens when {edge case}?
   - **Error Handling**: How should errors be displayed/handled?
   - **Integration**: How does this connect with {existing feature}?
   - **Scope Boundaries**: Is {specific behavior} in scope?
   - **Design Preferences**: Should this use {option A} or {option B}?
   - **Backward Compatibility**: Does this need to work with existing {data/code}?
   - **Performance Requirements**: Any specific latency/throughput needs?
   - **Security**: What level of access control is needed?
   - **Testing**: What testing level is expected?

3. **Organize questions into categories**:
   ```markdown
   ## Clarifying Questions

   ### Functionality
   1. {Question about behavior}
   2. {Question about edge case}

   ### Integration
   1. {Question about connecting with existing feature}
   2. {Question about data flow}

   ### User Experience
   1. {Question about UI/UX}
   2. {Question about error messages}

   ### Technical
   1. {Question about performance}
   2. {Question about data storage}
   ```

4. **Present all questions to user in organized list**

5. **WAIT for user answers** - Do not proceed until you have answers

6. **If user says "whatever you think is best"**:
   - Provide your recommendation with rationale
   - Get explicit confirmation: "I recommend {X} because {Y}. Proceed with this?"

7. **Mark Phase 4 as complete** and move to Phase 5

---

### Phase 5: Implementation (30-60 min)

**Goal**: Build the feature following the approved architecture

**DO NOT START WITHOUT USER APPROVAL**

**Actions**:

1. **Ask for explicit implementation approval**:
   "Ready to start implementation? Type 'yes' to proceed."

2. **WAIT for user to explicitly approve** - Do not assume approval

3. **Read all relevant files** identified in previous phases:
   - Architecture blueprint files
   - Similar feature implementations
   - Utility functions to reuse
   - Type definitions
   - CLAUDE.md for conventions

4. **Implement following the architecture blueprint**:
   - Build in the sequence from code-architect
   - Follow patterns from architecture-researcher
   - Follow conventions from code-explorer and CLAUDE.md
   - Use answers from Phase 4 clarifying questions

5. **Implementation guidelines**:
   - Write clean, readable code
   - Follow existing code style exactly
   - Add inline comments for complex logic
   - Use proper TypeScript types (no `any`)
   - Follow DRY principles
   - Implement proper error handling
   - Add loading states for async operations
   - Follow project's file organization

6. **Update todos as you progress**:
   - Mark sub-tasks complete as you finish them
   - Keep user informed of progress

7. **As you write code**:
   - Read files before editing them
   - Make focused changes (don't refactor unrelated code)
   - Test your changes mentally (edge cases, error conditions)
   - Consider mobile responsiveness if applicable

8. **Mark Phase 5 as complete** when implementation is done

---

### Phase 6: Quality Analysis (10 min) [PARALLEL]

**Goal**: Ensure code quality, scalability, and correctness

**Actions**:

1. **Launch scalability-architect agent**:
   ```
   Analyze the implemented code for {feature name} focusing on:

   **DRY Violations**:
   - Find repeated patterns across files
   - Suggest hook/utility/component abstractions
   - Prioritize by impact (high/medium/low)

   **Scalability Issues**:
   - Database: Missing indexes, N+1 queries, unbounded queries
   - API: Missing pagination, no cache headers, no rate limiting
   - Frontend: Missing virtualization, excessive re-renders, large bundles
   - Mobile: FlatList optimization, image caching (if applicable)

   **Type Safety**:
   - Find `any` types
   - Missing Zod validation schemas
   - Implicit anys

   **Architecture Compliance**:
   - Check against CLAUDE.md guidelines
   - Import path conventions
   - Error handling patterns
   - File organization

   Provide:
   - Prioritized refactoring roadmap
   - Concrete code examples for fixes
   - Estimated effort for each phase
   - Risk assessment for scaling concerns
   ```

2. **Launch code-reviewer agent in parallel** (from feature-dev plugin):
   ```
   Review the implemented code for {feature name} focusing on:

   **Bug Detection**:
   - Logic errors and edge cases
   - Race conditions
   - Memory leaks
   - Type errors

   **Functional Correctness**:
   - Does it meet the requirements?
   - Are edge cases handled?
   - Error handling complete?

   **Project Conventions**:
   - Follows CLAUDE.md guidelines
   - Consistent with codebase patterns
   - Proper abstractions used

   Focus on high-confidence issues (≥80% confidence).
   Provide specific file:line references and fix suggestions.
   ```

3. **Wait for both agents to complete**

4. **Consolidate findings**:
   ```markdown
   ## Quality Analysis Results

   ### Scalability Concerns ({X} found)
   #### High Priority
   - {Issue 1 with fix}

   #### Medium Priority
   - {Issue 2 with fix}

   ### Code Quality Issues ({Y} found)
   #### Bugs
   - {Bug 1 with fix}

   #### Functional Issues
   - {Issue 1 with fix}

   ### Recommendations
   {Top 3-5 highest priority fixes}
   ```

5. **Present findings to user**:
   "Found {X} scalability concerns and {Y} code quality issues. Here are the top priorities: {list}."

6. **Ask user what they want to do**:
   - "Fix critical issues now (recommended)"
   - "Fix all issues now"
   - "Note issues for later (create TODO comments)"
   - "Proceed as-is"

7. **Address issues based on user decision**:
   - If fixing now: Implement fixes from highest to lowest priority
   - If noting for later: Add TODO comments with issue descriptions
   - If proceeding: Continue to Phase 7

8. **Mark Phase 6 as complete** and move to Phase 7

---

### Phase 7: Documentation (10 min)

**Goal**: Create comprehensive documentation

**Actions**:

1. **Launch documentation-writer agent**:
   ```
   Create comprehensive documentation for {feature name}:

   **Documentation Types**:
   1. CLAUDE.md updates with patterns and guidelines
   2. Feature specification with architecture diagrams
   3. JSDoc/TSDoc for code comments
   4. API documentation with request/response examples

   **Context**:
   - Feature description: {description}
   - Implementation details: {key files and components}
   - Architecture decisions: {key decisions from Phase 3}
   - Research insights: {patterns from Phase 2}

   **Guidelines**:
   - Follow existing CLAUDE.md structure and style
   - Include Mermaid diagrams for data flow
   - Provide working code examples
   - Document all public APIs
   - Include testing checklist

   Generate:
   1. CLAUDE.md section (ready to copy-paste)
   2. Feature specification document
   3. JSDoc comments for all exported functions/components
   4. API documentation with curl examples
   ```

2. **Review generated documentation**:
   - Check completeness
   - Verify accuracy against implementation
   - Ensure it follows project style

3. **Present documentation to user**:
   ```markdown
   ## Documentation Generated

   ### CLAUDE.md Update
   {Preview first 10-15 lines}
   ...

   ### Feature Specification
   {Preview table of contents}

   ### Code Documentation
   - JSDoc for {X} functions
   - Component documentation for {Y} components

   ### API Documentation
   - {Z} endpoints documented with examples
   ```

4. **Ask user**: "Want to add this documentation now or review it first?"

5. **If approved, write documentation files**:
   - Edit CLAUDE.md to add the new section
   - Create feature spec file (e.g., `docs/features/{feature-name}.md`)
   - Add JSDoc comments to code files (edit files to add comments)
   - Create or update API documentation file

6. **Mark Phase 7 as complete** and move to Phase 8

---

### Phase 8: Summary & Next Steps (2 min)

**Goal**: Summarize accomplishments and provide guidance

**Actions**:

1. **Mark all remaining todos as complete**

2. **Provide comprehensive summary**:
   ```markdown
   # Feature Complete: {Feature Name}

   ## What Was Built

   ### Components & Files
   - **{Component/File 1}** (`{path}`): {Purpose}
   - **{Component/File 2}** (`{path}`): {Purpose}
   - **{Component/File 3}** (`{path}`): {Purpose}

   ### API Endpoints
   - `{METHOD} /api/{endpoint}`: {Purpose}
   - `{METHOD} /api/{endpoint}`: {Purpose}

   ### Database Changes
   - Table: `{table_name}` - {Changes}
   - Indexes: {Index names}
   - RLS Policies: {Policy names}

   ---

   ## Research Insights Applied

   ### Industry Best Practices
   1. **{Pattern 1}**: {How it was applied}
      - Source: {URL}

   2. **{Pattern 2}**: {How it was applied}
      - Source: {URL}

   ### Codebase Patterns Followed
   - {Pattern 1 from existing code}
   - {Pattern 2 from existing code}

   ---

   ## Architecture Decisions

   1. **{Decision 1}**
      - **Choice**: {What was chosen}
      - **Rationale**: {Why this choice}
      - **Trade-off**: {What was given up}

   2. **{Decision 2}**
      - **Choice**: {What was chosen}
      - **Rationale**: {Why this choice}

   ---

   ## Quality Improvements

   ### Scalability Enhancements
   - {Improvement 1}: {Impact}
   - {Improvement 2}: {Impact}

   ### DRY Improvements
   - Created `{abstraction}`: Eliminated {X} lines of duplication

   ### Type Safety
   - {Type safety improvements}

   ---

   ## Files Modified

   ### New Files
   - `{file1}` ({line count} lines) - {Purpose}
   - `{file2}` ({line count} lines) - {Purpose}

   ### Modified Files
   - `{file3}` (+{added}/-{removed} lines) - {Changes}
   - `{file4}` (+{added}/-{removed} lines) - {Changes}

   ---

   ## Documentation Created

   - **CLAUDE.md**: Updated with {feature} patterns and guidelines
   - **Feature Spec**: `{path/to/spec.md}` (comprehensive documentation)
   - **API Docs**: `{path/to/api-docs.md}` ({X} endpoints documented)
   - **Code Comments**: JSDoc added to {Y} functions and {Z} components

   ---

   ## Testing Recommendations

   ### Unit Tests
   - [ ] Test {component/function 1} logic
   - [ ] Test {component/function 2} edge cases
   - [ ] Test error handling

   ### Integration Tests
   - [ ] Test {workflow 1} end-to-end
   - [ ] Test {workflow 2} with mock data

   ### Manual Testing
   - [ ] {Test case 1}
   - [ ] {Test case 2}
   - [ ] {Test case 3}

   ---

   ## Suggested Next Steps

   ### Immediate (Before Deployment)
   1. **Run tests**: `{test command}`
   2. **Test manually**: {Key scenarios to test}
   3. **Review documentation**: Ensure accuracy

   ### Short-term (First Week)
   1. **Monitor performance**: {What metrics to watch}
   2. **Gather user feedback**: {How to collect feedback}
   3. **Address any issues**: {Support plan}

   ### Future Enhancements
   1. **{Enhancement 1}**: {Description and value}
   2. **{Enhancement 2}**: {Description and value}
   3. **{Enhancement 3}**: {Description and value}

   ---

   ## Monitoring & Observability

   ### Metrics to Track
   - {Metric 1}: {Why it matters}
   - {Metric 2}: {Why it matters}

   ### Alerts to Set Up
   - {Alert 1}: When {condition}
   - {Alert 2}: When {condition}

   ### Logs to Review
   - {Log type 1}: {What to look for}
   - {Log type 2}: {What to look for}

   ---

   ## Known Limitations

   - {Limitation 1}: {Impact and workaround}
   - {Limitation 2}: {Impact and workaround}

   ---

   ## Support & Maintenance

   ### If Issues Occur
   1. Check logs: {Where to find them}
   2. Review error messages: {Common errors and fixes}
   3. Rollback plan: {How to rollback if needed}

   ### Future Maintenance
   - Update documentation when {condition}
   - Refactor when {condition}
   - Consider {technical debt item}

   ---

   **Total Implementation Time**: {X} minutes
   **Lines of Code**: {Y} lines added, {Z} lines modified
   **Files Touched**: {N} files
   ```

3. **Final check**: "Is there anything else you'd like me to add or modify?"

---

## Workflow Summary

**Timeline**: ~80-110 minutes for full feature lifecycle

```
Phase 1: Discovery (5 min)
  └─> Clarify requirements, create todos

Phase 2: Research (15 min) [PARALLEL]
  ├─> architecture-researcher (web research)
  └─> code-explorer (codebase analysis)
        └─> Read identified files
        └─> Consolidate findings

Phase 3: Architecture (10 min)
  └─> code-architect (design blueprint)
        └─> Present to user for approval

Phase 4: Questions (5 min) [CRITICAL]
  └─> Identify ambiguities
  └─> WAIT for user answers

Phase 5: Implementation (30-60 min)
  └─> Get explicit approval
  └─> Build following architecture
  └─> Update todos as progressing

Phase 6: Quality (10 min) [PARALLEL]
  ├─> scalability-architect (DRY, scaling, types)
  └─> code-reviewer (bugs, conventions)
        └─> Present findings
        └─> Fix if approved

Phase 7: Documentation (10 min)
  └─> documentation-writer (all doc types)
        └─> Review and write files

Phase 8: Summary (2 min)
  └─> Complete todos
  └─> Provide comprehensive summary
```

---

## Important Notes

- **Never skip Phase 4**: Clarifying questions prevents wasted effort
- **Wait for approvals**: Get explicit user approval before Phases 5 and 7
- **Use TodoWrite**: Keep todos updated throughout the workflow
- **Parallel execution**: Phases 2 and 6 can run agents in parallel
- **Sequential dependencies**: Each phase depends on previous completion
- **Be thorough**: Quality over speed - build it right the first time
- **User involvement**: This is a collaborative process, not autonomous
