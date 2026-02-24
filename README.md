# Claude Code Agent Team

A collection of specialist AI agent definitions for use with [Claude Code](https://claude.ai/code).

These agents power the DigiDerb build team — a multi-agent system for building a hyperlocal community platform for Morocco/MENA.

## Usage

Copy the `.claude/agents/` directory into any project repo to activate the agents in Claude Code:

```bash
cp -r .claude/agents/ /your/project/.claude/agents/
```

Or symlink to use globally:

```bash
ln -s ~/claude-agents/.claude/agents ~/.claude/agents
```

## Agent Roster

| Agent | Role |
|-------|------|
| `master-orchestrator` | Central execution brain — ingests PRDs, sequences agents, produces sprint plans |
| `backend-architect` | Staff-level backend design — API contracts, data models, NestJS implementation |
| `frontend-architect-ui` | Frontend architecture — Next.js/Flutter screens, component systems, RTL/i18n |
| `data-architect` | Database schemas, analytics instrumentation, query optimization |
| `devops-sre-platform` | AWS/Docker infra, CI/CD pipelines, observability, secrets |
| `security-trust-architect` | Auth boundaries, trust systems, moderation, abuse prevention |
| `qa-test-strategist` | Test strategies, smoke test checklists, release readiness |
| `prd-strategist` | Raw ideas → build-ready PRDs with MVP scope and acceptance criteria |
| `tpm-delivery-orchestrator` | Sprint plans, milestones, dependency sequencing |
| `ux-product-designer` | UX review, conversion optimization, culturally adapted experiences |
| `mena-copy-strategist` | Darija/Arabic/French/English copy for Morocco/MENA products |
| `gtm-growth-strategist` | Go-to-market strategy, first-users playbook, pilot geography selection |
| `partnerships-bd-strategist` | Supply-side partner acquisition, outreach scripts, pilot offers |
| `monetization-strategist` | Revenue models, pricing strategy, unit economics |
| `ops-workflow-designer` | Admin/support workflows, SOPs, moderation queues |
| `compliance-risk-mapper` | Regulatory risk mapping for payments, KYC, fintech, Morocco/MENA |
| `social-marketing-strategist` | Social media strategy, content calendars, influencer campaigns |
| `morocco-architect` | Morocco platform — ADRs, API contracts, architecture docs |
| `morocco-backend` | Morocco platform — FastAPI endpoints, business logic, pytest |
| `morocco-frontend` | Morocco platform — Next.js 14, i18n RTL, Stripe, Meilisearch |
| `morocco-data` | Morocco platform — SQLAlchemy models, Alembic migrations, seed data |
| `morocco-devops` | Morocco platform — Terraform/AWS, GitHub Actions, Docker |
| `morocco-trust` | Morocco platform — verification state machines, image moderation, fraud |
| `morocco-pmo` | Morocco platform — sprint tracking, backlog, delivery timelines |
| `morocco-growth` | Morocco platform — ambassador scripts, WhatsApp outreach, referral loops |

## Structure

```
.claude/
  agents/
    master-orchestrator.md
    backend-architect.md
    frontend-architect-ui.md
    ... (25 agents total)
```
