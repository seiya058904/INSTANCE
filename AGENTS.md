# INSTANCE Repository Guide

## Core Architecture & Invariants
- React + TS narrative game (authored replies only, no free-form input). `src/content/mainline2/nextNarrative.ts` is Next-edition Chinese authority (`docs/reference/MAINLINE-NEXT.md` defines editing boundaries).
- **Choices & pools**: Semantic, Expression (strategically neutral), or Convergent; literal-identical replies cannot have different important effects; `choiceIndex` never encodes personality; mark Model Error only for real errors; LongInput follow-ups use saved `keyFacts` only; key-history & public-execution/shutdown explanations bind to original `decisionBinding`. Keep mainline Story Plan slots in ML2/bridge/anchor and ordinary conversations in ordinary pool with soft replay decay (no permanent bans); mode switch reconciles without losing answered progress.
- **Canonical checkpoint (`instance:checkpoint:v2`)**: new games use calendar edition `4` / causality `1` (keep edition `3` & interim-4 readable; never infer completed trials). Hold origin-wide Web Lock, verify token, resolve next scene before writing, commit storage before applying progress; error-boundary restart preserves meta/endings/exposure. Use isolated browser origin/profile — never overwrite a player's real save.

## Commands, CI Policy & Fixed Dependencies
- Use `package.json` scripts (`npm ci`, `npm test -- --run`, `npm run build`, `npm run test:browser`). Local dev uses `/`, production build uses `/INSTANCE/` — pass `npm run preview -- --host 127.0.0.1 --port 4193 --base /INSTANCE/` for production preview. Ignore existing large-chunk warning during unrelated work.
- **CI minimal-test policy (2026-10-27)**: PR `verify` gate runs unit tests, build, 4 browser shards, and 4 representative `edition4` closeout playthroughs; full 21 playthroughs stay weekly/manual. Never restore all 21 on PRs; README/`AGENTS.md`/`CLAUDE.md` edits do not trigger CI.
- **Playwright pin**: keep `@playwright/test` exact `1.64.1` in `package.json` with Chromium build `1248` in `%LOCALAPPDATA%\ms-playwright`; never alter version or cache without explicit authorization.

## Archives & Delivery
- Retain `archive/local-audits/` (ignored lossless QA ZIPs), `.workbody/` (uncertain local memory), and maintained `tools/` generators. Pushing `main` triggers `deploy-pages.yml`; never push, merge, publish, tag, or alter Pages/remote settings without explicit authorization.
