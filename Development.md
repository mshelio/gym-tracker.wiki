# Development

Gym Tracker is a static, local-first PWA: HTML, CSS and native ES modules, with no build step, framework or server. GitHub Pages serves it from `main`.

## Running locally

```sh
node tests/serve.cjs     # http://127.0.0.1:8765/gym-tracker/
```

The server mirrors the GitHub Pages path. ES modules don't load from `file://`.

## Architecture

| Module | Role |
| --- | --- |
| `js/app.js` | Controller and views. `render()` rebuilds `#app` from state; one delegated click/change/input handler dispatches on `data-act`. |
| `js/state.js` | Initial in-memory state. |
| `js/storage.js` | IndexedDB snapshot persistence, legacy localStorage migration, revision checks across tabs. |
| `js/schedules.js` | Repeating and weekly schedules, cursors and projections. |
| `js/workouts.js` | Workout and set utilities. |
| `js/timers.js` | Wall-clock workout and rest timers. |
| `js/exercise-settings.js` | Per-exercise defaults (rest, weight step, drop settings) and rest precedence. |
| `js/progression.js` | Progression suggestions. |
| `js/records.js`, `js/analytics.js` | Personal records and the Progress dashboard. |
| `js/exercise-catalog.js` | Exercise identity, aliases, muscles and equipment. |
| `js/muscle-analytics.js`, `js/muscle-map-*.js`, `js/anatomy-paths.js` | Muscle volume, recovery and the SVG body map. |
| `js/calendar.js` | Calendar events and adherence. |
| `js/pickers.js`, `js/motion.js`, `js/theme.js`, `js/render.js` | Custom pickers, motion, theming and presentation helpers. |
| `js/i18n.js`, `js/locales/` | Translations. `t("English text")` uses the English text as the key; `fr.js` and `ar.js` register the French and Arabic tables. Also plural forms, `Intl` number and date helpers, and `lang`/`dir` on `<html>`. A word with two meanings needs its own key ("Back" is the muscle; the button is "Back a step"). |
| `js/pwa.js`, `sw.js` | Service worker registration, update checks and the versioned app-shell cache. |

### Persistence

All app data is one snapshot record (`gym-tracker` database, `snapshots/primary`), written atomically. Each write checks a revision in the same transaction, so a stale tab can't overwrite newer data. Finishing a session saves the session, clears its draft and advances the schedule in one transaction. Legacy `ppl-tracker-v1` localStorage is migrated once and kept as a recovery copy.

### The service worker

`sw.js` precaches the app shell into a cache named `gt-shell-<hash>`, where the hash comes from the git blob hashes of every precached file. Installing fetches with `cache: 'reload'` so the HTTP cache can't supply old files. A new worker waits until the user taps **Update now**. The page then reloads on `controllerchange`, when the new worker activates, or after four seconds, whichever comes first.

**After changing any precached file, run `node tests/version-sw.cjs` and commit `sw.js` with your change.** CI runs `--check` and fails on a stale revision.

## Tests

```sh
npm ci
npm run test:regression                   # Node suites
node tests/release-readiness.cjs          # schema parity, README and changelog agree
npx playwright install chromium firefox webkit
npm run test:browser                      # all Playwright projects
npx playwright test --project=chromium    # one project
node tests/pages-smoke.cjs                # the live site
```

Playwright projects: `chromium`, `firefox`, `webkit`, `mobile-chromium` (Pixel 7) and `mobile-webkit` (iPhone 13). Firefox and WebKit run the `@cross-engine` tests, and mobile WebKit runs the `@mobile-webkit` tests. CI fails if a tag selects fewer tests than its minimum.

**The first-run welcome:** a new profile opens on the welcome flow, which covers the app. `playwright.config.cjs` seeds `gt-welcome-v1` through `storageState` so every test starts past it, including tests that call `browser.newContext()`. `tests/browser/onboarding.spec.cjs` clears that state to test the welcome and the tour. `tests/pages-smoke.cjs` taps **Skip setup** on the live site.

**WebKit reloads:** Playwright's WebKit build crashes on a second `page.reload()` after `history.pushState`. Use `reloadPage(page)` from `tests/browser/flow-helpers.cjs` in tests that reload more than once.

## CI

| Workflow | Runs | Checks |
| --- | --- | --- |
| Regression tests | push, PR | Syntax of every module, service worker revision, Node suites, release readiness |
| Browser smoke | push, PR | Playwright in the `mcr.microsoft.com/playwright:v1.56.0-noble` container, one job per project, then a production smoke |
| GitHub Pages production smoke | push, deployment, daily | The live site: content types, offline startup, IndexedDB drafts, update check |

The container tag must match `@playwright/test` in `package.json`. Update both together.

## Releasing

1. Update `CHANGELOG.md` with a `## [vX.Y.Z] — date` section at the top, and the "current release" line in `README.md`. `tests/release-readiness.cjs` checks they agree.
2. Make sure every workflow is green on `main`.
3. Publish: `gh release create vX.Y.Z --target main --title "Gym Tracker vX.Y.Z — …" --notes-file notes.md`.

## Contributing

Keep changes small and focused, add a test for behavior changes, and keep backups at version 4 unless a migration is unavoidable. See [[Backup format]].