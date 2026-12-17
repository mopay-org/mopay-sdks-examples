---
title: Tell agents how to announce a release
type: change
status: implemented
date: 2026-12-17
owners: [KamoheloKoali]
description: Adds a rule to the agent rules on announcing a release to platform members.
---

# Change: tell agents how to announce a release

Version: no bump (documentation only)
PR: Pending
Commit: Pending
Author or agent: Claude
Risk: low

## Problem

The platform app now has a What's new page and emails members when a repository's book announces a release. The rule for announcing lives in the shared conventions, and this book's agent rules did not mention it.

## Why this change was necessary

Without the rule, an agent or a person would not know that a release is announced only by a `releases/vX.Y.Z.md` file with `announce: true`, or that it reaches everyone who can read this book.

## What changed

- `project-book/AGENTS.md`: one bullet under the repository's own rules, linking to [the shared conventions](https://github.com/mopay-org/platform/blob/staging/project-book/CONVENTIONS.md#releases).
- No code, configuration or workflow changed.

## Version impact

No bump.

## Tests

Documentation only. Nothing was run against this repository.

## Rollback

Revert the commit.
