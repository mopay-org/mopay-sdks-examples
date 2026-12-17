---
title: Start the the SDK examples project book
type: change
status: implemented
date: 2026-12-17
owners: [KamoheloKoali]
description: Adds a project book to the SDK examples so the platform app and AI agents can read it.
---

# Change: start the the SDK examples project book

Version: no bump (documentation only)
PR: Pending
Commit: Pending
Author or agent: Claude
Risk: low

## Problem

The SDK examples had no project book. The platform app (platform.mopay.co.ls) reads one book per MoPay repository, and an agent opening this repository had no written context beyond its code.

## Why this change was necessary

Every MoPay repository keeps a book in `project-book/` in one shared format, so people and agents read any repository the same way.

## What changed

- Added `project-book/` with `book.json`, `README.md`, `AGENTS.md`, `OVERVIEW.md` and this record.
- Added a short pointer to the book in the repository's root agent file.
- No code, configuration or workflow changed.

## Risk

None for the product: only documentation changed. The overview states only what the repository shows and marks everything else **Needs verification**, so a wrong claim would be an error of reading, not of behaviour.

## Version impact

No bump.

## Tests

- Read the repository (the `simple-checkout-node/vanilla-js/` source, README and `package.json`) and wrote only what it shows.
- Ran every new Markdown file through the platform app's own front-matter and link parsing.
- Checked that the book contains no internal URL, credential or private detail, because the repository is public.

## Results

See the pull request for the check output. Not tested: how the platform app renders these pages (it reads the branch a reader picks, so the pages appear once this is merged and the repository is connected).

## Deployment

None. Merging does not deploy or publish anything from the book.

## Verification

Open this book in the platform app after the repository is connected and follow the links in the README.

## Rollback

Revert the pull request. Nothing depends on it.

## Follow-up

- Add a check that the example still builds against the latest published SDK.
