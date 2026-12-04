# Unit Test Report

## Execution summary

| Item | Result |
|---|---|
| Execution date | 4 December 2026 |
| Runtime | Node.js 22.23.4 |
| Test framework | Node.js built-in `node:test` |
| Command | `npm run test:coverage` (from `server`) |
| Tests | 72 |
| Passed | 72 |
| Failed / cancelled / skipped | 0 / 0 / 0 |
| Duration | 17.55 seconds |
| Overall result | **PASS** |

The suite uses an isolated temporary SQLite database and an ephemeral HTTP server. Although called the unit-test suite in the project scripts, most cases exercise API behavior across the HTTP, service, model, and database layers rather than testing every function in isolation.

## Areas exercised

- Account registration, login, password hashing, and password byte-length limits.
- Authentication, authorization, roles, token expiry/revocation, and suspended accounts.
- Event listing, search/filtering, event details, creation, updates, cancellation, and ownership checks.
- Registration lifecycle, capacity limits, duplicate prevention, rollback, and concurrent operations.
- Organizer updates and registration reports, including CSV output.
- Administrative user/event operations and access restrictions.
- Input validation, malformed/oversized payloads, and security-related boundaries.

The detailed test-case mapping and historical validation notes are in [`23_TC01-TC18_Validation_Report.md`](23_TC01-TC18_Validation_Report.md). Coverage measured in the same execution is reported separately in [`Code_Branch_Coverage_Report.md`](Code_Branch_Coverage_Report.md).

## Rerun

From `server`:

```powershell
npm run test:coverage
```
