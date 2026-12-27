# CinemaCare 623 — v0.16 partner demo checkpoint
December 26, 2026

Based on the public beta v0.15 source. Existing deployed release has not been modified.
Demo only: local fictional data, simulated notifications, billing and payments. No theater partner is represented as signed or onboarded.

## What changed
- Guest care tab: simulated signed green-seat congratulations for existing members and youth cash guests; duplicate prevention and correction cancellation.
- Youth cash bookings: single seat per fictional reference, no incidental card or automatic fee. Manager can confirm/waive signed photo incidents. Three distinct confirmed visits flag policy review only.
- Partner walkthrough on an empty screening; existing reservation, inspection, sign-off, evidence, review/dispute and billing flows retained.
- Mobile sizing, visible keyboard focus, hidden controls fix, service-worker update strategy.
- Existing browser storage key migrated without clearing data.

## Test status
Run `node domain-tests.cjs` in this directory: 21 logic/regression checks passed. Tests use simulated DOM/storage and synthetic proof strings, not a real camera or actual browser UI. Browser end-to-end script (`test.cjs`) requires Playwright and a functioning Chromium executable; the workspace Chromium wrapper could not launch. Run against a local HTTP server on port 8765, then test on real iPhone Safari. Do not represent this as production-ready.

## Release
GitHub branch creation returned 403 (integration does not have write access), so no changed source was deployed. After authorization, create separate branch, commit index.html and sw.js and tests, review and run browser tests before publishing. Real ticketing, authenticated services, payment processor and approved customer policy are future integrations.
