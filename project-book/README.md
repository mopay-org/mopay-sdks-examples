---
title: SDK examples project book
type: guide
status: approved
date: 2026-12-17
owners: [KamoheloKoali]
description: Runnable examples that show a merchant integrating MoPay with `@mopay/node-sdk`. This repository is public, so everything in it, including this...
---

# SDK examples project book

Runnable examples that show a merchant integrating MoPay with `@mopay/node-sdk`. This repository is public, so everything in it, including this book, is written for outsiders to read.

## Start here

1. [OVERVIEW](OVERVIEW.md): how the repository is organised, built, tested and shipped.
2. [AGENTS](AGENTS.md): rules for AI agents and people working in this repository.
3. [changes](changes/2026-12-17-start-project-book.md): the record of each meaningful change, starting with this book.

## Run it locally

Each example has its own README. For the current one:

```sh
cd simple-checkout-node/vanilla-js
pnpm install
pnpm dev
```

Copy `.env.example` to `.env` and use a sandbox API key.

## Current state

**Implemented**: one example, `simple-checkout-node/vanilla-js` (an Express backend plus a plain browser page). It depends on `@mopay/node-sdk` `^0.1.6`.
