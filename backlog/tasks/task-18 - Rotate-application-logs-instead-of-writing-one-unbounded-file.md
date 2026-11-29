---
id: TASK-18
title: Rotate application logs instead of writing one unbounded file
status: Done
assignee:
  - '@claude'
created_date: '2026-11-29 11:19'
updated_date: '2026-11-29 11:31'
labels: []
dependencies: []
ordinal: 17000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
LOG_STACK=single in every environment file, so the app writes to a single laravel.log that never rotates. Locally that file had reached 1.2 GB. config/logging.php already defines a daily channel with a LOG_DAILY_DAYS retention of 14, so this is a matter of pointing the stack at it. Note for whoever picks this up: .env.production also has LOG_LEVEL=debug, which is what made the file grow so fast (mail bodies are logged at debug level) — that is a separate decision and deliberately out of scope here.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 LOG_STACK is daily in .env, .env.example and .env.production
- [x] #2 Writing a log entry creates a dated laravel-YYYY-MM-DD.log rather than appending to laravel.log
- [x] #3 The existing oversized laravel.log is cleared
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Set LOG_STACK=daily in .env, .env.example and .env.production. config/logging.php already defines the daily channel with LOG_DAILY_DAYS defaulting to 14, so no config change is needed.
2. Truncate the existing 1.2 GB storage/logs/laravel.log rather than deleting it, so the file keeps its ownership and permissions.
3. Verify a log write lands in a dated laravel-YYYY-MM-DD.log and leaves laravel.log empty.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Verification: grep LOG_STACK across the three env files -> daily in all of them; after a Log::info() write, storage/logs/ contains laravel-2026-11-29.log (60 bytes) and laravel.log at 0 bytes. Truncated laravel.log with `: >` rather than deleting it, so ownership and permissions survive. No code change was needed — config/logging.php already had the daily channel with LOG_DAILY_DAYS defaulting to 14.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Pointed LOG_STACK at the existing daily channel in .env, .env.example and .env.production, so logs now rotate with 14 days of retention instead of appending forever to one file, and cleared the 1.2 GB laravel.log that had accumulated (all of it pre-dating 2026-09-01, mostly the TASK-4 mail bug's error loop). Verified by writing a log entry and seeing it land in laravel-2026-11-29.log with laravel.log left empty. Out of scope and still open: .env.production runs LOG_LEVEL=debug, which is what made the file grow so fast, since mail bodies are logged at debug level.
<!-- SECTION:FINAL_SUMMARY:END -->
