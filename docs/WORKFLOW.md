# Development Workflow

**How we work with AI collaboration for Project Chimera**

This document outlines daily routines, decision-making processes, and AI collaboration best practices for solo development with AI assistance.

---

## 🎯 Purpose & Principles

### 1. Document as You Go
- End of day → Update Daily Log in Notion
- Before major decision → Create ADR (Architecture Decision Record)
- After solving tricky bug → Add to Debugging Playbook
- Documentation is part of the feature (not an afterthought)

### 2. AI Collaboration Best Practices
- **Context First**: Always provide context in prompts (file paths, error messages, what you tried)
- **Ask Why**: Document rationale, not just "what"
- **Iterate**: Review AI output, refine, document final decision
- **Archive**: Save significant conversations in Daily Log

### 3. Keep It Current
- Update docs in the same PR as code changes
- Link code files to relevant docs in commit messages
- Review and update docs during weekly review

### 4. Single Source of Truth
- **Notion**: High-level architecture, decisions, process, roadmap
- **Code comments**: Implementation details, edge cases, business logic
- **Tests**: Behavior specifications and expected outcomes
- **Docs (this folder)**: Technical reference, setup guides, API docs

---

## 🗓️ Daily Routine

### Morning (Start of Session)

1. **Review Yesterday's Work**
   ```
   - Check Notion Daily Development Log for last entry
   - Review what was accomplished
   - Note any open blockers
   ```

2. **Check Current Sprint**
   ```
   - Open Notion Product Roadmap
   - Review current sprint tasks
   - Check Features database for active work
   ```

3. **Review Open ADRs**
   ```
   - Check Decision Log for pending decisions
   - Read context and options
   - Make decision if ready
   ```

4. **Plan Today's Work**
   ```
   - Choose 2-3 focused tasks
   - Add planned work to Daily Log (draft)
   - Set up development environment
   ```

### During Work

1. **Before Making Changes**
   ```
   - Check existing patterns in codebase
   - Review related documentation
   - Search Decision Log for similar decisions
   ```

2. **When Making Decisions**
   ```
   - For trivial: Document in code comment
   - For non-trivial: Draft ADR in Notion
   - Include: Context, Options, Chosen approach, Trade-offs
   ```

3. **After Solving Problems**
   ```
   - Note learnings in scratch pad
   - If significant: Add to Debugging Playbook
   - Update tests to prevent regression
   ```

### Evening (End of Session)

1. **Update Daily Log (Notion)**
   ```markdown
   ## Date: YYYY-MM-DD

   ### Work Completed
   - Feature: Implemented JWT authentication
   - Fix: Resolved credit deduction race condition

   ### Decisions Made
   - Used bcrypt for password hashing (see ADR-005)
   - Chose database transactions over optimistic locking

   ### Blockers/Issues
   - InsightFace model download slow (30min)

   ### AI Conversations Summary
   - Discussed transaction isolation levels
   - Explored bcrypt vs argon2 trade-offs

   ### Next Steps
   - Add integration tests for auth flow
   - Document JWT refresh token strategy
   ```

2. **Commit Code**
   ```bash
   # Clear, descriptive commit messages
   git add .
   git commit -m "feat: add JWT authentication with bcrypt password hashing"
   git push
   ```

3. **Update Product Roadmap**
   ```
   - If feature shipped: Mark as "Completed"
   - If progress made: Update status notes
   - If blockers: Add to blocker field
   ```

---

## 🤝 AI Collaboration Tips

### Effective Prompts

**❌ Bad Prompt:**
> "Fix the bug in auth"

**✅ Good Prompt:**
> "The `/auth/login` endpoint returns 500 when password is null. Looking at `apps/api/src/routes/auth.ts:42`, the `bcrypt.compare()` call fails. Should we validate password presence before hashing, or let bcrypt handle it? Consider: (1) Fail fast with 400 Bad Request, or (2) Let bcrypt throw and catch with 500."

### Context Sharing Template

Always include when asking for AI help:

```markdown
## Goal
[What you're trying to achieve]

## Current Behavior
[What's happening now]

## Expected Behavior
[What should happen]

## What I've Tried
1. [Approach 1 - why it didn't work]
2. [Approach 2 - why it didn't work]

## Relevant Code
File: `apps/api/src/routes/auth.ts:42`
```typescript
// Paste relevant code snippet
```

## Error Messages
```
[Full stack trace if applicable]
```

## Environment
- Local dev / Staging / Production
- Docker Compose / Kubernetes
- PostgreSQL 15 / Node 20
```

### Decision Documentation Workflow

**After AI helps with a decision:**

1. **Create ADR in Notion**
   - Title: "Use X over Y for Z"
   - Status: Proposed → Accepted → Implemented

2. **Include Sections:**
   ```markdown
   ## Context
   [What problem are we solving?]

   ## Options Considered
   1. Option A: [Description, Pros, Cons]
   2. Option B: [Description, Pros, Cons]
   3. Option C: [Description, Pros, Cons]

   ## Decision
   [Chosen approach and rationale]

   ## Consequences
   - Positive: [Benefits]
   - Negative: [Trade-offs, Tech debt]
   - Neutral: [Other impacts]

   ## Implementation Notes
   [Code locations, migration steps]
   ```

3. **Link to Code PR**
   - Add ADR link in PR description
   - Reference in commit message
   - Update ADR status when merged

---

## 💻 Code Conventions

### TypeScript Style Guide

**Naming Conventions:**
- Variables/Functions: `camelCase`
- Types/Interfaces: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`
- Files: `kebab-case.ts`
- Folders: `kebab-case/`

**Example:**
```typescript
// Good naming
import type { User, CreateUserInput } from '@kiss-swap/shared'
import { db } from '../db'
import { hashPassword } from '../utils/auth'

const MAX_RETRY_COUNT = 3

export async function createUser(
  email: string,
  password: string
): Promise<User> {
  const passwordHash = await hashPassword(password)
  return db.users.create({
    email,
    passwordHash,
    tier: 'free',
    credits: 2
  })
}
```

### Import Organization

Group imports in this order:
```typescript
// 1. External packages
import { fastify } from 'fastify'
import { z } from 'zod'

// 2. Internal packages (from workspace)
import type { User } from '@kiss-swap/shared'
import { db } from '@kiss-swap/database'

// 3. Relative imports (same app)
import { authPlugin } from '../plugins/auth'
import { validateEmail } from '../utils/validation'

// 4. Type-only imports (separated)
import type { FastifyRequest } from 'fastify'
```

### File Structure

```
apps/api/src/
├── routes/           # API endpoints
│   ├── auth.ts      # POST /auth/login, /auth/signup
│   ├── jobs.ts      # POST /jobs, GET /jobs/:id
│   └── templates.ts # GET /templates
├── services/         # Business logic
│   ├── user-service.ts
│   ├── job-service.ts
│   └── credit-service.ts
├── plugins/          # Fastify plugins
│   ├── auth.ts      # JWT authentication
│   └── rate-limit.ts
├── utils/            # Utilities
│   ├── auth.ts      # bcrypt, JWT helpers
│   └── validation.ts # Zod schemas
└── app.ts            # Fastify app setup
```

---

## 🔀 Git Workflow

### Branch Naming

- `feature/description` - New features
- `fix/description` - Bug fixes
- `docs/description` - Documentation updates
- `refactor/description` - Code refactoring
- `test/description` - Test additions/fixes
- `chore/description` - Build, config, dependencies

**Examples:**
```bash
feature/jwt-authentication
fix/credit-deduction-race-condition
docs/api-endpoint-reference
refactor/user-service-cleanup
test/job-creation-integration
chore/upgrade-drizzle-orm
```

### Commit Message Format

**Format:** `<type>: <description>`

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only
- `refactor`: Code change that neither fixes bug nor adds feature
- `test`: Adding or updating tests
- `chore`: Build process, dependencies, tooling

**Examples:**
```bash
feat: add JWT authentication to API endpoints
fix: prevent race condition in credit deduction
docs: update database schema documentation
refactor: simplify user service error handling
test: add integration tests for job creation flow
chore: upgrade Drizzle ORM to v0.31.8
```

### PR (Pull Request) Process

1. **Create Feature Branch**
   ```bash
   git checkout main
   git pull
   git checkout -b feature/new-feature
   ```

2. **Make Changes**
   - Write code
   - Add/update tests
   - Update documentation
   - Follow code conventions

3. **Before Opening PR**
   ```bash
   # Run tests
   pnpm test

   # Check linting
   pnpm lint

   # Verify build
   pnpm build
   ```

4. **Open PR**
   - Clear title (follows commit message format)
   - Description with:
     - What: What was changed
     - Why: Reason for change
     - How: Implementation approach
     - Testing: How it was tested
     - ADR link (if applicable)

5. **After CI Passes**
   - Review checklist
   - Squash merge to main
   - Delete feature branch

---

## 📊 Weekly Review (Every Friday)

### Checklist

- [ ] **Review Daily Logs**
  - Read all entries from the week
  - Extract key learnings
  - Identify patterns (recurring issues, frequent decisions)

- [ ] **Update Product Roadmap**
  - Mark completed features
  - Update progress percentages
  - Adjust sprint timeline if needed

- [ ] **Close Completed ADRs**
  - Change status from "Proposed" → "Accepted"
  - Mark as "Implemented" when code merged
  - Archive old ADRs

- [ ] **Review Bug Tracker**
  - Close fixed bugs
  - Prioritize open bugs
  - Identify patterns (common failure modes)

- [ ] **Plan Next Week**
  - Review next sprint in roadmap
  - Pick 3-5 focused tasks
  - Identify blockers or dependencies

- [ ] **Archive Sprint**
  - Move completed sprint to archive in Notion
  - Calculate velocity (planned vs completed)
  - Document lessons learned

---

## 🧪 Testing Workflow

### Before Committing

```bash
# Run all tests
pnpm test

# Run specific test file
pnpm test auth.test.ts

# Run with coverage
pnpm test:coverage

# Check coverage meets minimum (80%)
```

### Test Patterns

**Integration tests over unit tests:**
```typescript
// ✅ Good: Test real behavior with real DB
it('should create user and deduct credit atomically', async () => {
  const user = await createUser('test@example.com', 'password123')
  const job = await createJob(user.id, 'template-id')

  const updatedUser = await getUser(user.id)
  expect(updatedUser.credits).toBe(1) // Started with 2
})

// ❌ Less useful: Mock everything
it('should call db.create', async () => {
  const mockDb = { create: jest.fn() }
  await createUser('test@example.com', 'password123')
  expect(mockDb.create).toHaveBeenCalled()
})
```

---

## 🔧 Common Development Tasks

### Database Migrations

```bash
# After changing schema in packages/database/src/schema/
pnpm --filter @kiss-swap/database generate

# Review generated SQL
cat packages/database/migrations/XXXX_migration_name.sql

# Apply migration
pnpm db:migrate

# Open Drizzle Studio to verify
pnpm db:studio
```

### Debugging API Issues

```bash
# Enable debug logging
# Edit apps/api/src/app.ts
const app = fastify({ logger: { level: 'debug' } })

# Watch logs
docker-compose logs -f api

# Test endpoint
curl -X POST http://localhost:3001/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'
```

### Working with Notion

See **AI-ROLES.md** for Notion MCP integration examples.

---

## 📚 Additional Resources

- **CONTEXT.md** - Project context refresher (cost model, tier system, constraints)
- **AI-ROLES.md** - AI team roles and Notion integration
- **TEAM-GUIDE.md** - Unified quick reference guide
- **architecture.md** - System architecture deep dive
- **database-schema.md** - Complete database schema reference
- **debugging-playbook.md** - Common issues and solutions (coming soon)

---

**Last Updated:** 2026-01-04
**Maintained by:** Solo dev + AI collaboration
**Notion Workspace:** [Project Chimera](https://www.notion.so/2de555e0db6281b6bc22f4ca46b81b36)
