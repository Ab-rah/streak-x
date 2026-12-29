# StreaX — 100-Day Consistency Tracker

A gamified habit tracker for a 100-day challenge: log each day's activity, watch the streak build, and see focus time, calories and steps in one dashboard. Everything runs in the browser — no account server, no backend.

![StreaX landing page](docs/screenshot.png)

[Project guide and source map](./project.md)

## Features

- **100-day calendar grid** — 28 days per view (4 rows × 7), paged across the full challenge, with completed-day toggling.
- **Per-day activity logging** — focus/work sessions and workouts (including walking steps and calories) via a day-detail modal.
- **Live stats** — current streak, completion percentage, total focus time, calories burned and steps, computed from the logged days.
- **Local profiles** — a name-based sign-in keeps separate trackers per person on the same device, persisted in `localStorage`.
- **Landing page** introducing the challenge, separate from the tracker app at `/app`.

## Architecture

```mermaid
flowchart LR
    L[Landing page /] --> APP[Tracker /app]
    APP --> S[React state<br/>days, target, stats]
    S <--> LS[(localStorage<br/>per-user days + target)]
```

## Workflow and verification

```mermaid
flowchart TD
    A(["Enter a profile name"]) --> B["Read browser storage"]
    B --> C{"Saved progress?"}
    C -->|Yes| D["Restore days and target"]
    C -->|No| E["Start a new challenge"]
    style A fill:#164e63,color:#fff,stroke:#0891b2
    style C fill:#fef3c7,color:#78350f,stroke:#b45309
```

**Suggested check** — Log one day, refresh and switch profiles. Return to the first name and verify the day and totals. A profile name selects local data and provides no account isolation on a shared device.

## Tech stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS v4 · Lucide icons

## Getting started

```bash
npm install
npm run dev        # http://localhost:3000
npm run build && npm start
```

## Project structure

```
app/page.tsx       landing page
app/app/page.tsx   the tracker (calendar, logging, stats)
app/layout.tsx     root layout + metadata
app/globals.css    Tailwind + theme
```

## Status & limitations

- Data is **browser-local only**: clearing site data erases the streak, and there is no sync across devices. The name sign-in is a convenience profile switch, not authentication.
- The challenge length is configurable per profile (default 100 days); stats are derived client-side from the stored day entries.
