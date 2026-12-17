---
title: Overview
type: guide
status: approved
date: 2026-12-17
owners: [KamoheloKoali]
description: What the example shows and what must stay out of this public repository.
---

# Overview

The repository is a set of small examples. Each one is its own project in its own folder, with its own `package.json` and README.

## simple-checkout-node/vanilla-js

A merchant-owned Express server creates a MoPay payment session with `@mopay/node-sdk`. A plain browser page opens MoPay's hosted checkout in the SDK's dialog. A small redirect page closes the dialog after MoPay redirects back, and the original page then asks the server to verify the transaction and shows the result, so the customer never leaves the checkout page.

The server reads its settings from environment variables (`MOPAY_API_KEY`, `MOPAY_BASE_URL`, `MERCHANT_PUBLIC_URL`, `MOPAY_REDIRECT_URL`; see `.env.example`). The API key is used only on the server.

The example's README also explains why a checkout that redirects from a public MoPay page back to a private-network URL can be blocked by the browser, and how to use a public tunnel when testing.

## What stays out of this repository

This repository is public. Never commit an API key, a `.env` file, a real merchant's details or an internal MoPay URL or procedure. Examples use placeholders and the public API documentation.

## Tests

The example has no automated tests and no CI. Run it by hand against a sandbox key after any change.
