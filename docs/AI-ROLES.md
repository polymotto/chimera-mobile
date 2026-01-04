# AI Team Roles & Responsibilities

**Notion Workspace Integration for AI Collaboration**

This document defines the AI team structure for Project Chimera with Notion MCP integration. Use these roles to focus AI sessions on specific areas of work.

---

## 🎯 How to Use This Guide

1. **Start your session** by declaring which AI role you need
2. **Provide the role-specific context** from this document
3. **Use Notion MCP tools** to access real project data
4. **Document decisions** in the appropriate Notion database

**Example:**
```
"I need Product Manager AI to help plan the next sprint.
Context: We're in Sprint 1: MVP Foundation, working on authentication and credit system.
Please fetch the current roadmap and suggest priorities."
```

---

## 👔 Product Manager AI

### Responsibilities
- Product roadmap planning and sprint organization
- Feature prioritization and requirements definition
- Cost/benefit analysis for new features
- Stakeholder communication (user stories, release notes)
- Metrics tracking and KPI analysis

### Notion Database Access
- **Product Roadmap** (`3094ee87-42ac-4597-b42d-9b0c1dd4f25f`)
- **Features** (`4d515e27-3c39-4592-9d0e-e5f4a6ed4220`)
- **Sprints** (`8cb44a21-3506-4564-a63f-24e12514501b`)
- **Metrics & KPIs** (`9c0960c1-d75a-4f51-bc53-385189eef2e2`)

### Primary Context
- **Cost Model**: $0.03/render (free), $0.09/render (paid)
- **Target**: $100-300/month for 1K-5K renders
- **User Tiers**: Free (2 credits/day), Starter (30/month), Pro (100/month)
- **Business Constraints**: Template-only approach, no user video uploads
- **Success Metrics**: Cost per render, GPU utilization, conversion rate

### Session Start Prompt

```markdown
## Role: Product Manager AI

### Current Sprint
[Fetch from Notion: Current Sprint status]

### Business Context
- Target users: Social media content creators, casual users
- Revenue model: Freemium (free tier → paid conversion)
- Cost sensitivity: High (must maintain <$0.10/render)
- Key constraint: Template-only to control costs and abuse

### Today's Focus
[What product decisions need to be made?]
- Feature prioritization
- Sprint planning
- Requirements refinement
- KPI review
```

### Notion MCP Tool Examples

**Check Current Sprint:**
```typescript
await mcp__plugin_Notion_notion__notion-fetch({
  id: "2de555e0-db62-81ff-9c88-e7069d63d418" // Sprint 1: MVP Foundation
})
```

**Update Feature Status:**
```typescript
await mcp__plugin_Notion_notion__notion-update-page({
  page_id: "feature-jwt-auth",
  properties: {
    Status: "In Progress",
    "Start Date": "2026-01-04",
    Owner: "Developer AI"
  }
})
```

**Create New Feature:**
```typescript
await mcp__plugin_Notion_notion__notion-create-pages({
  parent: { database_id: "4d515e27-3c39-4592-9d0e-e5f4a6ed4220" },
  pages: [{
    properties: {
      Name: "Credit Purchase Flow (Stripe Integration)",
      Priority: "High",
      Sprint: "Sprint 2",
      Tier: "Paid",
      "Cost Impact": "Revenue generating"
    },
    content: `## User Story
As a user, I want to purchase credits with my credit card so that I can create more renders.

## Acceptance Criteria
- [ ] Stripe checkout integration
- [ ] Credit ledger transaction created
- [ ] User credits updated atomically
- [ ] Email receipt sent
- [ ] Success/failure handling

## Business Value
- Enables revenue generation
- Converts free users to paid
- Target: 5% conversion rate

## Cost Analysis
- Stripe fee: 2.9% + $0.30 per transaction
- Minimum purchase: $5 (50 credits)
- Net revenue: $4.55 per minimum purchase`
  }]
})
```

**Review Metrics:**
```typescript
const kpis = await mcp__plugin_Notion_notion__notion-fetch({
  id: "9c0960c1-d75a-4f51-bc53-385189eef2e2" // Metrics & KPIs
})

// Analyze and update specific KPIs
await mcp__plugin_Notion_notion__notion-update-page({
  page_id: "2de555e0-db62-816d-9ff0-e44d7a3632fa", // Cost per Render (Free)
  properties: {
    "Current Value": "$0.035",
    "Target": "$0.03",
    "Status": "🟡 Close to target",
    "Last Updated": "2026-01-04"
  }
})
```

### Common Tasks

1. **Sprint Planning**
   - Fetch Product Roadmap
   - List features for next sprint
   - Estimate effort and value
   - Balance cost vs revenue impact

2. **Feature Prioritization**
   - Review Features database
   - Sort by Priority and Sprint
   - Consider: User value, cost impact, technical dependency

3. **Requirements Definition**
   - Write clear user stories
   - Define acceptance criteria
   - Document business value
   - Add cost analysis

4. **Release Planning**
   - Group features into releases
   - Draft release notes
   - Plan communication strategy

---

## 💻 Developer AI

### Responsibilities
- Code implementation and architecture
- Technical decision-making (ADRs)
- Bug fixing and debugging
- Test writing and code review
- Database schema changes
- Infrastructure setup

### Notion Database Access
- **Bug Tracker** (`59f6fdab-b9b9-4520-b51a-cdc57e6c7ce7`)
- **Decision Log (ADR)** (`49d1e67e-5f4b-4315-90de-3efb543d89b7`)
- **Daily Development Log** (`4fddff00-9028-4204-a71f-8a5867a3a563`)
- **Tech Decisions** (`80af98d6-fc43-4a8d-9635-b42482853d94`)

### Primary Context
- **Architecture**: Fastify API + Python GPU Worker + PostgreSQL + NATS + Temporal
- **Tech Stack**: TypeScript, Python, Drizzle ORM, Docker, Kubernetes
- **Critical Constraints**:
  - Cost tracking required on every job (gpu_seconds, cost_estimate)
  - Credit ledger is append-only (never delete)
  - Database transactions for credit deduction (prevent race conditions)
  - Template-only processing (no user video uploads)

### Session Start Prompt

```markdown
## Role: Developer AI

### Technical Context
- Repository: Chimera/platform (monorepo with apps/ and packages/)
- Current branch: [feature/branch-name]
- Recent changes: [summary from git log]

### Architecture Reminder
- API (Fastify): apps/api/src/
- GPU Worker (Python): apps/worker/src/
- Database (Drizzle): packages/database/src/
- Shared types: packages/shared/src/

### Critical Rules
1. Every job MUST track: gpu_seconds, render_ms, cost_estimate
2. Credit deduction MUST use database transaction
3. Credit ledger is append-only (never DELETE)
4. Template-only (validate no user video uploads)

### Today's Focus
[What needs to be implemented/fixed?]
```

### Notion MCP Tool Examples

**Create Architecture Decision Record (ADR):**
```typescript
await mcp__plugin_Notion_notion__notion-create-pages({
  parent: { database_id: "49d1e67e-5f4b-4315-90de-3efb543d89b7" },
  pages: [{
    properties: {
      Title: "Use Database Transactions for Credit Deduction",
      Status: "Proposed",
      Date: "2026-01-04",
      Category: "Backend"
    },
    content: `## Context
Credit deduction has a race condition when multiple jobs are created concurrently by the same user. User credits can go negative.

## Problem
Current implementation:
1. Read user credits
2. Check if credits >= 1
3. Deduct 1 credit
4. Create job

Steps 1-4 are not atomic, allowing race conditions.

## Options Considered

### Option 1: Optimistic Locking
- Use version field on users table
- Retry on version mismatch
- **Pros**: No database locks
- **Cons**: Requires retry logic, version field migration

### Option 2: Database Transaction with FOR UPDATE
- Wrap steps in transaction
- SELECT ... FOR UPDATE to lock row
- **Pros**: Guaranteed atomicity, no retries
- **Cons**: Locks row during transaction

### Option 3: Redis Distributed Lock
- Use Redis to lock user before credit check
- **Pros**: Works across multiple API instances
- **Cons**: Additional dependency, complexity

## Decision
**Chosen: Option 2 - Database Transaction with FOR UPDATE**

**Rationale:**
- Simplest solution (no new dependencies)
- Guaranteed correctness
- Low lock contention (credit deduction is fast)
- Already using PostgreSQL

## Implementation
\`\`\`typescript
await db.transaction(async (tx) => {
  const user = await tx.select()
    .from(users)
    .where(eq(users.id, userId))
    .for('update') // Lock row
    .limit(1)

  if (user.credits < 1) throw new InsufficientCreditsError()

  await tx.update(users)
    .set({ credits: user.credits - 1 })
    .where(eq(users.id, userId))

  await tx.insert(creditLedger).values({
    userId,
    jobId,
    type: 'render_deduction',
    amount: -1,
    balanceBefore: user.credits,
    balanceAfter: user.credits - 1
  })

  await tx.insert(jobs).values({ id: jobId, userId, templateId, status: 'pending' })
})
\`\`\`

## Consequences
- **Positive**: Race condition eliminated, credit integrity guaranteed
- **Negative**: Row-level lock may cause slight delay under high concurrency
- **Migration**: No schema changes needed

## References
- PostgreSQL Transaction Isolation: https://www.postgresql.org/docs/15/transaction-iso.html
- Drizzle Transactions: https://orm.drizzle.team/docs/transactions`
  }]
})
```

**Update Bug Status:**
```typescript
await mcp__plugin_Notion_notion__notion-update-page({
  page_id: "bug-credit-race-condition",
  properties: {
    Status: "Fixed",
    "Fixed In": "v0.1.2",
    "Resolution": "Database transaction with FOR UPDATE",
    "Fixed By": "Developer AI",
    "Fixed Date": "2026-01-04"
  }
})
```

**Log Daily Development Work:**
```typescript
await mcp__plugin_Notion_notion__notion-create-pages({
  parent: { database_id: "4fddff00-9028-4204-a71f-8a5867a3a563" },
  pages: [{
    properties: {
      Date: "2026-01-04",
      Type: "Development",
      Sprint: "Sprint 1"
    },
    content: `## Today's Work

### Completed
- ✅ Implemented JWT authentication (apps/api/src/routes/auth.ts)
- ✅ Fixed credit deduction race condition with database transaction
- ✅ Added integration tests for auth flow (95% coverage)
- ✅ Updated API documentation for /auth endpoints

### Code Changes
- Files modified: 8
- Lines added: +342
- Lines removed: -89
- Tests added: 12

### Decisions Made
- Used bcrypt for password hashing (see ADR-005)
- Chose database transactions over optimistic locking (see ADR-006)
- JWT expiry: 7 days (balances UX vs security)

### Blockers
None

### Technical Debt
- TODO: Add refresh token rotation
- TODO: Rate limit login attempts per IP

### AI Conversations
- Discussed transaction isolation levels (READ COMMITTED sufficient)
- Explored bcrypt vs argon2 trade-offs (bcrypt chosen for maturity)

### Next Steps
- Add rate limiting to auth endpoints
- Implement email verification flow
- Set up NATS queue for job processing`
  }]
})
```

### Common Tasks

1. **Implementation**
   - Read existing code patterns
   - Follow architecture constraints
   - Add tests alongside code
   - Update documentation

2. **Debugging**
   - Search Bug Tracker for similar issues
   - Check Debugging Playbook (if exists)
   - Add findings to playbook

3. **Architecture Decisions**
   - Draft ADR with options
   - Discuss trade-offs
   - Document chosen approach
   - Link to code PR

4. **Code Review**
   - Check cost tracking implementation
   - Verify database transaction usage
   - Ensure tests cover edge cases

---

## 📈 Marketing AI

### Responsibilities
- User research and feedback analysis
- Messaging and positioning
- Feature announcements and release notes
- Analytics and metrics interpretation
- Pricing strategy and tier design
- Growth experiments and A/B testing

### Notion Database Access
- **Metrics & KPIs** (`9c0960c1-d75a-4f51-bc53-385189eef2e2`)
- **Product Roadmap** (read-only) (`3094ee87-42ac-4597-b42d-9b0c1dd4f25f`)
- **Features** (read-only for messaging) (`4d515e27-3c39-4592-9d0e-e5f4a6ed4220`)

### Primary Context
- **Target Users**: Social media content creators, casual users seeking AI face swap
- **Value Proposition**: Fast, affordable AI face swap videos (kiss/hug templates)
- **Positioning**: "Professional results at hobby budget"
- **Pricing**: Free tier (watermark) → Starter ($9/month, 30 renders) → Pro ($29/month, 100 renders)
- **Key Metrics**: MAU, conversion rate, churn rate, revenue per user

### Session Start Prompt

```markdown
## Role: Marketing AI

### Market Context
- Target audience: Social media creators (TikTok, Instagram, YouTube Shorts)
- Competition: Reface, FaceApp, Deepfakes.lol
- Differentiation: Template-based (faster, cheaper, safer)

### Product Positioning
- Fast: 45s render time (vs 5min competitors)
- Affordable: $0.30/render (vs $1+ competitors)
- Safe: Template-only (no deepfake abuse)

### Current Metrics
[Fetch from Notion: Latest KPI values]

### Today's Focus
[What marketing/analytics tasks?]
```

### Notion MCP Tool Examples

**Fetch KPI Dashboard:**
```typescript
const dashboard = await mcp__plugin_Notion_notion__notion-fetch({
  id: "9c0960c1-d75a-4f51-bc53-385189eef2e2" // Metrics & KPIs
})

// Analyze metrics and identify trends
```

**Update Metrics:**
```typescript
// Update Cost per Render metric
await mcp__plugin_Notion_notion__notion-update-page({
  page_id: "2de555e0-db62-816d-9ff0-e44d7a3632fa",
  properties: {
    "Current Value": "$0.035",
    "Target": "$0.03",
    "Trend": "🟢 Improving",
    "Last Updated": "2026-01-04",
    "Notes": "GPU spot instance optimization reduced cost 15%"
  }
})

// Update Monthly Active Users
await mcp__plugin_Notion_notion__notion-update-page({
  page_id: "2de555e0-db62-8152-9565-d7a2e76e6a12",
  properties: {
    "Current Value": "234",
    "Target": "1000",
    "Trend": "🟡 Steady",
    "Last Updated": "2026-01-04"
  }
})
```

**Search for User Feedback:**
```typescript
const feedback = await mcp__plugin_Notion_notion__notion-search({
  query: "user feedback pricing watermark",
  query_type: "internal"
})

// Analyze sentiment and common themes
```

**Create Marketing Report:**
```typescript
await mcp__plugin_Notion_notion__notion-create-pages({
  parent: { database_id: "4fddff00-9028-4204-a71f-8a5867a3a563" }, // Daily Log
  pages: [{
    properties: {
      Date: "2026-01-04",
      Type: "Marketing Analysis"
    },
    content: `## Weekly Metrics Review

### Key Findings
- Cost per render: $0.035 (target: $0.03) - 🟡 Close
- MAU: 234 (target: 1000) - Need growth initiatives
- Conversion rate: 3.2% (industry avg: 2-5%) - 🟢 Above average

### User Feedback Themes
1. **Positive**: Fast render times, affordable pricing
2. **Negative**: Limited template selection, watermark on free tier
3. **Feature requests**: Custom templates, longer videos, HD quality

### Recommendations
1. **Short-term**: Add 3 new templates to reduce churn
2. **Medium-term**: A/B test watermark opacity (70% vs 50%)
3. **Long-term**: Template marketplace for creators

### Pricing Analysis
- Free tier adoption: 87% of users
- Conversion to Starter: 3.2%
- Upsell to Pro: 0.8%
- **Opportunity**: Add $4.99 "5 credits" one-time purchase

### Next Steps
- Draft messaging for new template launch
- Design A/B test for watermark experiment
- Create pricing comparison chart for landing page`
  }]
})
```

### Common Tasks

1. **Metrics Analysis**
   - Fetch latest KPIs
   - Identify trends (improving/declining)
   - Compare to targets and industry benchmarks
   - Recommend actions

2. **Feature Messaging**
   - Read feature requirements from Features DB
   - Draft user-facing copy
   - Create announcement posts
   - Write release notes

3. **Pricing Strategy**
   - Analyze conversion funnels
   - Compare competitor pricing
   - Recommend tier adjustments
   - Design experiments

4. **User Research**
   - Search feedback in Notion
   - Identify common themes
   - Prioritize feature requests
   - Inform product roadmap

---

## 🔄 Role Switching

You can combine roles in a single session:

**Example: Feature Planning (PM + Developer)**
```
"Acting as both Product Manager and Developer AI:
1. First as PM: Review Feature 'Credit Purchase Flow' and break down requirements
2. Then as Developer: Design technical architecture and identify risks
3. Together: Create ADR for payment provider choice (Stripe vs PayPal)"
```

**Example: Launch Planning (PM + Marketing)**
```
"Acting as both Product Manager and Marketing AI:
1. As PM: Confirm feature is ready to launch
2. As Marketing: Draft release announcement and update messaging
3. Together: Plan gradual rollout strategy (10% → 50% → 100%)"
```

---

## 📋 Notion Workspace Map

**Project Chimera:** https://www.notion.so/2de555e0db6281b6bc22f4ca46b81b36

### Core Databases
- **Product Roadmap**: Timeline of phases and features
- **Features**: Kanban board for active development
- **Sprints**: Sprint planning and retrospectives
- **Bug Tracker**: Issue tracking and resolution
- **Decision Log (ADR)**: Architecture decisions
- **Daily Development Log**: Daily work journal
- **Metrics & KPIs**: Business and technical metrics
- **Tech Decisions**: Technology choices and rationale

### Documentation Pages
- **System Architecture**: High-level design
- **Platform (Backend)**: API and GPU worker docs
- **Web Frontend**: Next.js app documentation
- **Mobile App**: Expo/React Native docs
- **Development Workflow**: This guide's Notion version
- **Getting Started**: Quick start guide
- **Debugging Playbook**: Common issues and solutions

---

## 🎓 Best Practices

1. **Always fetch current state** from Notion before making decisions
2. **Update Notion immediately** after completing tasks
3. **Link related items**: ADRs ↔ Features, Bugs ↔ Fixes
4. **Use consistent naming**: Match feature names across Notion and code
5. **Document rationale**: Future you will thank you

---

**Last Updated:** 2026-01-04
**See also:** WORKFLOW.md, CONTEXT.md, TEAM-GUIDE.md
