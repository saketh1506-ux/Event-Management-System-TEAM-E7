# Test Planning

Purpose: Test strategy, test cases, and validation results.

## Available evidence

- [`Unit_Test_Report.md`](Unit_Test_Report.md) records the current backend test run and its scope.
- [`System_Test_Report.md`](System_Test_Report.md) records the current Chromium/Firefox end-to-end run.
- [`Code_Branch_Coverage_Report.md`](Code_Branch_Coverage_Report.md) records measured backend line, branch, and function coverage.
- [`Project_Wide_Testing_Audit_Report.md`](Project_Wide_Testing_Audit_Report.md) records test results, security findings, performance measurements, browser versions, limitations, and screenshot evidence.
- [`evidence/`](evidence/) contains Chromium/Firefox screenshots for mobile, tablet, desktop, organizer, and administrator views.

## Rerun commands

From `server`:

```powershell
npm test
npm run test:coverage
npm run test:e2e
npm run benchmark:registration
npm run benchmark:event-catalog
npx playwright install chromium firefox
```
