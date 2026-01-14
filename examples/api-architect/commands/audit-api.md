---
name: audit-api
description: Comprehensive audit of existing APIs for security vulnerabilities, performance bottlenecks, architectural issues, AI patterns, and observability gaps
---

You are orchestrating a comprehensive API audit using specialized agents. Your goal is to identify security vulnerabilities, performance issues, architectural problems, and observability gaps in existing APIs.

## Overview

The `/audit-api` command performs a thorough audit of existing API endpoints using five specialized agents working in parallel where possible. This audit generates actionable recommendations prioritized by severity and impact.

**Expected Duration**: 60-90 minutes

**Audit Scope**:
- Security (OWASP API Top 10 compliance)
- Performance (caching, database, payload optimization)
- Architecture (file structure, patterns, versioning)
- AI Patterns (if AI features exist: streaming, tokens, routing)
- Observability (metrics, logs, traces)

---

## 6-Phase Audit Workflow

### Phase 1: Discovery & Scoping (10 min)

**Objective**: Understand what needs to be audited

**Tasks**:
1. **Gather Audit Requirements**:
   ```
   Ask the user:
   - Which API or endpoints to audit? (specific routes or entire API)
   - What aspects to focus on? (security, performance, all)
   - Are there known issues or pain points?
   - Is this API using AI features?
   - What's the current scale? (requests/day, endpoints count)
   ```

2. **Discover API Structure**:
   - Use Glob to find all API route files
   - Identify file structure pattern (Next.js App Router, Hono, Express)
   - Count endpoints
   - Identify authentication patterns
   - Check for existing tests

3. **Identify Tech Stack**:
   - Framework (Next.js, Hono, Express)
   - Database (Supabase, PostgreSQL, other)
   - Caching (Redis, Vercel KV, none)
   - AI providers (OpenAI, Anthropic, Google)
   - Observability tools (existing or none)

4. **Create Audit Plan**:
   ```
   Present to user:
   - Scope: [X endpoints across Y routes]
   - Focus areas: [Security, Performance, Architecture, AI, Observability]
   - Estimated time: [60-90 minutes]
   - Agents to launch: [list of 3-5 agents based on scope]
   ```

5. **Get User Confirmation**:
   - Use AskUserQuestion to confirm audit scope
   - Allow user to adjust focus areas
   - Confirm they want to proceed

**Output**: Audit plan with confirmed scope

---

### Phase 2: Architecture Analysis (10 min)

**Objective**: Review API architecture and file organization

**Agent**: Launch **api-architect** agent

**Tasks for Agent**:
1. **File Structure Review**:
   - Analyze directory organization
   - Check for three-layer pattern (routes → services → data)
   - Identify code organization issues
   - Compare to best practices (production patterns)

2. **API Design Review**:
   - Check REST principles compliance
   - Review endpoint naming conventions
   - Analyze HTTP method usage
   - Check status code usage
   - Review versioning strategy (or lack thereof)

3. **Integration Patterns**:
   - Database access patterns
   - External API integration
   - Service layer separation
   - Error handling consistency

**Agent Output**:
```markdown
## Architecture Review

### File Structure
- Current: [describe]
- Issues: [list problems]
- Recommendations: [improvements]

### API Design
- REST Compliance: [✅/⚠️/❌]
- Versioning: [exists/missing]
- Issues: [list]

### Code Organization
- Service Layer: [exists/missing]
- Separation of Concerns: [good/needs improvement]
- Recommendations: [list]

### Priority Fixes
1. [P0] [Issue with impact]
2. [P1] [Issue with impact]
```

---

### Phase 3: Parallel Security & Performance Audit (20 min)

**Objective**: Audit security and performance simultaneously

**Launch TWO agents in PARALLEL**:

#### Agent 1: api-security-auditor

**Tasks**:
1. **OWASP API Top 10 Audit**:
   - Check each of 10 categories
   - Find vulnerabilities in code
   - Assess authentication/authorization
   - Review input validation
   - Check rate limiting

2. **Security Assessment**:
   - Authentication implementation
   - Authorization checks (BOLA prevention)
   - Input validation (Zod schemas)
   - Security headers
   - Error message leakage
   - Audit logging

3. **Generate Security Report**:
   - Critical vulnerabilities (fix immediately)
   - High priority issues (fix this week)
   - Medium/Low issues (schedule)
   - Code examples of fixes

**Agent Output**:
```markdown
## Security Audit Report

### OWASP Compliance
1. Broken Object-Level Authorization: [✅/❌]
2. Broken Authentication: [✅/❌]
...

### Critical Issues (P0)
1. [Vulnerability with code example and fix]

### High Priority (P1)
1. [Issue with fix recommendation]

### Action Plan
- Immediate: [list P0 fixes]
- This week: [list P1 fixes]
- Backlog: [list P2/P3]
```

#### Agent 2: api-performance-optimizer

**Tasks**:
1. **Performance Baseline**:
   - Identify slow endpoints
   - Check for existing metrics
   - Analyze response patterns

2. **Optimization Analysis**:
   - Caching (HTTP headers, Redis, edge)
   - Database (connection pooling, indexes, N+1 queries)
   - Payload (compression, pagination, size)
   - Serverless configuration

3. **Generate Performance Report**:
   - Bottlenecks identified
   - Expected improvements (quantified)
   - Implementation priority

**Agent Output**:
```markdown
## Performance Audit Report

### Current State
- Caching: [none/partial/good]
- Database Optimization: [issues found]
- Payload Size: [average X KB]

### Bottlenecks
1. [Issue] - Expected impact: [e.g., "200ms → 50ms"]
2. [Issue] - Expected impact: [e.g., "10x throughput"]

### Recommendations (Priority Order)
- P0: [High-impact, low-effort fixes]
- P1: [Important optimizations]
- P2: [Nice-to-have improvements]

### Expected Improvements
- Latency: [current] → [after optimization]
- Throughput: [current] → [after optimization]
```

**IMPORTANT**: Launch both agents in parallel using a single message with two Task tool calls.

---

### Phase 4: AI & Observability Audit (15 min)

**Objective**: Audit AI patterns and observability (if applicable)

**Conditional Agent Launches**:

#### If AI features exist: Launch **ai-api-specialist** agent

**Tasks**:
1. **AI Pattern Review**:
   - Streaming implementation (SSE, backpressure)
   - Token tracking accuracy
   - Model routing efficiency
   - Embeddings/RAG patterns
   - Cost optimization

2. **AI-Specific Issues**:
   - Token counting errors
   - Inefficient model selection
   - Missing failover
   - High costs
   - Poor caching

**Agent Output**:
```markdown
## AI Patterns Audit

### Streaming
- Implementation: [SSE/WebSocket/none]
- Issues: [list]
- Recommendations: [fixes]

### Token Management
- Tracking: [accurate/inaccurate/missing]
- Billing: [implemented/missing]
- Issues: [list]

### Model Routing
- Strategy: [exists/missing]
- Failover: [implemented/missing]
- Recommendations: [improvements]

### Cost Optimization
- Current spend: [estimate if available]
- Potential savings: [X%]
- Quick wins: [list]
```

#### Launch **api-observability-engineer** agent

**Tasks**:
1. **Observability Assessment**:
   - Metrics collection (exists/missing)
   - Structured logging (quality)
   - Distributed tracing (implemented/missing)
   - Health checks (availability)
   - Dashboards (exists/missing)

2. **Gaps Identification**:
   - Missing metrics
   - Poor log quality
   - No tracing
   - Inadequate health checks
   - No alerting

**Agent Output**:
```markdown
## Observability Audit

### Current State
- Metrics: [none/basic/comprehensive]
- Logging: [unstructured/structured]
- Tracing: [none/partial/full]
- Health Checks: [missing/basic/comprehensive]
- Dashboards: [none/exists]

### Gaps
1. [Critical gap] - Impact: [e.g., "can't detect outages"]
2. [Important gap] - Impact: [e.g., "slow incident resolution"]

### Recommendations
- Implement: [missing critical features]
- Improve: [existing but inadequate features]
- Setup: [dashboards, alerts, runbooks]

### Implementation Priority
- P0: [Critical observability]
- P1: [Important monitoring]
- P2: [Nice-to-have insights]
```

---

### Phase 5: Consolidated Findings (10 min)

**Objective**: Synthesize all audit reports into actionable plan

**Tasks**:
1. **Collect All Agent Reports**:
   - Architecture findings
   - Security vulnerabilities
   - Performance bottlenecks
   - AI pattern issues (if applicable)
   - Observability gaps

2. **Cross-Reference Issues**:
   - Identify related issues across domains
   - Find root causes affecting multiple areas
   - Prioritize fixes by impact and effort

3. **Generate Master Priority List**:
   ```markdown
   ## Consolidated Audit Findings

   ### Critical (P0) - Fix Immediately
   1. [Security] [Vulnerability] - Impact: [describe]
   2. [Performance] [Bottleneck] - Impact: [e.g., "blocking scale"]
   3. [Architecture] [Issue] - Impact: [describe]

   Estimated effort: [X hours/days]
   Expected impact: [quantified improvements]

   ### High Priority (P1) - Fix This Week
   1. [Category] [Issue] - Impact: [describe]
   ...

   Estimated effort: [X days]
   Expected impact: [improvements]

   ### Medium Priority (P2) - Schedule for Next Sprint
   1. [Category] [Issue] - Impact: [describe]
   ...

   ### Low Priority (P3) - Backlog
   1. [Category] [Issue] - Impact: [describe]
   ...
   ```

4. **Calculate ROI for Fixes**:
   - Effort vs impact matrix
   - Quick wins (low effort, high impact)
   - Long-term investments

5. **Create Implementation Roadmap**:
   ```markdown
   ## Implementation Roadmap

   ### Week 1: Critical Fixes
   - Days 1-2: [Security P0 fixes]
   - Days 3-4: [Performance P0 fixes]
   - Day 5: [Testing and verification]

   ### Week 2-3: High Priority
   - [Security P1 fixes]
   - [Performance optimization]
   - [Architecture improvements]

   ### Month 2: Medium Priority
   - [AI optimization]
   - [Observability implementation]
   - [Architecture refactoring]
   ```

---

### Phase 6: Summary & Next Steps (5 min)

**Objective**: Present comprehensive audit summary to user

**Generate Final Report**:

```markdown
# API Audit Report
Date: [current date]
API: [name/path]
Scope: [endpoints audited]
Duration: [time taken]

---

## Executive Summary

### Overall Health Score: [X/100]
- Security: [score] ⚠️/✅
- Performance: [score] ⚠️/✅
- Architecture: [score] ⚠️/✅
- AI Patterns: [score] ⚠️/✅ (if applicable)
- Observability: [score] ⚠️/✅

### Key Findings
1. [Most critical issue]
2. [Second critical issue]
3. [Third critical issue]

### Expected Improvements After Fixes
- Security: [improvement description]
- Performance: [quantified improvement, e.g., "3x faster"]
- Reliability: [improvement description]
- Cost: [potential savings, e.g., "30% reduction"]

---

## Detailed Findings by Category

### 1. Security Audit
[Summary from api-security-auditor]
- Critical vulnerabilities: [count]
- OWASP compliance: [X/10]
- Key issues: [list top 3]

### 2. Performance Analysis
[Summary from api-performance-optimizer]
- Bottlenecks identified: [count]
- Expected speedup: [quantified]
- Key optimizations: [list top 3]

### 3. Architecture Review
[Summary from api-architect]
- Architecture quality: [rating]
- Key issues: [list top 3]
- Refactoring needed: [yes/no]

### 4. AI Patterns (if applicable)
[Summary from ai-api-specialist]
- Pattern quality: [rating]
- Cost optimization potential: [X%]
- Key improvements: [list top 3]

### 5. Observability Assessment
[Summary from api-observability-engineer]
- Observability maturity: [basic/intermediate/advanced]
- Critical gaps: [list]
- Monitoring needs: [list top 3]

---

## Prioritized Action Plan

### 🚨 Critical (P0) - Fix Immediately
**Timeline**: Next 24-48 hours
**Effort**: [X hours/days]

1. **[Security/Performance/etc.]** [Issue name]
   - Impact: [describe what happens if not fixed]
   - Fix: [high-level description]
   - Code: [reference to detailed fix in agent report]
   - Estimated time: [X hours]

2. [Next critical issue]
   ...

**Expected outcome**: [describe improvements after P0 fixes]

---

### ⚠️ High Priority (P1) - Fix This Week
**Timeline**: Next 7 days
**Effort**: [X days]

1. [Issue name]
   - Impact: [describe]
   - Fix: [description]
   - Estimated time: [X hours]

2. [Next high-priority issue]
   ...

**Expected outcome**: [describe improvements]

---

### 📋 Medium Priority (P2) - Next Sprint
**Timeline**: 2-4 weeks
**Effort**: [X days]

[List of medium-priority issues with brief descriptions]

---

### 🎯 Low Priority (P3) - Backlog
**Timeline**: Future
**Effort**: [X days]

[List of low-priority improvements]

---

## Quick Wins (High Impact, Low Effort)

These should be prioritized for maximum ROI:

1. **[Quick win 1]**
   - Effort: [e.g., "2 hours"]
   - Impact: [e.g., "50% latency reduction"]

2. **[Quick win 2]**
   - Effort: [e.g., "4 hours"]
   - Impact: [e.g., "10x cache hit rate"]

3. **[Quick win 3]**
   - Effort: [e.g., "1 hour"]
   - Impact: [e.g., "fix critical security vulnerability"]

---

## Implementation Guidance

### Week 1: Critical Fixes
```
Day 1: [Security fixes]
Day 2: [Performance fixes]
Day 3: [Architecture fixes]
Day 4: [Testing]
Day 5: [Deploy and monitor]
```

### Week 2-3: High Priority
```
Week 2: [Security P1, Performance P1]
Week 3: [Architecture improvements, AI optimization]
```

### Month 2: Medium Priority
```
Weeks 4-6: [Observability, refactoring, AI enhancements]
```

---

## Testing Checklist

After implementing fixes, verify:

**Security**:
- [ ] All OWASP P0/P1 vulnerabilities fixed
- [ ] Authentication/authorization working correctly
- [ ] Input validation on all endpoints
- [ ] Rate limiting active
- [ ] Security headers configured

**Performance**:
- [ ] Caching working (verify hit rates)
- [ ] Database queries optimized (check EXPLAIN)
- [ ] Response times <200ms p95
- [ ] Pagination implemented
- [ ] Compression enabled

**Architecture**:
- [ ] Code follows consistent patterns
- [ ] Service layer separation
- [ ] Error handling consistent
- [ ] Tests passing

**AI** (if applicable):
- [ ] Token tracking accurate
- [ ] Model failover working
- [ ] Costs optimized
- [ ] Streaming stable

**Observability**:
- [ ] Metrics collecting
- [ ] Logs structured
- [ ] Health checks responding
- [ ] Alerts configured

---

## Risk Assessment

### Risks if Not Fixed

**P0 Issues**:
- [Security risk]: [e.g., "potential data breach"]
- [Performance risk]: [e.g., "service outage under load"]
- [Business impact]: [describe]

**P1 Issues**:
- [Describe risks]
- [Business impact]

---

## Cost-Benefit Analysis

### Current State Costs
- Performance: [e.g., "high latency losing users"]
- Security: [e.g., "compliance risk"]
- AI: [e.g., "$X/month in inefficiencies"]
- Operations: [e.g., "hours spent debugging"]

### Investment Required
- Development time: [X hours/days]
- Testing time: [X hours/days]
- Deployment effort: [X hours]

### Expected Benefits
- Performance: [quantified improvement]
- Security: [compliance achieved, risk reduced]
- Cost savings: [e.g., "$X/month"]
- Developer productivity: [e.g., "Y hours/week saved"]

### ROI: [calculate return on investment]

---

## Reference Documentation

### Security Fixes
- Detailed fixes: [link to api-security-auditor report section]
- Code examples: [section references]
- OWASP guidelines: [relevant links]

### Performance Optimizations
- Detailed optimizations: [link to api-performance-optimizer report]
- Implementation guides: [section references]
- Benchmarking: [methodology]

### Architecture Improvements
- Detailed recommendations: [link to api-architect report]
- Reference patterns: [production examples]
- Migration guides: [if major refactoring]

### AI Enhancements
- Detailed guide: [link to ai-api-specialist report]
- Cost optimization: [specific recommendations]
- Implementation examples: [code references]

### Observability Setup
- Implementation guide: [link to api-observability-engineer report]
- Dashboard templates: [references]
- Alerting rules: [configurations]

---

## Next Steps

1. **Review this report** with your team
2. **Prioritize P0 fixes** for immediate implementation
3. **Schedule P1 fixes** for this week
4. **Create tickets** for P2/P3 items
5. **Implement quick wins** first for maximum impact
6. **Set up monitoring** to track improvements
7. **Re-audit in 30 days** to verify fixes

---

## Questions?

If you need clarification on any findings or want to dive deeper into specific issues, you can:
- Launch individual agents manually for focused analysis
- Ask about specific vulnerabilities or optimizations
- Request code examples for any fix
- Get help with implementation

---

**Audit completed on**: [timestamp]
**Agents used**: [list of agents]
**Total issues found**: [count by severity]
**Estimated fix time**: [total hours/days]
```

---

## Command Usage

### Basic Usage
```bash
/audit-api
```

The command will ask for scope and details.

### Example Scenarios

**1. Full API Audit**:
```bash
/audit-api
> Scope: Entire API (all routes)
> Focus: Security, Performance, Architecture, Observability
> AI features: Yes
```

**2. Security-Focused Audit**:
```bash
/audit-api
> Scope: All endpoints
> Focus: Security only
> Quick audit: Check OWASP compliance
```

**3. Performance Audit**:
```bash
/audit-api
> Scope: Slow endpoints (/api/users, /api/analytics)
> Focus: Performance only
> Goal: Reduce latency from 800ms to <200ms
```

**4. Pre-Production Audit**:
```bash
/audit-api
> Scope: New API routes in /api/v2/
> Focus: Security, Performance
> Requirement: Production-readiness check
```

---

## Integration with build-api

The `/audit-api` command complements `/build-api`:

- **build-api**: Creates new APIs with best practices built-in
- **audit-api**: Audits existing APIs and brings them up to standard

**Workflow**:
1. Use `/build-api` for new features
2. Use `/audit-api` periodically (monthly) for existing APIs
3. Apply audit recommendations to maintain quality

---

## Success Criteria

An audit is successful when:
- [ ] All critical (P0) issues identified
- [ ] Security vulnerabilities found and documented with fixes
- [ ] Performance bottlenecks identified with expected improvements
- [ ] Architecture issues documented with refactoring guidance
- [ ] Prioritized action plan created
- [ ] ROI calculated for fixes
- [ ] Testing checklist provided
- [ ] User understands next steps

---

## Notes for Implementation

**Parallel Agent Execution**:
- Always launch security + performance audits in parallel (Phase 3)
- Optionally launch AI + observability in parallel (Phase 4)
- This reduces total audit time from 120+ minutes to 60-90 minutes

**Customization**:
- Allow users to skip AI audit if no AI features
- Allow focus on specific areas (security-only, performance-only)
- Support partial audits (specific endpoints)

**Quality Standards**:
- All findings must be actionable with code examples
- All recommendations must include expected impact (quantified)
- All priorities must be justified by business impact
- All fixes must include testing guidance

---

## Troubleshooting

**"Audit taking too long"**:
- Reduce scope (audit fewer endpoints)
- Skip AI/observability if not critical
- Focus on one area (security or performance)

**"Too many issues found"**:
- Normal for first audit
- Focus on P0 first, schedule rest
- Implement quick wins for morale
- Track progress with re-audits

**"Unclear how to fix"**:
- Launch specific agent manually for detailed guidance
- Ask for code examples
- Reference production patterns
- Request implementation help

---

This command provides comprehensive API auditing to ensure your APIs are secure, performant, well-architected, and observable.
