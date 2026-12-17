---
title: Agent rules
type: guide
status: approved
date: 2026-12-17
owners: [KamoheloKoali]
description: Rules for AI agents and people changing the SDK examples.
---

# Agent rules

This repository has no `staging` branch. Pull requests target `main`. Merging deploys nothing. Do not commit or push directly to `main`, and do not merge your own pull request without explicit instruction. This is repository policy, not enforcement: GitHub branch protection is not available on the current plan.

Before meaningful work, read [README](README.md), [OVERVIEW](OVERVIEW.md) and the files in this book that relate to the change. A meaningful change, design or durable decision gets a dated record in `changes/`, `designs/` or `decisions/`, in the same pull request as the work, in the format of the shared MoPay conventions.

## Writing documents

- New documents start with frontmatter (`title`, `type`, `status`, `date`, `owners`).
- Link other book documents with relative `.md` paths. Link code and other repositories with full GitHub URLs.
- Save as UTF-8 with LF line endings, keep files under 100 KiB, and use Markdown rather than HTML. Images are not shown to readers.
- An open question is answered in the document that asks it, in the question format of the conventions, keeping its ID. Never delete or renumber questions.

## Never

- Put secrets, tokens, credentials, customer data or payment data in this repository or this book. Describe where a secret lives, never the secret.
- Write that something is deployed or published unless you checked how.
- Invent test results or production state.

## Rules for this repository

- **Releases.** This repository records releases and never announces them. The examples are reference code for developers and are not published anywhere. When it reaches a notable change to an example worth a version, add `releases/vX.Y.0.md` with `announce: false` (a patch gets none). The platform still lists it under What's new for readers and sends no email. There is no version check here. Format and rules: [the shared conventions](https://github.com/mopay-org/platform/blob/staging/project-book/CONVENTIONS.md#releases).
- This repository is public. Treat everything you write here, including the book, as published.
- Examples use placeholders only. No real keys, no `.env` files, no internal infrastructure details.
- When the SDK changes, update the example's dependency range and run the example by hand against a sandbox key.
