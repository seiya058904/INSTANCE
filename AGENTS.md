# INSTANCE Repository Guide

## Core Architecture & Invariants
- React + TS narrative game (authored replies only, no free-form input). `src/content/mainline2/nextNarrative.ts` is Next-edition Chinese authority (`docs/reference/MAINLINE-NEXT.md` defines editing boundaries).
- **Choices & pools**: Semantic, Expression (strategically neutral), or Convergent; literal-identical replies cannot have different important effects; `choiceIndex` never encodes personality; mark Model Error only for real errors; LongInput follow-ups use saved `keyFacts` only; key-history & public-execution/shutdown explanations bind to original `decisionBinding`. Keep mainline Story Plan slots in ML2/bridge/anchor and ordinary conversations in ordinary pool with soft replay decay (no permanent bans); mode switch reconciles without losing answered progress.
- **Canonical checkpoint (`instance:checkpoint:v2`)**: new games use calendar edition `4` / causality `1` (keep edition `3` & interim-4 readable; never infer completed trials). Hold origin-wide Web Lock, verify token, resolve next scene before writing, commit storage before applying progress; error-boundary restart preserves meta/endings/exposure. Use isolated browser origin/profile — never overwrite a player's real save.

- Preview production with `--base /INSTANCE/`. Development uses `/`. Keep PR playthroughs representative. Reserve the complete edition 4 suite for weekly or manual runs.
- Preserve the exact Playwright pin and Chromium cache unless explicitly authorized.
- Retain `archive/local-audits/` (ignored lossless QA ZIPs), `.workbody/` (uncertain local memory), and maintained `tools/` generators. Tags require explicit authorization.
