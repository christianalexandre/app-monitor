---
id: ADR-0235
title: The scheduled release gate runs on dev once a week, Monday morning
status: Accepted
date: 2026-12-04
superseded_by:
---

# ADR-0235 — The scheduled release gate runs on dev once a week, Monday morning

## Context

ADR-0200 runs the release gate on `dev` on Mondays and Thursdays at 06:00 UTC,
twice a week because GitHub evicts a cache not read for 7 days. Each scheduled
failure emails the owner, and the iOS end to ends fail there on timing alone:
run `47282330461` (2026-12-04) failed `e2e-ios` after the SDK's first
WebSocket upgrade took over 10 s, and `e2e-ios-grpc` after the proxy's TLS
handshake took over 10 s; run `45854457342` (2026-11-26) failed `e2e-ios` too.
GitHub also starts scheduled runs late: 10 to 24 hours on the last three.

The owner asked for one scheduled run a week, Monday morning (2026-12-04).
Not reopened: the gate's order and its other triggers (ADR-0200, ADR-0052).

## Options

1. **Keep two runs a week** — every cache read within 7 days, twice the
   emails from timing failures.
2. **One run on Monday at 09:00 UTC** — 06:00 in the owner's time zone, so
   the result is there in the morning; half the runs and emails.

## Decision

Option 2: `cron: '0 9 * * 1'`. It changes ADR-0200's schedule only.

## Consequences

- A week between runs is at the edge of GitHub's 7-day eviction, and a late
  start pushes past it: a scheduled run may find the macOS Gradle cache gone
  and run cold. A release PR still reads the cache the last Monday wrote, if
  within 7 days.
- A break on `dev` shows within a week instead of within four days.
