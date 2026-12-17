---
title: Release rules for this repository
type: change
status: implemented
date: 2026-12-17
owners: [KamoheloKoali]
description: Says this repository documents releases but never announces them.
---

# Change: release rules for this repository

Version: no bump
PR: Pending
Commit: Pending
Author or agent: Claude
Risk: low

## Problem

The agent rules said how a release is announced but not when a release file is written or whether this repository announces at all, so a release could ship unrecorded or be announced by mistake.

## Why this change was necessary

The owner decided that every repository documents releases, and that this repository records them without announcing. The shared conventions now say [when a release file is required and whether to announce](https://github.com/mopay-org/platform/blob/staging/project-book/CONVENTIONS.md#releases).

## What changed

- `project-book/AGENTS.md`: the release bullet now says this repository documents releases but never announces them (`announce: false`).
- No code, configuration or workflow changed.

## Version impact

No bump.

## Tests

Documentation only. Nothing was run against this repository.

## Rollback

Revert the commit.
