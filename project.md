# streak-x · Project guide

A gamified habit tracker for a 100-day challenge: log each day's activity, watch the streak build, and see focus time, calories and steps in one dashboard. Everything runs in the browser — no account server, no backend.

[Open the README](./README.md)

## How the pieces fit together

The active profile name and the day history have different storage keys. Signing out clears the current selection. The browser can still retain earlier progress under the per-name key. Clearing site data removes that local history.

## Workflow and verification

Enter a profile name. Read browser storage.

| Decision | Yes | No |
| --- | --- | --- |
| Saved progress? | Restore days and target | Start a new challenge |

### Suggested check

Log one day, refresh and switch profiles. Return to the first name and verify the day and totals. A profile name selects local data and provides no account isolation on a shared device.

## Package scripts

Use the package directory shown for each script.

- [package.json](./package.json) — `dev`, `build`, `start`, `lint`

## Route declarations

Paths are local to the declaring module. Check router prefixes and deployment base paths before calling an endpoint.

| Source | Route |
| --- | --- |
| [app/app/page.tsx](./app/app/page.tsx) | `/app` |
| [app/page.tsx](./app/page.tsx) | `/` |

## Source map

| Directory | Files |
| --- | --- |
| `app/app` | [page.tsx](./app/app/page.tsx) |
| `app` | [layout.tsx](./app/layout.tsx) · [page.tsx](./app/page.tsx) |
| `.` | [next.config.ts](./next.config.ts) · [package.json](./package.json) |
