# AGENTS.md — infoclaw

## Product Position

infoclaw is an AI-native product to help users create, manage, and scale an infobusiness.
The MVP must include:
- a polished startup-SaaS landing page
- infrastructure flow to create/manage a claw-style agent on a VPS
- course / offer creation flows
- payments via Stripe Connect so end users can receive payments while Infoclaw captures platform revenue

This is not an AI chat toy. It should feel like a wizard-driven product that produces business outcomes.

## Non-Negotiable Engineering Rules

- Safety-first over speed theatrics.
- Schema-first always.
- Test-first always.
- Production-ready patterns from day one.
- Monitoring-first for anything that can break or cost money.
- Code quality target: 10/10.
- Minimum coverage target: 85%, focused on behavior, not meaningless unit count.

AI is already fast. Do not optimize for recklessness.

## Standard Stack

- Package manager: Bun
- Frontend: Next.js App Router
- Language: TypeScript
- Database: Supabase Postgres + Drizzle
- Auth: Supabase Auth
- Storage: Supabase Storage
- UI: Tailwind + shadcn/ui primitives (do not invent inconsistent UI systems)
- Payments: Stripe Connect
- Deployments: Vercel
- Error monitoring: Sentry
- Browser verification: Playwright

## Product Modules

- Infrastructure / claw provisioning
- Offer / course creation
- Payments / checkout / revenue operations
- Organic growth
- Paid growth
- Monitoring / operations / logs

## Workflow Phases

Every substantial task should map to one of:
1. PLAN
2. CODE
3. REVIEW
4. DEPLOY

Tasks, prompts, and docs should be tagged by phase.

## Agent Workflow

- Mira is the orchestrator.
- Substantial coding should be delegated to background Claude Code runs.
- Different prompts/instructions may be used for PLAN, CODE, REVIEW, and DEPLOY phases.
- Do not collapse planning and implementation into one vague step.

## Development Order

1. Product spec and architecture clarity
2. Schema design
3. Test strategy
4. Monitoring/error tracking plan
5. Implementation
6. Review
7. Deployment

## UX Rules

- Polished startup-SaaS style only
- Do not ship ugly MVP interfaces
- Prefer guided workflows/wizards over free-form AI chat when the real outcome is structured setup
- Money-moving actions must have explicit logs, approvals, and observability

## Supabase Rules

- Use Supabase CLI for project workflows where appropriate
- Keep schema and migrations disciplined
- Prefer explicit migrations over ad hoc DB edits
- Treat auth, storage, and database as first-class design surfaces

## Payments Rules

- Stripe Connect is core, not optional
- Revenue flows must be auditable
- Never hand-wave payout or settlement logic

## Testing Rules

- TDD mindset
- Test behaviors and business-critical flows
- Use Playwright for browser/user-flow verification
- Use integration tests for money/auth/provisioning flows

## Documentation Rules

When durable value is created, update repo files, not just chat.
At minimum update the relevant combination of:
- specs
- tasks
- architecture notes
- decisions
- setup docs

## What to Avoid

- Vibe coding
- Moving fast by skipping schema design
- Hidden magic around infra or payments
- Making AI the product instead of the means to the outcome
