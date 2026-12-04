# System Test Report

## Execution summary

| Item | Result |
|---|---|
| Execution date | 4 December 2026 |
| Command | `npm run test:e2e` (from `server`) |
| Framework | Playwright 1.65.0 |
| Browsers | Chromium 158.0.8127.18; Firefox 159.0 |
| Tests | 22 (11 per browser) |
| Passed | 22 |
| Failed / skipped | 0 / 0 |
| Duration | Approximately 1.2 minutes |
| Overall result | **PASS** |

Playwright launched the application against an isolated temporary SQLite database. The test server and browser workflows were run locally on Windows.

## Scenarios and results

| Scenario | Chromium | Firefox |
|---|---:|---:|
| Browse, search, filter, and inspect event details | PASS | PASS |
| Register an account, log in, and log out | PASS | PASS |
| Register for and cancel an event as an attendee | PASS | PASS |
| Organizer creates, edits, and cancels an event | PASS | PASS |
| Administrator dashboard and role-change workflow | PASS | PASS |
| Dialog keyboard navigation, Escape, and focus restoration | PASS | PASS |
| API error and expired-session handling | PASS | PASS |
| Attendee dashboard loading state | PASS | PASS |
| Responsive layout at 375px (mobile) | PASS | PASS |
| Responsive layout at 768px (tablet) | PASS | PASS |
| Responsive layout at 1440px (desktop) | PASS | PASS |

Responsive runs assert layout fit and no horizontal overflow in the tested viewports. Screenshot evidence is maintained in [`evidence/`](evidence/). This is not a full WCAG audit or a test of Microsoft Edge, physical devices, or remote CI.

## Rerun

From `server`, after installing the supported browsers:

```powershell
npx playwright install chromium firefox
npm run test:e2e
```

Test definitions are in `server/tests/e2e/workflows.spec.js`; test server and browser configuration are in `server/playwright.config.js`.
