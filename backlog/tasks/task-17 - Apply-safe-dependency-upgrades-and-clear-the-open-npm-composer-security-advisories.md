---
id: TASK-17
title: >-
  Apply safe dependency upgrades and clear the open npm/composer security
  advisories
status: Done
assignee:
  - '@claude'
created_date: '2026-11-29 11:19'
updated_date: '2026-11-29 11:30'
labels: []
dependencies: []
ordinal: 16000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Dependencies had drifted ~3 months behind. npm audit reports 9 advisories, including dompurify (5 XSS advisories, a production dependency that does the client-side sanitising alongside marked) and criticals in shell-quote via concurrently. Composer is behind on laravel/framework (13.20.0 -> 13.44.1), livewire, league/commonmark, resend/resend-laravel and the dev tooling. All of these are within-semver upgrades. Scope is deliberately limited to safe upgrades: enshrined/svg-sanitize 0.22.0 -> 1.1.1 is a major bump on security-relevant code (TASK-13 SVG sanitising) and is tracked separately, and postcss-selector-parser is left alone because its only fix downgrades @tailwindcss/typography.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 npm audit reports no advisories other than the postcss-selector-parser chain
- [x] #2 dompurify is on a release with no outstanding XSS advisories
- [x] #3 Full test suite and pint pass after the upgrade
- [x] #4 Frontend assets build cleanly after the upgrade
- [x] #5 enshrined/svg-sanitize is on 1.1.1 with its three advisories cleared, and SVG upload/sanitising tests still pass
- [x] #6 Composer direct dependencies have no remaining patch or minor updates available
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Run npm audit fix (no --force) to take the within-semver security updates: dompurify, vite, nanoid, source-map-js, postcss, shell-quote via concurrently.
2. Bring the remaining direct npm packages up with npm update so alpinejs, tailwindcss, @tailwindcss/vite, laravel-vite-plugin and marked are current too.
3. Run composer update on the direct dependencies, explicitly excluding enshrined/svg-sanitize so its major bump stays out of this change.
4. Verify: npm audit, composer outdated --direct, npm run build, php artisan test, pint.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
npm: `npm audit fix` took dompurify 3.4.12 -> 3.5.0, vite 8.1.5 -> 8.4.0, nanoid, source-map-js, postcss and shell-quote (via concurrently 9.2.4 -> 9.2.5); `npm update` brought alpinejs 3.15.12 -> 3.17.5, tailwindcss/@tailwindcss/vite 4.3.3 -> 4.3.5, laravel-vite-plugin 3.1.3 -> 3.2.1 and marked 18.0.6 -> 18.3.0. Only the postcss-selector-parser chain remains, left alone as planned. concurrently 10.x is also available but is outside the ^9 constraint and the advisory is already fixed in 9.2.5.

composer: the planned exclusion of enshrined/svg-sanitize turned out to be impossible — 0.22.0 carries three medium advisories of its own (CVE-2026-107379/107380/107381) and Composer's block-insecure refused to install it, which blocked the whole update. Confirmed with the user and bumped the constraint to ^1.1 instead; the library is used in exactly one place (HandlesImageUploads::sanitiseSvg) and only via new Sanitizer, removeRemoteReferences() and sanitize(), all unchanged in 1.x. Then `composer update` took laravel/framework 13.20.0 -> 13.44.1, livewire 4.3.3 -> 4.4.10, league/commonmark 2.8.3 -> 2.10.10, resend/resend-laravel 1.4 -> 1.7, guzzle to 8.6.0, phpunit 12.5.31 -> 12.5.45 plus the rest of the dev tooling. `composer audit` went from 41 advisories across 11 packages to none.

One regression, found by the suite and fixed: ServeUploadedSvgTest::test_traversal_out_of_the_upload_directory_is_refused started returning 500 instead of 404. Flysystem now throws PathTraversalDetected out of FilesystemAdapter::path() rather than returning a path for input containing `..`, so ServeUploadedSvg::resolve() blew up before reaching its own containment check. Traversal was still refused throughout — the response was a 500 rather than a 404 — but the exception had no business surfacing. resolve() now catches PathTraversalDetected and returns null, which is the same answer it already gave for anything outside the upload directory.

phpunit 13.4.8 is available as a major and deliberately left for later.

Verification: npm audit -> 2 moderate, postcss-selector-parser chain only; npm ls dompurify -> 3.5.0; composer audit -> "No security vulnerability advisories found"; composer show enshrined/svg-sanitize -> 1.1.1; composer outdated --direct -> phpunit major only; php artisan test -> 387 passed, 1328 assertions; php artisan test --filter=Svg -> 25 passed, 84 assertions; pint --test -> passed; npm run build -> built in 213ms.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Upgraded every dependency that could move within semver and cleared all 41 composer advisories plus 7 of the 9 npm ones. Notable: laravel/framework 13.20.0 -> 13.44.1, livewire 4.3.3 -> 4.4.10, dompurify 3.4.12 -> 3.5.0 (5 XSS advisories, production dependency), vite 8.1.5 -> 8.4.0. enshrined/svg-sanitize had to come along after all — 0.22.0 carries three advisories of its own and Composer refused to install it — so it went to 1.1.1 with user approval; its three API calls are unchanged in 1.x. The suite caught one regression: Flysystem now throws PathTraversalDetected from FilesystemAdapter::path(), turning ServeUploadedSvg's traversal refusal into a 500 instead of a 404, so resolve() now catches it and returns null. Verified with composer audit (clean), npm audit (postcss-selector-parser chain only), 387 passing tests, pint and a clean asset build. Left deliberately: postcss-selector-parser (only fix downgrades @tailwindcss/typography), phpunit 13 and concurrently 10 (majors).
<!-- SECTION:FINAL_SUMMARY:END -->
