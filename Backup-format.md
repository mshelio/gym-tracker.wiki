# Backup format

Backups are JSON files with `"app": "ppl-tracker"` and `"version": 4`. The schema is [`ppl-tracker-data.schema.json`](https://github.com/mshelio/gym-tracker/blob/main/ppl-tracker-data.schema.json), and the same schema is embedded in `js/app.js` to validate imports. `tests/release-readiness.cjs` keeps the two identical. [`ppl-tracker-data.json`](https://github.com/mshelio/gym-tracker/blob/main/ppl-tracker-data.json) is an empty template.

## Top-level fields

| Field | Contents |
| --- | --- |
| `sessions` | Saved workouts: `id`, `date` (`YYYY-MM-DD`), `dayId`, `dayName`, `notes`, `exercises` |
| `body` | Body weight entries |
| `custom` | Custom workouts |
| `schedules`, `activeScheduleId` | Schedules and which one is active |
| `calendarEvents` | Optional explicit events: `planned`, `rest`, `skipped`, `completed` |
| `drafts` | In-progress workouts, including timer state |
| `preferences` | Units, rest defaults, progression toggle, exercise defaults, muscle links |

## Exercises and sets

An exercise has a `name`, a `unit` (`kg` or `lb`), an optional stable `exerciseId` and `sets`. A set has:

| Field | Meaning |
| --- | --- |
| `w`, `r` | Weight and amount. `r` is reps, or seconds, or meters or yards when the exercise's `measure` is `time` or `distance` |
| `type` | `working`, `warmup` or `drop` |
| `completed`, `completedAt` | Whether it was ticked, and when |
| `rir` | Reps in reserve, 0–10, optional |
| `restSeconds` | Rest override |
| `prAttempt` | Marked as a PR attempt (v1.4.0) |

Optional exercise fields: `measure` (`reps`, `time`, `distance`; v1.4.0) and `distanceUnit` (`m` or `yd`; absent means meters; after v1.5.0). Distance amounts are stored as entered and never converted. Custom workout rows can carry `supersetNext: true` to link to the next row (v1.4.0). Exercise defaults can carry `dropPercent` (5–50) and `dropCount` (1–3).

## Schedules

`days` holds workout IDs, or `null` for rest. Repeating schedules use a zero-based `cursor`. Weekly schedules have exactly seven days, starting Monday, with cursor 0. This week's rest-day swaps are stored as calendar events with IDs `swap-<dateA>-<dateB>-a` and `-b`.

## Compatibility rules

- **Imports accept v1 to v4.** v1 and v2 are normalised and migrated; v3 is upgraded; v4 is validated directly.
- **New fields are optional**, so older v4 backups stay valid. Older app builds may reject a backup that contains newer optional fields, so export from the newest build before rolling back.
- **Invalid files are rejected whole.** Nothing is written if validation fails, and a failed write rolls back in memory.
- **Merge** replaces records with matching IDs and keeps the rest. **Replace** keeps only what's in the file.
- **Exercise identity:** recognised names resolve to `catalog:` IDs. Only true synonyms share an ID, and stored catalog IDs are re-derived from the name, so no migration is needed when the catalog changes.
- **Analytics are derived**, never stored: records, volume, muscle sets and recovery are recalculated from sessions.

## Storage

In the browser, the whole dataset is one IndexedDB record (`gym-tracker` → `snapshots/primary`) written atomically, with a revision check that stops a stale tab from overwriting newer data. The legacy `ppl-tracker-v1` and `ppl-tracker-drafts-v1` localStorage keys are migrated once and kept as a recovery copy, not a live mirror.