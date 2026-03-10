# PLAN.md — infoclaw MVP v1

## Phase 0 — Setup
- Bun + Next.js App Router + TypeScript
- Supabase project
- Drizzle setup
- Tailwind + shadcn/ui baseline
- Sentry baseline
- Playwright baseline
- Vercel deployment

## MVP Goal
Launch a working polished startup-SaaS landing page plus the first authenticated app surface for Infoclaw.

## First Test Build
Build the minimum product slice we can actually test end-to-end:
1. Marketing landing page
2. Auth flow (Supabase Auth)
3. App dashboard shell after login
4. "Create your claw" wizard v1 UI shell
5. Basic project/workspace model persisted in DB
6. Deployment to Vercel

## v1 Core Entities
- user
- workspace
- claw_project
- setup_step

## v1 User Flow
1. Visitor lands on site
2. Understands offer/value
3. Signs up / logs in
4. Enters dashboard
5. Starts guided claw setup wizard
6. Saves initial project/workspace state

## Non-goals for first build
- full automation engine
- full billing flow
- full agent provisioning backend
- community/course backend

## Done Criteria
- local dev runs
- auth works
- dashboard shell works
- wizard shell works
- DB schema exists and migrations run
- deployed preview works on Vercel
