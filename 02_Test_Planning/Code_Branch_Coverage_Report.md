# Code and Branch Coverage Report

## Execution summary

| Item | Result |
|---|---|
| Execution date | 4 December 2026 |
| Runtime / coverage collector | Node.js 22.23.4 built-in test coverage |
| Command | `npm run test:coverage` (from `server`) |
| Test executions | 72 passed, 0 failed |
| Application code line coverage | **91.26%** |
| Application code branch coverage | **78.38%** |
| Application code function coverage | **96.09%** |

The collector excludes `tests/**` so test implementation does not inflate application coverage. These figures cover loaded backend application JavaScript (controllers, database module, middleware, models, routes, server entry point, and services). They do not measure client-side browser JavaScript, and modules not loaded by the backend suite are not represented.

## Per-file results

| Area | File | Lines | Branches | Functions |
|---|---|---:|---:|---:|
| Controllers | `adminController.js` | 79.55% | 60.00% | 100.00% |
| Controllers | `authController.js` | 79.63% | 50.00% | 100.00% |
| Controllers | `eventController.js` | 96.30% | 84.85% | 100.00% |
| Controllers | `usersController.js` | 76.92% | 60.00% | 100.00% |
| Database | `db.js` | 98.67% | 71.43% | 100.00% |
| Middleware | `auditAdminAction.js` | 88.46% | 87.50% | 100.00% |
| Middleware | `auth.js` | 89.84% | 78.38% | 100.00% |
| Middleware | `validate.js` | 80.05% | 74.36% | 100.00% |
| Models | `adminModel.js` | 91.78% | 100.00% | 85.71% |
| Models | `authModel.js` | 100.00% | 100.00% | 100.00% |
| Models | `eventModel.js` | 100.00% | 96.30% | 100.00% |
| Models | `usersModel.js` | 100.00% | 100.00% | 100.00% |
| Routes | `admin.js` | 100.00% | 100.00% | 100.00% |
| Routes | `auth.js` | 100.00% | 100.00% | 100.00% |
| Routes | `events.js` | 100.00% | 100.00% | 100.00% |
| Routes | `users.js` | 100.00% | 100.00% | 100.00% |
| Server | `server.js` | 80.60% | 75.00% | 40.00% |
| Services | `adminService.js` | 91.25% | 85.71% | 88.89% |
| Services | `authService.js` | 92.00% | 75.00% | 100.00% |
| Services | `eventService.js` | 96.57% | 76.47% | 100.00% |
| Services | `usersService.js` | 100.00% | 100.00% | 100.00% |
| **All reported application files** |  | **91.26%** | **78.38%** | **96.09%** |

Uncovered lines and branches indicate unexercised paths, not necessarily defects. In particular, startup/error handling in `server.js` and several controller validation/error paths remain candidates for additional tests. Coverage percentages are measurements, not a quality threshold or proof of correctness.

## Rerun

From `server`:

```powershell
npm run test:coverage
```

The script uses Node's `--experimental-test-coverage` test-runner option and excludes test files from the report; no third-party coverage dependency is required.
