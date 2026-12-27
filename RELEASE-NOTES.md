# CinemaCare 623 — v0.17 presentation polish
December 26, 2026

Built on v0.16 (saved on feature/partner-demo-v016) and the original public v0.15 beta. The live main branch should remain unchanged until browser regression tests pass.

## Presentation improvements
- Responsive dashboard navigation exposes all destinations rather than hiding them in horizontal scrolling.
- Manager and employee location controls have clear role context and preserve the date, auditorium and showtime selectors.
- Screening overview shows actual occupancy progress and employee inspection progress, plus live clean/minor/messy/severe counts (damage included in severe).
- Larger seat taps, clearer check marks, stronger contrast, better mobile form sizing and consistent navy/gold surfaces. The approved icon and first-page logo remain.
- Improved keyboard focus and navigation semantics; honors reduced-motion preference.
- Preserves v0.16 signed evidence, timestamp/watermark, batch inspections, youth cash review, simulated clean-seat rewards, billing preview, and prior browser storage.

## Verification
Run `node domain-tests.cjs`: 23 automated logic/render-string regression checks. Browser and real iPhone Safari interaction, camera, signatures, offline installation and visual inspection remain unverified. All data is fictional. No real integrations, pricing agreements, emails or charges are active.
