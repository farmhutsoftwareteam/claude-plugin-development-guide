# API Architect Plugin

**Version**: 2.0.0
**Author**: munyamakosa

World-class API architecture plugin for building and auditing production-ready APIs for large-scale AI systems with Next.js. Focused on enterprise-grade patterns, OWASP security compliance, and scalability from day one.

---

## Overview

The API Architect plugin helps you build APIs that handle 100k+ requests/day with proper security, architecture, and best practices. Designed specifically for Next.js + Hono + Supabase stack with AI-specific patterns.

**What Makes This Different?**

| Feature | Standard Development | api-architect Plugin |
|---------|---------------------|---------------------|
| Architecture design | Ad-hoc | ✅ Systematic (REST, versioning, 3-layer) |
| Security compliance | Manual checklist | ✅ OWASP API Top 10 automated audit |
| File structure | Varies by developer | ✅ Consistent (proven production patterns) |
| Best practices | Depends on knowledge | ✅ 2026 industry standards built-in |
| AI patterns | Custom implementation | ✅ Streaming, tokens, routing built-in |
| Observability | Afterthought | ✅ Metrics, logs, traces from start |
| Performance | Trial and error | ✅ Caching, pooling, optimization strategies |

---

## Quick Start

```bash
/build-api User management API with authentication and admin roles
```

That's it! The plugin will guide you through a 7-phase process to build a production-ready API.

---

## Agents

The plugin includes specialized agents for different aspects of API development:

### 1. API Architect (Green 🟢)

**Purpose**: Design world-class API architecture

**Capabilities**:
- REST architecture design with resource-based URIs
- API versioning strategies (URI path, header-based, hybrid)
- File structure following proven production patterns
- Three-layer architecture (routes → services → data)
- Hono + Next.js optimization
- Authentication/authorization design
- Response format standards
- Error handling strategies

**Use Manually**:
```
Launch api-architect to design architecture for payment processing API
```

**Output**: Complete architecture blueprint with:
- API pattern (REST)
- File structure
- Endpoint design
- Authentication strategy
- Error handling
- Implementation roadmap

---

### 2. API Security Auditor (Red 🔴)

**Purpose**: Ensure OWASP API Security Top 10 compliance

**Capabilities**:
- **OWASP API Top 10 (2023) auditing**:
  1. Broken Object-Level Authorization
  2. Broken Authentication
  3. Broken Object Property-Level Authorization
  4. Unrestricted Resource Consumption
  5. Broken Function-Level Authorization
  6. Unrestricted Access to Sensitive Business Flows
  7. Server-Side Request Forgery (SSRF)
  8. Security Misconfiguration
  9. Improper Inventory Management
  10. Unsafe Consumption of APIs

- Authentication/Authorization review (JWT, OAuth, RBAC)
- Input validation audit (Zod, SQL injection prevention)
- Rate limiting strategy (token bucket, points-based)
- Security headers (CORS, CSP, HSTS)
- Audit logging requirements

**Use Manually**:
```
Launch api-security-auditor to audit the user management API for security vulnerabilities
```

**Output**: Comprehensive security audit report with:
- OWASP compliance checklist (✅/❌/⚠️ for each)
- Critical/High/Medium/Low priority issues
- Code examples of vulnerabilities
- Fix recommendations with code
- Prioritized action plan
- Security testing checklist

---

### 3. API Performance Optimizer (Yellow 🟡)

**Purpose**: Optimize API performance for 100k+ requests/day

**Capabilities**:
- Caching strategies (HTTP, edge, application)
- Database optimization (connection pooling, indexes, N+1 detection)
- Payload optimization (compression, pagination, field selection)
- Serverless optimization (code splitting, cold starts)
- Load testing and benchmarking

**Use Manually**:
```
Launch api-performance-optimizer to optimize the user management API for 100k+ requests/day
```

**Output**: Performance optimization report with:
- Current bottlenecks identified
- Caching strategy recommendations
- Database optimization plan (indexes, pooling)
- Expected performance improvements (quantified)
- Implementation priority (P0/P1/P2)

---

### 4. AI API Specialist (Purple 🟣)

**Purpose**: Implement AI-specific API patterns

**Capabilities**:
- Streaming responses (SSE, backpressure handling)
- Token management and billing
- Model routing and failover
- Embeddings and RAG patterns
- AI-specific rate limiting

**Use Manually**:
```
Launch ai-api-specialist to implement streaming and token tracking for the AI chat API
```

**Output**: AI API implementation guide with:
- Streaming setup (SSE, connection management)
- Token tracking and billing system
- Model routing architecture
- Embeddings/RAG implementation
- Cost optimization strategies
- Code examples for all patterns

---

### 5. API Observability Engineer (Cyan 🔵)

**Purpose**: Implement comprehensive observability

**Capabilities**:
- OpenTelemetry instrumentation
- Metrics (Golden Signals: Latency, Traffic, Errors, Saturation)
- Structured logging (JSON)
- Distributed tracing
- Monitoring dashboards and alerting

**Use Manually**:
```
Launch api-observability-engineer to implement comprehensive monitoring for the API
```

**Output**: Observability implementation guide with:
- OpenTelemetry setup code
- Structured logging examples
- Metrics instrumentation
- Distributed tracing configuration
- Dashboard templates (Grafana, New Relic, etc.)
- Alert definitions and runbooks

---

## Commands

### `/build-api` - Build New API

Build a production-ready API from scratch with comprehensive architecture, security, and documentation.

**7-Phase Workflow** (~60-90 minutes):

```
Phase 1: Requirements (10 min)
  └─> Understand what needs to be built

Phase 2: Architecture Design (15 min)
  └─> api-architect agent designs structure

Phase 3: Security Design (15 min)
  └─> api-security-auditor plans security

Phase 4: Clarifying Questions (5 min) [CRITICAL]
  └─> Resolve all ambiguities

Phase 5: Implementation (30-60 min)
  └─> Build following architecture + security

Phase 6: Testing & Documentation (15 min)
  └─> Generate tests, OpenAPI spec, deployment guide

Phase 7: Summary (5 min)
  └─> Comprehensive report of what was built
```

**Example Usage**:

```bash
# Simple REST API
/build-api CRUD API for blog posts with authentication

# Admin API
/build-api Admin dashboard API with user management and analytics

# AI API (requires P1 ai-api-specialist)
/build-api AI chat API with streaming responses and token billing
```

**What You Get**:
- Complete file structure following proven production patterns
- Three-layer architecture (routes → services → data)
- OWASP API Security Top 10 compliant
- Zod validation on all inputs
- JWT authentication with Supabase
- Rate limiting configured
- OpenAPI specification
- Unit and integration tests
- Deployment guide

---

### `/audit-api` - Audit Existing API

Audit existing APIs for security vulnerabilities, architectural issues, performance bottlenecks, AI patterns, and observability gaps.

**6-Phase Workflow** (~60-90 minutes):

```
Phase 1: Discovery (10 min)
  └─> Understand what to audit

Phase 2: Architecture Analysis (10 min)
  └─> api-architect reviews file structure and patterns

Phase 3: Security & Performance Audit (20 min) [PARALLEL]
  └─> api-security-auditor + api-performance-optimizer

Phase 4: AI & Observability Audit (15 min)
  └─> ai-api-specialist + api-observability-engineer (if applicable)

Phase 5: Consolidated Findings (10 min)
  └─> Master priority list with ROI analysis

Phase 6: Summary (5 min)
  └─> Comprehensive audit report with action plan
```

**What You Get**:
- OWASP security compliance audit
- Performance optimization recommendations
- Architecture review
- AI patterns assessment (if applicable)
- Observability gaps analysis
- Prioritized action plan (P0/P1/P2/P3)
- Cost-benefit analysis
- Implementation roadmap

---

## Usage Examples

### Example 1: Simple REST API

```bash
/build-api User authentication API with email/password and JWT tokens
```

**What Happens**:
1. **Architecture**: REST with `/api/v1/auth/` endpoints
2. **Security**: JWT with RS256, 15-min expiry, rate limiting on login (5/15min)
3. **Implementation**:
   - POST `/api/v1/auth/register`
   - POST `/api/v1/auth/login`
   - POST `/api/v1/auth/logout`
   - POST `/api/v1/auth/refresh`
4. **Tests**: Unit tests for auth service, integration tests for endpoints
5. **Docs**: OpenAPI spec with examples

**Time**: ~60 minutes

---

### Example 2: Admin Dashboard API

```bash
/build-api Admin API with user management, analytics, and system settings
```

**What Happens**:
1. **Architecture**: REST with `/api/v1/admin/` namespace
2. **Security**:
   - Three-tier auth (requireAuth, requireAdmin, requireSuperAdmin)
   - Admin-level authorization on all endpoints
   - Audit logging for all admin actions
3. **Implementation**:
   - Users: GET, POST, PUT, DELETE `/api/v1/admin/users`
   - Analytics: GET `/api/v1/admin/analytics`
   - Settings: GET, PUT `/api/v1/admin/settings`
4. **Tests**: Authorization tests for each tier

**Time**: ~90 minutes

---

### Example 3: Manual Agent Usage

```bash
# Design architecture first
Launch api-architect to design API for multi-tenant SaaS platform

# Then audit security
Launch api-security-auditor to review the proposed architecture for security issues
```

**Use Case**: When you want to design and review architecture before implementing.

---

## Integration with Existing Plugins

### Works With feature-architect Plugin

**feature-architect**: General feature development (UI + backend)
**api-architect**: API-specific (backend only, security-first)

**When to use each**:
- Use **feature-architect** for: Full-stack features (UI + API)
- Use **api-architect** for: Backend APIs, microservices, API-only services

**Use Together**:
```bash
# First, build the API
/build-api User authentication API with JWT

# Then, build the frontend that uses it
/add-feature Login page with form validation and error handling
```

---

## Tech Stack Support

Optimized for:

### Backend
- **Next.js** 14/15+ (App Router with route handlers)
- **Hono** (recommended for API-only, 1.5ms overhead)
- **Express** (if migrating from existing)

### Database
- **Supabase** (PostgreSQL + Auth + Real-time)
- **PostgreSQL** (direct)

### Validation
- **Zod** (input validation)
- **TypeScript** (type safety)

### Authentication
- **Supabase Auth** (JWT, OAuth)
- **JWT** (RS256/ES256 algorithms)

### Deployment
- **Vercel** (serverless Next.js)
- **Railway** / **Fly.io** (Node.js hosting)

---

## Reference Architecture

All patterns based on **proven production implementations**:

**File Structure**:
```
api/
├── index.ts                     # Hono app entry
├── v1/                          # Version 1 routes
│   ├── users/index.ts
│   ├── posts/index.ts
│   └── {resources}/
├── _lib/                        # Shared (underscore prevents Vercel split)
│   ├── middleware/
│   │   ├── auth.ts              # requireAuth, requireAdmin
│   │   ├── rateLimit.ts
│   │   └── validation.ts
│   ├── services/
│   │   ├── user.service.ts      # Business logic
│   │   └── {resource}.service.ts
│   ├── validators/
│   │   ├── user.validator.ts    # Zod schemas
│   │   └── {resource}.validator.ts
│   ├── database.ts              # Supabase client
│   ├── errors.ts                # Custom errors
│   └── types/api.types.ts
└── health/index.ts              # Health check
```

**Three-Layer Pattern**:
1. **Routes**: Thin controllers (validate, auth, call service)
2. **Services**: Business logic (pure functions, testable)
3. **Data**: Database operations (Supabase, type-safe)

---

## World-Class Patterns Implemented

From 2026 industry research:

### 1. REST Principles
- Resource-based URIs (nouns, not verbs)
- HTTP methods semantically (GET, POST, PUT, DELETE)
- Proper status codes (200, 201, 400, 401, 403, 404, 429, 500)

### 2. Versioning
- URI path: `/api/v1/` (recommended)
- Deprecation policy: 12-month notice
- Backwards compatibility within version

### 3. OWASP Security Top 10
- Object-level authorization (ownership checks)
- Strong authentication (JWT with RS256)
- Resource consumption limits (pagination, rate limiting)
- SSRF prevention (URL validation)
- Security headers (CORS, CSP, HSTS)

### 4. Rate Limiting
- Token bucket algorithm
- Per-user and per-IP limits
- Points-based for AI APIs
- Headers: X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Reset

### 5. Error Handling
- Custom error classes with codes
- Generic messages in production
- Detailed errors in development
- Consistent format: `{ success: false, error, message }`

---

## Best Practices

### 1. Always Start with Architecture

Don't jump straight to code. Use api-architect to design first:
```
Launch api-architect to design {feature} API
```

Then implement following the blueprint.

### 2. Security First

Run api-security-auditor before going to production:
```
Launch api-security-auditor to audit {feature} API
```

Fix all **Critical** and **High** issues immediately.

### 3. Follow Production Patterns

Proven production API patterns:
- Three-layer architecture
- Service layer separation
- Comprehensive Zod validation
- Three-tier authorization

The plugin enforces these patterns automatically.

### 4. Test Before Deploy

Generated tests include:
- Unit tests for services
- Integration tests for endpoints
- Auth flow tests
- Error scenario tests

Run: `npm test` before deploying.

### 5. Use CLAUDE.md

If your project has CLAUDE.md, the agents will:
- Read it for conventions
- Follow established patterns
- Maintain consistency

---

## Troubleshooting

### "Agent took too long"

**Cause**: Complex API or large codebase

**Solution**:
- Break into smaller APIs
- Use manual agent invocation
- Simplify feature description

### "Security audit found many issues"

**Cause**: Expected on first audit

**Solution**:
- Fix **Critical** issues first (P0: 24-48 hours)
- Then **High** priority (P1: 1 week)
- Schedule **Medium/Low** for later

### "File structure doesn't match my project"

**Cause**: Different conventions than expected

**Solution**:
- Update your CLAUDE.md with your patterns
- Agents will adapt to your conventions
- Or adopt recommended production patterns

---

## What's Included

### ✅ Core Agents (Architecture & Security)
- [x] **api-architect**: Architecture design, REST patterns, file structure
- [x] **api-security-auditor**: OWASP API Top 10 compliance, security auditing

### ✅ Performance & AI Agents
- [x] **api-performance-optimizer**: Caching, database optimization, payload tuning
- [x] **ai-api-specialist**: Streaming, token management, model routing, RAG

### ✅ Observability Agent
- [x] **api-observability-engineer**: OpenTelemetry, metrics, logging, tracing

### ✅ Commands
- [x] **build-api**: Complete API build workflow (7 phases)
- [x] **audit-api**: Comprehensive API audit workflow (6 phases)

### ✅ Documentation
- [x] Comprehensive README with examples
- [x] Best practices and patterns
- [x] Troubleshooting guide
- [x] Integration examples

---

## Success Metrics

Your APIs will:
- ✅ Handle 100k+ requests/day
- ✅ Pass OWASP API Security Top 10
- ✅ Follow REST principles
- ✅ Have <200ms p95 latency
- ✅ Scale horizontally (stateless)
- ✅ Have 100% endpoint documentation (OpenAPI)
- ✅ Have comprehensive tests

---

## Examples by Use Case

### Authentication/Authorization
```bash
/build-api JWT authentication with refresh tokens and password reset
/build-api OAuth integration with Google and GitHub
/build-api Role-based access control with user/admin/super-admin
```

### CRUD APIs
```bash
/build-api Blog post management with categories and tags
/build-api User profile API with avatar upload
/build-api Product catalog with search and filtering
```

### Admin APIs
```bash
/build-api Admin dashboard with user management and analytics
/build-api System settings API with audit logging
/build-api Content moderation API with approval workflows
```

### AI APIs
```bash
/build-api AI chat API with streaming and token tracking
/build-api Document analysis API with embeddings and search
/build-api Image generation API with model routing
```

---

## FAQ

**Q: Can I use individual agents without the full workflow?**
A: Yes! Launch any agent manually:
```
Launch api-architect to design {feature}
Launch api-security-auditor to audit {feature}
```

**Q: Does this work with Express instead of Hono?**
A: Yes, but Hono is recommended (10x faster, better TypeScript support). Agents adapt to your framework.

**Q: Do I need Supabase?**
A: No, but recommended. Agents work with any PostgreSQL or database. Supabase provides Auth, RLS, and Real-time out of the box.

**Q: How is this different from feature-architect?**
A:
- **feature-architect**: General features (UI + backend)
- **api-architect**: API-specific (security-first, OWASP compliance)

Use api-architect for backend APIs, feature-architect for full-stack features.

**Q: Can I customize the file structure?**
A: Yes, update your CLAUDE.md with your conventions. Agents will follow it.

**Q: What if I don't have established patterns?**
A: The agents have built-in best practices. They'll create production-ready structure for you (which is recommended).

---

## Version History

### v2.0.0 (2026-01-14) - Complete Release
- ✅ api-architect agent (architecture design)
- ✅ api-security-auditor agent (OWASP compliance)
- ✅ api-performance-optimizer agent (caching, database, payload optimization)
- ✅ ai-api-specialist agent (streaming, tokens, model routing, RAG)
- ✅ api-observability-engineer agent (OpenTelemetry, metrics, logging)
- ✅ build-api command (7-phase workflow)
- ✅ audit-api command (6-phase audit workflow)
- ✅ Comprehensive README with examples
- ✅ Freyt365-v2 patterns integration
- ✅ All P0/P1/P2 agents complete

### v1.0.0 (2026-01-14) - Initial P0 Release
- ✅ api-architect agent
- ✅ api-security-auditor agent
- ✅ build-api command
- ✅ Basic documentation

### Future Enhancements (v3.0.0)
- [ ] Load testing agent with k6/Artillery integration
- [ ] Multi-region deployment guide
- [ ] GraphQL support
- [ ] SDK generation (TypeScript/Python clients)
- [ ] Contract testing (Pact)

---

## License

This plugin is provided as-is for use with Claude Code.

---

## Support

For issues or questions:
1. Review this README
2. Check your project's patterns for reference
3. Use manual agent invocation to debug
4. Refer to OWASP API Security Top 10 documentation

---

**Built for large-scale AI systems. Optimized for Next.js + Hono + Supabase.**
