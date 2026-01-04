# AI Team Collaboration Guide

**Complete reference for AI-powered development on Project Chimera**

This is the master guide combining context, workflow, and AI roles for efficient collaboration. Start here for any new session.

---

## 🎯 Quick Start

### For a New Session

1. **Read** → CONTEXT.md section (5 min)
2. **Choose Role** → Product Manager, Developer, or Marketing AI
3. **Check Notion** → Fetch current state from appropriate databases
4. **Start Work** → Follow role-specific workflow

### For Returning to Work

1. **Review** → Yesterday's Daily Log in Notion
2. **Continue** → Pick up from "Next Steps"
3. **Update** → Log progress at end of day

---

## I. Project Context

### Multi-Repository Structure

**⚠️ CRITICAL**: 3 independent Git repositories in one folder:

```
Chimera/
├── mobile/    # Mobile App (TypeScript + React Native) ← YOU ARE HERE
├── web/         # Frontend (Next.js 15)
├── mobile/      # Mobile (Expo React Native)
```

Each has independent git history. Changes don't propagate between repos.

### Core Business Constraints

**1. Template-Only Approach (FUNDAMENTAL)**

Users upload **selfies**, NEVER videos.

**Why?**
- Cost: 10x cheaper than user video processing
- Abuse: Prevents deepfake misuse
- Speed: 6-second templates are pre-validated

**2. Cost Optimization First**

Every decision considers cost impact. Target: $0.03-$0.09 per render.

**Red Flags:**
- Average render > 45s
- GPU utilization < 30%
- Retry rate > 15%

### Tier System

| Tier | Credits | Quality | Duration | Watermark | TTL |
|------|---------|---------|----------|-----------|-----|
| **Free** | 2/day | 540p/15fps | 6s | Yes | 24h |
| **Starter** | 30/month | 720p/24fps | 10s | No | 7d |
| **Pro** | 100/month | 1080p/30fps | 15s | No | 7d |

### Critical Database Rules

**Credit Ledger is APPEND-ONLY:**
- NEVER delete rows (audit trail)
- Refunds = new positive transaction

**Credit Deduction MUST use transaction:**
```typescript
await db.transaction(async (tx) => {
  const user = await tx.select().from(users)
    .where(eq(users.id, userId))
    .for('update') // Prevents race condition

  if (user.credits < 1) throw new Error('Insufficient credits')

  await tx.update(users).set({ credits: user.credits - 1 })
  await tx.insert(creditLedger).values({ userId, amount: -1, ... })
  await tx.insert(jobs).values({ id: jobId, ... })
})
```

**Cost Tracking is MANDATORY:**

Every job MUST have: `gpu_seconds`, `render_ms`, `cost_estimate`, `output_size_mb`

---

## II. AI Roles & Responsibilities

### Choose Your Role

**👔 Product Manager AI** - When you need to:
- Plan sprints and prioritize features
- Define requirements and user stories
- Track KPIs and business metrics
- Make product decisions

**💻 Developer AI** - When you need to:
- Implement features and fix bugs
- Make architecture decisions (ADRs)
- Debug issues and optimize code
- Write tests and documentation

**📈 Marketing AI** - When you need to:
- Analyze user metrics and feedback
- Create messaging and announcements
- Design experiments and A/B tests
- Optimize pricing and conversion

### Role-Specific Quick Start

#### As Product Manager AI

**Notion Databases:**
- Product Roadmap (`3094ee87-42ac-4597-b42d-9b0c1dd4f25f`)
- Features (`4d515e27-3c39-4592-9d0e-e5f4a6ed4220`)
- Sprints (`8cb44a21-3506-4564-a63f-24e12514501b`)
- Metrics & KPIs (`9c0960c1-d75a-4f51-bc53-385189eef2e2`)

**Session Start:**
```typescript
// Check current sprint
const sprint = await mcp__plugin_Notion_notion__notion-fetch({
  id: "2de555e0-db62-81ff-9c88-e7069d63d418"
})

// Update feature status
await mcp__plugin_Notion_notion__notion-update-page({
  page_id: "feature-id",
  properties: { Status: "In Progress" }
})
```

**Focus:** Cost model, user tiers, business metrics, feature prioritization

#### As Developer AI

**Notion Databases:**
- Bug Tracker (`59f6fdab-b9b9-4520-b51a-cdc57e6c7ce7`)
- Decision Log (ADR) (`49d1e67e-5f4b-4315-90de-3efb543d89b7`)
- Daily Development Log (`4fddff00-9028-4204-a71f-8a5867a3a563`)

**Session Start:**
```typescript
// Create ADR
await mcp__plugin_Notion_notion__notion-create-pages({
  parent: { database_id: "49d1e67e-5f4b-4315-90de-3efb543d89b7" },
  pages: [{
    properties: { Title: "Use X over Y", Status: "Proposed" },
    content: "## Context\n...\n## Decision\n..."
  }]
})

// Log daily work
await mcp__plugin_Notion_notion__notion-create-pages({
  parent: { database_id: "4fddff00-9028-4204-a71f-8a5867a3a563" },
  pages: [{
    properties: { Date: "2026-01-04", Type: "Development" },
    content: "## Today's Work\n- Feature X completed\n- Bug Y fixed"
  }]
})
```

**Focus:** Architecture constraints, cost tracking, credit transactions, tier enforcement

#### As Marketing AI

**Notion Databases:**
- Metrics & KPIs (`9c0960c1-d75a-4f51-bc53-385189eef2e2`)

**Session Start:**
```typescript
// Fetch metrics dashboard
const kpis = await mcp__plugin_Notion_notion__notion-fetch({
  id: "9c0960c1-d75a-4f51-bc53-385189eef2e2"
})

// Update metric
await mcp__plugin_Notion_notion__notion-update-page({
  page_id: "cost-per-render-free",
  properties: {
    "Current Value": "$0.035",
    "Trend": "🟢 Improving"
  }
})
```

**Focus:** User feedback, conversion metrics, pricing strategy, messaging

---

## III. Development Workflow

### Daily Routine

**Morning (10 min):**
1. Review yesterday's Daily Log in Notion
2. Check Product Roadmap for current sprint
3. Review open ADRs if any
4. Plan 2-3 focused tasks for today

**During Work:**
- Before changes: Check existing patterns
- When deciding: Draft ADR if non-trivial
- After solving: Note learnings

**Evening (15 min):**
1. Update Daily Log in Notion
2. Commit code with clear message
3. Update Product Roadmap if feature shipped

### Code Conventions

**TypeScript Naming:**
- Variables/Functions: `camelCase`
- Types/Interfaces: `PascalCase`
- Files: `kebab-case.ts`

**Git Commits:**
```bash
feat: add JWT authentication
fix: prevent credit race condition
docs: update API reference
test: add auth integration tests
```

**Import Order:**
```typescript
// 1. External packages
import { fastify } from 'fastify'

// 2. Internal packages
import { db } from '@kiss-swap/database'

// 3. Relative imports
import { authPlugin } from '../plugins/auth'
```

### AI Collaboration Tips

**❌ Bad Prompt:**
> "Fix the bug"

**✅ Good Prompt:**
> "The `/auth/login` returns 500 when password is null. In `apps/api/src/routes/auth.ts:42`, `bcrypt.compare()` fails. Should we validate before hashing? Options: (1) Return 400 early, (2) Let bcrypt throw and catch."

**Context Template:**
```markdown
## Goal: [What you're trying to achieve]
## Current Behavior: [What's happening]
## Expected: [What should happen]
## Tried:
1. [Approach A - why failed]
2. [Approach B - why failed]
## Code: apps/api/src/routes/auth.ts:42
## Error: [Full stack trace]
```

---

## IV. Notion Workspace Integration

### MCP Setup

Notion MCP is already configured. Use these functions:

**Fetch page/database:**
```typescript
mcp__plugin_Notion_notion__notion-fetch({ id: "page-id" })
```

**Update page:**
```typescript
mcp__plugin_Notion_notion__notion-update-page({
  page_id: "id",
  properties: { Status: "Completed" }
})
```

**Create page:**
```typescript
mcp__plugin_Notion_notion__notion-create-pages({
  parent: { database_id: "db-id" },
  pages: [{ properties: {...}, content: "..." }]
})
```

**Search:**
```typescript
mcp__plugin_Notion_notion__notion-search({
  query: "search term",
  query_type: "internal"
})
```

### Workspace Map

**Project Chimera Home:** https://www.notion.so/2de555e0db6281b6bc22f4ca46b81b36

**Key Databases:**
- Product Roadmap - Timeline view
- Features - Kanban board
- Sprints - Sprint planning
- Bug Tracker - Issues
- Decision Log (ADR) - Architecture decisions
- Daily Development Log - Work journal
- Metrics & KPIs - Analytics

**Documentation Pages:**
- System Architecture
- Development Workflow
- Getting Started
- Debugging Playbook

---

## V. Common Scenarios

### Scenario 1: Starting New Feature

**Role:** Product Manager AI + Developer AI

**Steps:**
1. **PM**: Fetch feature from Features database
2. **PM**: Break down into user stories and acceptance criteria
3. **Dev**: Design technical architecture
4. **Dev**: Create ADR for key decisions
5. **Dev**: Implement with tests
6. **PM**: Update feature status to "Completed"

**Notion Updates:**
- Feature: "In Progress" → "Completed"
- ADR: Create new record
- Daily Log: Document work

### Scenario 2: Debugging Production Issue

**Role:** Developer AI

**Steps:**
1. Search Bug Tracker for similar issues
2. Check Debugging Playbook for known solutions
3. Investigate using logs and metrics
4. Fix issue
5. Add regression test
6. Update Bug Tracker: "Fixed"
7. Add solution to Debugging Playbook

**Notion Updates:**
- Bug: Status → "Fixed", add fix details
- Daily Log: Document debugging process
- (Optional) ADR if solution requires design decision

### Scenario 3: Analyzing Metrics

**Role:** Marketing AI

**Steps:**
1. Fetch Metrics & KPIs dashboard
2. Identify trends (improving/declining)
3. Compare to targets
4. Recommend actions
5. Update metric notes with insights

**Notion Updates:**
- Metrics: Update current values and trends
- Daily Log: Create marketing analysis report
- (Optional) Features: Suggest new features based on data

### Scenario 4: Architecture Decision

**Role:** Developer AI (consult with PM AI)

**Steps:**
1. **Dev**: Identify decision needed
2. **Dev**: Research options (pros/cons)
3. **PM**: Provide business context (cost, user impact)
4. **Dev**: Draft ADR with options
5. **Together**: Choose approach
6. **Dev**: Mark ADR as "Accepted"
7. **Dev**: Implement decision
8. **Dev**: Mark ADR as "Implemented"

**Notion Updates:**
- ADR: Create → Propose options → Accept → Implement
- Daily Log: Document decision process
- Code: Link ADR in commit message

### Scenario 5: Weekly Review

**Role:** All (Product Manager + Developer + Marketing)

**Steps:**
1. **All**: Read all Daily Logs from the week
2. **PM**: Update Product Roadmap progress
3. **Dev**: Close completed ADRs
4. **Dev**: Review Bug Tracker
5. **Marketing**: Review KPI trends
6. **PM**: Plan next week's sprint
7. **All**: Archive completed sprint

**Notion Updates:**
- Roadmap: Update progress percentages
- ADRs: Mark as "Accepted" or "Implemented"
- Bugs: Close fixed bugs
- Sprint: Archive and create next sprint
- Daily Log: Create weekly summary

---

## VI. Quick Reference

### Environment Setup

```bash
cd platform
docker-compose up -d
pnpm db:migrate
pnpm --filter @kiss-swap/api dev
```

### Common Commands

```bash
# Database
pnpm db:migrate              # Run migrations
pnpm db:studio               # Open Drizzle Studio GUI

# Development
pnpm dev                     # Run all services (Turbo)
pnpm test                    # Run all tests
pnpm build                   # Build all packages

# Docker
docker-compose logs -f api   # View API logs
docker-compose ps            # Check services status
```

### File Locations

```
mobile/
├── apps/
│   ├── api/src/
│   │   ├── routes/          # API endpoints
│   │   ├── services/        # Business logic
│   │   └── plugins/         # Fastify plugins
│   └── worker/src/
│       ├── processor.py     # Face swap pipeline
│       └── encoder.py       # Video encoding
├── packages/
│   ├── database/src/
│   │   ├── schema/          # Drizzle schema
│   │   └── migrations/      # SQL migrations
│   └── shared/src/
│       ├── types.ts         # Shared TypeScript types
│       └── constants.ts     # Tier configs, etc.
└── docs/
    ├── CONTEXT.md          # This guide (context section)
    ├── WORKFLOW.md         # Workflow details
    ├── AI-ROLES.md         # Role details
    └── TEAM-GUIDE.md       # This file
```

### Critical Reminders

✅ **DO:**
- Use database transactions for credit deduction
- Track cost metrics on every job
- Enforce tier limits in GPU worker
- Validate template-only (no user videos)
- Update Notion after completing work

❌ **DON'T:**
- Delete credit_ledger rows (append-only)
- Allow user video uploads (template-only)
- Skip cost tracking (mandatory)
- Mix GPU code into API (separation)
- Commit without updating Daily Log

---

## VII. Getting Help

**When stuck:**

1. **Check Documentation:**
   - CONTEXT.md - Constraints and gotchas
   - Debugging Playbook (Notion) - Known issues
   - Decision Log (ADR) - Past solutions

2. **Search Notion:**
   - Daily Log - Recent similar work
   - Bug Tracker - Similar bugs
   - Tech Decisions - Related choices

3. **Ask AI with Context:**
   - Use template from Section III
   - Include file paths, error messages
   - Explain what you tried

4. **Document Solution:**
   - Create ADR for decisions
   - Update Bug Tracker for fixes
   - Add to Debugging Playbook
   - Log in Daily Log

---

## VIII. Success Checklist

Before ending your session:

- [ ] Code committed with clear message
- [ ] Tests passing (`pnpm test`)
- [ ] Daily Log updated in Notion
- [ ] Feature/Bug status updated in Notion
- [ ] ADR created if made architectural decision
- [ ] Documentation updated if needed
- [ ] Next steps noted for tomorrow

---

## 📚 Additional Resources

**In This Repository:**
- **CLAUDE.md** (root) - General Claude Code guidance
- **architecture.md** - System architecture deep dive
- **database-schema.md** - Complete DB reference
- **cost-model.md** - Cost breakdown & optimization
- **deployment.md** - Kubernetes deployment guide

**Notion Workspace:**
- **Project Home**: https://www.notion.so/2de555e0db6281b6bc22f4ca46b81b36
- **Development Workflow**: Full workflow details
- **Getting Started**: Quick start guide
- **Debugging Playbook**: Common issues & solutions

**External:**
- Fastify Docs: https://fastify.dev
- Drizzle ORM: https://orm.drizzle.team
- InsightFace: https://github.com/deepinsight/insightface
- Temporal: https://docs.temporal.io

---

**Last Updated:** 2026-01-04
**Maintained by:** Solo dev + AI team
**Project Status:** MVP Phase 1 - Foundation

**Ready to start?** Pick your AI role and dive in! 🚀
