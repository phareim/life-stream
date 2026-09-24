# AGENTS.md — Life Stream

Instructions for coding agents working in this repository.

---

## Overview

This is an event-sourced personal life management system. All data is stored as append-only JSON Lines files. Your role is to help maintain, query, and extend this system.

**Golden rule**: Never edit or delete existing events. Always append new events.

---

## Repository Structure

```
~/github/life-stream/
  events/                  # Primary event storage
    YYYY-MM.jsonl          # One file per month
  synced/                  # Events from external services
    strava/
    fitbit/
  views/                   # Generated summaries (not source of truth)
  tools/                   # TypeScript: lib/ (events, query, sync, types, views), MCP server, sync scripts
```

---

## Working with Events

Read and write through `tools/lib/events.ts`: `readEvents(filters)`, `logEvent(type, data, options)`
(appends to the current month's file) and `generateId(prefix)` (IDs like `t-20260107-001`;
prefixes `t` task, `m` meeting, `g` goal). For a complete view, also read `synced/`
(`tools/lib/sync.ts`). Build with `npm run build`; scripts run from `dist/`.

---

## Event Types Quick Reference

### Tasks
- `task.created` — New task (requires `id`)
- `task.started` — Work begun
- `task.blocked` — Blocked with reason
- `task.completed` — Finished
- `task.abandoned` — Dropped with reason

### Meetings
- `meeting.scheduled` — Planned (requires `id`)
- `meeting.completed` — Finished with notes
- `meeting.cancelled` — Didn't happen

### Exercise
- `exercise.completed` — Workout done

### Investments
- `investment.buy` — Asset purchased
- `investment.sell` — Asset sold
- `investment.dividend` — Dividend received
- `investment.snapshot` — Portfolio value capture

### Health
- `health.weight` — Weight measurement
- `health.sleep` — Sleep data
- `health.blood_pressure` — BP reading
- `health.note` — Freeform note

### Mental Health
- `mental.checkin` — Mood/energy snapshot
- `mental.gratitude` — Gratitude list
- `mental.reflection` — Situation processing

### Work
- `work.started` — Begin session
- `work.stopped` — End session
- `work.logged` — After-the-fact entry

### Goals
- `goal.set` — New goal (requires `id`)
- `goal.progress` — Progress update
- `goal.revised` — Scope/timeline changed
- `goal.achieved` — Completed
- `goal.abandoned` — Dropped

---

## Common Operations

`tools/lib/query.ts` has `getOpenTasks`, `getGoalStatus`, `getActiveGoals`, `getWeeklySummary`
and `queryEvents`. Event types are defined in `tools/lib/types.ts` and described in REQUIREMENTS.md.

---

## Corrections and Amendments

Never edit past events. Instead, append correction events:

```jsonl
{"ts": "2026-01-08T10:00:00+01:00", "type": "correction", "data": {"corrects": "2026-01-07T14:00:00+01:00", "field": "amount", "was": -450, "should_be": -350, "reason": "Typo in original entry"}}
```

For changing task status retroactively, just log the state change with the current timestamp—the `id` links it to the original task.

---

## MCP Server

The MCP server in `tools/mcp-server.ts` exposes these tools:

| Tool | Purpose |
|------|---------|
| `log_event` | Append any event |
| `query_events` | Search with filters |
| `list_open_tasks` | Get incomplete tasks |
| `complete_task` | Mark task done |
| `add_task` | Create new task |
| `get_summary` | Overview of recent activity |

When implementing or extending the MCP server, ensure all writes go through the standard `log_event` mechanism.

---

## Synced Data

External services store events in `synced/{service}/YYYY-MM.jsonl`.

**Important**: When querying for a complete picture (e.g., all exercise), merge both `events/` and `synced/strava/`.

Sync scripts in `tools/` (`npm run sync`):
- `sync-strava.ts` — Pull activities from Strava API
- `sync-fitbit.ts` — Pull weight/sleep from Fitbit API

These should be idempotent—running them multiple times should not create duplicate events. Use external IDs (e.g., `strava_id`) to detect duplicates.

---

## Generating Views

Views in `views/` are derived artifacts. Regenerate them with `npm run views`
(`tools/generate-views.ts`, logic in `tools/lib/views.ts`).

---

## Adding New Event Types

1. Add the type to `tools/lib/types.ts` and describe it in REQUIREMENTS.md
2. Add handling in relevant query functions
3. Update view generators if the new type should appear in summaries
4. No migration needed—old data remains valid

Example: Adding `idea.captured`

```ts
// Just start logging it
await logEvent("idea.captured", {
  content: "SaaS idea: AI retrospective facilitator",
  tags: ["business", "ai"],
});
```

---

## Testing Changes

`npm test` (node --test), `npm run test-mcp` and `npm run test-sync`. Never test against the real `events/` files; they are append-only personal data.

---

## Timezone Handling

All timestamps should include timezone offset. The owner is in Norway (CET/CEST):
- Winter: `+01:00`
- Summer: `+02:00`

Use `datetime.now().astimezone()` to get the correct local timezone.

---

## Privacy Notes

- This repository contains personal data
- Do not commit API keys or tokens to the repo
- Keep `.env` or `secrets/` in `.gitignore`
- External sync credentials should be stored securely outside the repo

---

## When in Doubt

1. Append, don't edit
2. Include timezone in timestamps
3. Use established event types when they fit
4. Document new patterns in the schema
5. Keep events atomic—one thing per event
