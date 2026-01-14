---
description: Build world-class APIs with architecture design, security audit, and comprehensive implementation
argument-hint: <api-description>
---

# Build API Command

You are orchestrating a comprehensive API development workflow that designs, secures, optimizes, and documents production-ready APIs for large-scale systems.

## User Request

The user wants to build: $ARGUMENTS

---

## Core Principles

- **Security First**: OWASP compliance from day one
- **Architecture First**: Design before implementation
- **Reference Patterns**: Use user's best API implementation as gold standard
- **User Approval**: Get confirmation at key decision points
- **Track Progress**: Use TodoWrite throughout

---

## Workflow Phases

### Phase 1: API Requirements (10 min)

**Goal**: Understand what needs to be built

**Actions**:

1. **Create comprehensive todo list**:
   ```
   - Phase 1: Requirements
   - Phase 2: Architecture Design
   - Phase 3: Security Design
   - Phase 4: Clarifying Questions
   - Phase 5: Implementation
   - Phase 6: Testing & Documentation
   - Phase 7: Summary
   ```

2. **Analyze the API request**:
   - What resources? (users, posts, payments, AI models)
   - What operations? (CRUD, search, real-time, batch)
   - Who are consumers? (web, mobile, third-party)
   - What scale? (requests/day, data volume)
   - Authentication needs? (public, authenticated, admin)
   - AI features? (streaming, tokens, embeddings)

3. **If request is vague**, ask clarifying questions:
   ```markdown
   ## API Requirements Questions

   ### Resources & Operations
   - What resources will this API expose?
   - What operations are needed? (Create, Read, Update, Delete, Search, Batch)

   ### Consumers & Scale
   - Who will consume this API? (Web app, mobile app, third-party services)
   - Expected scale? (requests per day, concurrent users)

   ### Authentication
   - Public, authenticated, or admin-only?
   - OAuth needed for third-party integrations?

   ### Special Requirements
   - Real-time updates needed? (WebSockets, SSE)
   - File uploads?
   - AI features? (Streaming, token management, embeddings)
   - Integration with external services?
   ```

4. **Summarize understanding**:
   ```markdown
   ## API Understanding

   **Purpose**: {What this API does}
   **Resources**: {Main entities}
   **Operations**: {CRUD, search, etc.}
   **Consumers**: {Who uses it}
   **Scale**: {Expected load}
   **Authentication**: {Public/authenticated/admin}
   **Special Features**: {AI, real-time, etc.}

   Does this match your expectations?
   ```

5. **Mark Phase 1 complete** and proceed to Phase 2

---

### Phase 2: Architecture Design (15 min)

**Goal**: Design world-class API architecture

**Actions**:

1. **Launch api-architect agent**:
   ```
   Design API architecture for: {feature description from Phase 1}

   Requirements:
   - Resources: {list from Phase 1}
   - Operations: {operations from Phase 1}
   - Authentication: {auth requirements}
   - Scale: {expected requests/day}
   - Framework: {Hono on Next.js recommended}
   - Reference: production patterns

   Provide:
   - API architecture pattern (REST with versioning)
   - File structure (following production patterns)
   - Three-layer architecture (routes → services → data)
   - URI design
   - Versioning strategy (recommend /api/v1/)
   - Authentication/authorization design
   - Response format standards
   - Error handling strategy
   - Complete architecture blueprint

   Follow existing patterns from the user's production codebases.
   ```

2. **Review architecture design** from agent

3. **Present architecture to user**:
   ```markdown
   ## Proposed API Architecture

   ### API Pattern
   - REST with resource-based URIs
   - Versioning: `/api/v1/...` (URI path)
   - Framework: Hono on Next.js
   - Three-layer architecture

   ### File Structure
   {Show proposed directory structure}

   ### Key Endpoints
   {List main endpoints with methods}

   ### Authentication
   {Auth strategy: JWT via Supabase}

   ### Decisions Made
   1. **{Decision 1}**: {Choice and rationale}
   2. **{Decision 2}**: {Choice and rationale}

   Does this architecture work for you? Any changes needed?
   ```

4. **Wait for user approval** before proceeding

5. **Mark Phase 2 complete**

---

### Phase 3: Security Design (15 min)

**Goal**: Design comprehensive security

**Actions**:

1. **Launch api-security-auditor agent** in design mode:
   ```
   Design security for API: {feature name}

   Architecture: {Summary from Phase 2}

   Focus on:
   - Authentication system (JWT with Supabase)
   - Authorization levels (public, authenticated, owner, admin)
   - Input validation strategy (Zod schemas)
   - Rate limiting strategy (token bucket, per-user limits)
   - Security headers (CORS, CSP, HSTS)
   - OWASP API Top 10 compliance plan
   - Audit logging requirements

   Provide:
   - Authentication middleware design
   - Authorization levels and middleware
   - Rate limiting configuration
   - Input validation approach
   - Security headers setup
   - Audit logging strategy

   Ensure OWASP API Security Top 10 compliance.
   ```

2. **Review security design**

3. **Present security strategy**:
   ```markdown
   ## Security Strategy

   ### Authentication
   - Method: JWT via Supabase Auth
   - Token expiry: 15 minutes (access), 7 days (refresh)
   - Algorithms: RS256/ES256

   ### Authorization Levels
   - Public: No auth (e.g., GET /api/v1/posts)
   - Authenticated: requireAuth middleware
   - Owner: requireOwner middleware
   - Admin: requireAdmin middleware

   ### Rate Limiting
   - Global: 100 req/min per IP
   - Auth endpoints: 5 attempts per 15 min
   - AI endpoints: Points-based (if applicable)

   ### Input Validation
   - All POST/PUT/PATCH use Zod validation
   - File uploads: 10MB limit, type checking

   ### Security Headers
   - HTTPS enforced
   - CORS: Specific origins only
   - CSP, X-Frame-Options, HSTS configured

   ### Audit Logging
   - Log: Auth attempts, data modifications, admin actions
   - Include: User ID, IP, timestamp, action

   Security measures acceptable?
   ```

4. **Get user confirmation**

5. **Mark Phase 3 complete**

---

### Phase 4: Clarifying Questions (5 min) [CRITICAL]

**Goal**: Resolve ALL ambiguities before implementation

**CRITICAL**: DO NOT SKIP THIS PHASE

**Actions**:

1. **Review everything** from Phases 1-3

2. **Identify underspecified aspects**:
   - Edge cases in business logic
   - Error handling strategies
   - Pagination defaults (page size, max limit)
   - Sorting/filtering options
   - Data validation rules (min/max lengths, formats)
   - Response formats for different scenarios
   - Integration details with external services
   - Database schema design specifics
   - File storage strategy (if uploads)
   - Caching strategy

3. **Present all questions**:
   ```markdown
   ## Clarifying Questions

   ### Business Logic
   1. {Question about core functionality}
   2. {Question about edge case}

   ### Data & Validation
   1. {Question about data constraints}
   2. {Question about validation rules}

   ### Pagination & Limits
   1. Default page size? (Recommend: 20)
   2. Maximum items per page? (Recommend: 100)

   ### Integration
   1. {Question about external API integration}
   2. {Question about database schema}

   ### Error Handling
   1. {Question about error scenarios}
   2. {Question about error messages}
   ```

4. **WAIT for user answers** - Do not proceed without responses

5. **If user says "whatever you think is best"**:
   - Provide recommendation with rationale
   - Get explicit confirmation

6. **Mark Phase 4 complete**

---

### Phase 5: Implementation (30-60 min)

**Goal**: Build the API

**DO NOT START WITHOUT USER APPROVAL**

**Actions**:

1. **Ask for explicit approval**:
   "Ready to start implementation? Type 'yes' to proceed."

2. **WAIT for explicit approval**

3. **Read reference files**:
   - Read existing API files for patterns
   - Read project CLAUDE.md if exists
   - Read existing API implementations

4. **Implement following architecture**:

   **Step 1: Setup** (5 min)
   - Create directory structure
   - Install dependencies if needed
   - Setup environment variables template

   **Step 2: Core Infrastructure** (10 min)
   - `api/index.ts` - Main entry point (Hono app)
   - `api/_lib/database.ts` - Supabase client
   - `api/_lib/errors.ts` - Custom error classes
   - `api/_lib/types/api.types.ts` - TypeScript types

   **Step 3: Middleware** (10 min)
   - `api/_lib/middleware/auth.ts` - Authentication
   - `api/_lib/middleware/rateLimit.ts` - Rate limiting
   - `api/_lib/middleware/validation.ts` - Zod helpers

   **Step 4: Services** (15-25 min)
   - `api/_lib/services/{resource}.service.ts` for each resource
   - Pure business logic
   - Database operations
   - Type-safe functions

   **Step 5: Validators** (10 min)
   - `api/_lib/validators/{resource}.validator.ts` for each resource
   - Zod schemas for create/update operations
   - Reusable validation schemas

   **Step 6: Routes** (10-20 min)
   - `api/v1/{resource}/index.ts` for each resource
   - Thin controllers
   - Call services
   - Return formatted responses

   **Step 7: Health Check** (2 min)
   - `api/health/index.ts` - Health check endpoint

5. **Implementation guidelines**:
   - Follow production three-layer pattern exactly
   - Use Hono framework with TypeScript
   - Implement Zod validation on all POST/PUT/PATCH
   - Add proper error handling with custom errors
   - Use consistent response format: `{ success, data/error }`
   - Add inline comments for complex logic
   - Use proper TypeScript types (no `any`)

6. **Update todos as progressing**

7. **Mark Phase 5 complete**

---

### Phase 6: Testing & Documentation (15 min)

**Goal**: Generate tests and documentation

**Actions**:

1. **Generate OpenAPI Specification** (5 min):
   - Create `openapi.yaml` with all endpoints
   - Include schemas from Zod validators
   - Document authentication requirements
   - Add examples for each endpoint

2. **Create Unit Tests** (5 min):
   - Test service functions (business logic)
   - Mock database operations
   - Test edge cases

   ```typescript
   // Example: services/user.service.test.ts
   import { describe, it, expect, vi } from 'vitest';
   import { createUser } from './user.service';

   describe('createUser', () => {
     it('should create a user with valid data', async () => {
       // Test implementation
     });

     it('should throw error for duplicate email', async () => {
       // Test implementation
     });
   });
   ```

3. **Create Integration Tests** (5 min):
   - Test API endpoints end-to-end
   - Test authentication flows
   - Test error scenarios

   ```typescript
   // Example: api/users.test.ts
   import { describe, it, expect } from 'vitest';
   import app from '../index';

   describe('POST /api/v1/users', () => {
     it('should create user with valid data', async () => {
       const res = await app.request('/api/v1/users', {
         method: 'POST',
         headers: { 'Content-Type': 'application/json' },
         body: JSON.stringify({ email: 'test@example.com', name: 'Test' })
       });

       expect(res.status).toBe(201);
       const data = await res.json();
       expect(data.success).toBe(true);
     });

     it('should return 401 without auth token', async () => {
       // Test implementation
     });
   });
   ```

4. **Create Deployment Guide**:
   ```markdown
   # Deployment Guide

   ## Prerequisites
   - Node.js 18+
   - Supabase project
   - Environment variables configured

   ## Environment Variables
   ```bash
   SUPABASE_URL=
   SUPABASE_ANON_KEY=
   SUPABASE_SERVICE_ROLE_KEY=
   DATABASE_URL=
   JWT_SECRET=
   ```

   ## Deployment Steps
   1. Install dependencies: `npm install`
   2. Run migrations: `npm run migrate`
   3. Build: `npm run build`
   4. Start: `npm start`

   ## Verification
   - Health check: `GET /health`
   - Should return: `{ status: 'healthy' }`
   ```

5. **Mark Phase 6 complete**

---

### Phase 7: Summary (5 min)

**Goal**: Comprehensive summary of what was built

**Actions**:

1. **Mark all todos complete**

2. **Provide comprehensive summary**:
   ```markdown
   # API Complete: {API Name}

   ## What Was Built

   ### Architecture
   - **Pattern**: REST with URI path versioning
   - **Version**: v1
   - **Framework**: Hono on Next.js
   - **Authentication**: JWT via Supabase

   ### Endpoints Implemented

   #### {Resource 1} (`/api/v1/{resource}`)
   - `GET /api/v1/{resource}` - List (paginated)
   - `POST /api/v1/{resource}` - Create
   - `GET /api/v1/{resource}/:id` - Get by ID
   - `PUT /api/v1/{resource}/:id` - Update
   - `DELETE /api/v1/{resource}/:id` - Delete

   #### {Resource 2}
   {Similar listing}

   ### Files Created

   **Core Infrastructure**:
   - `api/index.ts` ({X} lines) - Main entry point
   - `api/_lib/database.ts` ({Y} lines) - Supabase client
   - `api/_lib/errors.ts` ({Z} lines) - Custom errors

   **Middleware** ({N} files):
   - `api/_lib/middleware/auth.ts` - Authentication (3 tiers)
   - `api/_lib/middleware/rateLimit.ts` - Rate limiting
   - `api/_lib/middleware/validation.ts` - Validation helpers

   **Services** ({N} files):
   - `api/_lib/services/{resource}.service.ts` - Business logic
   {List all services}

   **Validators** ({N} files):
   - `api/_lib/validators/{resource}.validator.ts` - Zod schemas
   {List all validators}

   **Routes** ({N} files):
   - `api/v1/{resource}/index.ts` - API endpoints
   {List all routes}

   ---

   ## Architecture Decisions Made

   1. **Versioning Strategy**: URI path (`/api/v1/`)
      - Rationale: Clear, explicit, industry standard
      - Deprecation: 12-month policy

   2. **Authentication**: JWT via Supabase Auth
      - Access token: 15 minutes
      - Refresh token: 7 days with rotation

   3. **Authorization Levels**: Three-tier
      - requireAuth: Any authenticated user
      - requireAdmin: Admin users only
      - requireSuperAdmin: Super admin only

   4. **File Structure**: production pattern
      - Three-layer architecture
      - Service layer for business logic
      - Validators for input validation

   ---

   ## Security Measures Implemented

   ### OWASP API Top 10 Compliance
   - ✅ Object-Level Authorization: Ownership checks on all resources
   - ✅ Authentication: JWT with RS256, 15-min expiry
   - ✅ Property-Level Authorization: Field-level access control
   - ✅ Resource Consumption: Pagination (max 100), rate limiting
   - ✅ Function-Level Authorization: Tiered middleware
   - ✅ Business Flow Protection: State validation
   - ✅ SSRF Prevention: URL validation and whitelisting
   - ✅ Security Configuration: Headers, HTTPS, CORS
   - ✅ API Inventory: OpenAPI spec generated
   - ✅ Safe API Consumption: External response validation

   ### Rate Limiting
   - Global: 100 requests/min per IP
   - Auth endpoints: 5 attempts/15 min
   - Custom limits: {Specific to API}

   ### Input Validation
   - All POST/PUT/PATCH use Zod validation
   - File uploads: 10MB limit, type checking
   - SQL injection prevention: Parameterized queries

   ### Security Headers
   - HTTPS enforced
   - CORS: Specific origins only
   - Content-Security-Policy set
   - X-Frame-Options: DENY
   - Strict-Transport-Security: max-age=31536000

   ---

   ## Testing Coverage

   ### Unit Tests
   - Service functions: {X} tests
   - Coverage: {Y}%

   ### Integration Tests
   - API endpoints: {Z} tests
   - Auth flows tested
   - Error scenarios tested

   ### Manual Testing Checklist
   - [ ] Create resource (POST)
   - [ ] List resources (GET)
   - [ ] Get single resource (GET)
   - [ ] Update resource (PUT)
   - [ ] Delete resource (DELETE)
   - [ ] Test authentication required
   - [ ] Test authorization levels
   - [ ] Test validation errors
   - [ ] Test rate limiting
   - [ ] Test pagination

   ---

   ## Documentation Generated

   - **OpenAPI Spec**: `openapi.yaml` (complete specification)
   - **Deployment Guide**: Step-by-step deployment instructions
   - **Testing Guide**: Unit and integration test examples
   - **Architecture Doc**: Complete architecture blueprint

   ---

   ## Performance Considerations

   - **Database**: Connection pooling configured
   - **Caching**: Cache headers on GET requests
   - **Pagination**: Cursor-based, max 100 items
   - **Payload**: Response compression enabled

   Expected Performance:
   - Latency: <200ms p95
   - Throughput: {X}k requests/day
   - Scalability: Horizontal (stateless design)

   ---

   ## Next Steps

   ### Immediate (Before Deployment)
   1. **Environment Setup**:
      - Configure all environment variables
      - Setup Supabase project
      - Create database tables/migrations

   2. **Testing**:
      - Run unit tests: `npm test`
      - Run integration tests
      - Manual testing with Postman/Insomnia

   3. **Security Review**:
      - Run `npm audit`
      - Review environment variables
      - Verify HTTPS configuration

   ### Short-Term (First Week)
   1. **Monitoring**:
      - Setup error tracking (Sentry)
      - Setup logging (structured JSON)
      - Setup metrics (response times)

   2. **Documentation**:
      - Share OpenAPI spec with frontend team
      - Document any custom behavior
      - Create runbook for common issues

   3. **Performance**:
      - Monitor actual traffic
      - Adjust rate limits if needed
      - Optimize slow queries

   ### Long-Term (First Month)
   1. **Observability**:
      - Add distributed tracing
      - Setup dashboards (Grafana)
      - Define SLIs/SLOs

   2. **Optimization**:
      - Add caching layer (Redis)
      - Optimize database queries
      - Implement CDN for static assets

   3. **Features**:
      - Add missing endpoints
      - Implement requested features
      - Plan v2 API if needed

   ---

   ## Deployment Checklist

   - [ ] All environment variables configured
   - [ ] Database migrations run
   - [ ] Dependencies installed
   - [ ] Tests passing (unit + integration)
   - [ ] Security audit passed
   - [ ] OpenAPI spec generated
   - [ ] Health check endpoint working
   - [ ] Rate limiting configured
   - [ ] CORS configured for production origins
   - [ ] HTTPS enabled
   - [ ] Monitoring/logging setup
   - [ ] Deployment guide followed

   ---

   ## Support & Maintenance

   ### Monitoring
   - Health endpoint: `GET /health`
   - Metrics: Response times, error rates
   - Logs: Structured JSON with context

   ### Common Issues
   1. **Rate limit exceeded**: Wait or increase limits
   2. **Authentication failed**: Check token expiry
   3. **Validation error**: Check request payload format

   ### Updating
   - Minor changes: Continuous deployment
   - Breaking changes: New version (v2)
   - Deprecation: 12-month notice period

   ---

   **API Status**: ✅ Production Ready
   **Total Implementation Time**: {X} minutes
   **Lines of Code**: {Y} lines
   **Files Created**: {Z} files
   **OWASP Compliance**: 10/10
   ```

3. **Final question**: "Is there anything else you'd like me to add or modify?"

---

## Important Notes

- **Phase 4 is critical**: Never skip clarifying questions
- **Get approval**: Wait for explicit confirmation before implementation
- **Follow patterns**: Use production as reference throughout
- **Track progress**: Update todos after each phase
- **Be thorough**: Quality over speed
- **Security first**: OWASP compliance is non-negotiable
