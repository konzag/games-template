# Changelog

## [Unreleased]

### Added (CI: SEMGREP-RULE-IDS, Chat 1 2026-12-31 15:25, as invoices-app #250)
- `.semgrep/rules.ids`: the rule id + severity of every rule of the pinned pack (`<pack> <id> <severity>`, sorted; p/default 1074), ids only, no rule text (Semgrep Rules License). `rules.py update` writes it next to `rules.lock`, so the next upstream change shows in the update PR as added / removed / re-graded rules instead of one opaque checksum. `rules.py verify` refuses a `rules.ids` that does not match the pinned pack; `selftest` checks the list. `semgrep-rules-update.yml` stages `rules.ids` with the lock (same change as invoices-app #250: this workflow commits with git, so the file never goes through a command-line argument). A game made from this template keeps both files.

### Changed (CI: Semgrep rules lock, Chat 1 2026-12-29 17:20)
- `.semgrep/rules.lock` `p/default` 1106fd1b… → bd8d20d6…. The upstream pack changed on 2026-12-29 and `rules.py verify` would fail every Security run; a Security run on the pack's update branch gave 0 findings. Signed commit; the bot's unsigned branch commit does not enter.

### Added (TEST-STANDARD v2, test pipeline 2026-11-26)
- `docs/TEST-STANDARD.md`: TEST-STANDARD v2 for games: the five layers (PR, staging, release, prod, night / week),
  100 % of the blocking rows, tier and `safe_on_prod` per row (a game's rows default to `report`, its smoke row is
  `blocking`), the GAME-STANDARD rows of the acceptance suite, quarantine (≤ 14 days, ≤ 3 per game), read-only prod
  rows, rollback without a database (a `SCHEMA` bump is one-way: «no automatic rollback»), same artifact, the
  definition of done for a change and a new game, and what is planned and not live. CLAUDE.md links it.

### Added
- CodeQL (NIGHT-2 item 3, 2026-11-10): `.github/workflows/codeql.yml` (javascript-typescript, which reads the inline
  script of index.html, and actions; buildless, security-extended, GitHub-hosted, actions pinned by SHA) next to
  Semgrep + Gitleaks in ci.yml, so every game made from the template starts with it; `tests/codeql-workflow.spec.ts`.
- Two languages, Greek (default) and English (L1-21, owner decision L3-06): «EL | EN» on the title screen (64 px),
  catalogs `STRINGS.el` / `STRINGS.en` (strict JSON between `/*I18N-CATALOGS*/` markers) in the one inline script,
  `data-i18n` / `data-i18n-attr` in the markup (Greek built-in), `tr()` for the texts the code makes. Order:
  `?lang=` (remembered) > `games.lang` + cookie `lang` (shared by every game of the hub, not in `game.<slug>.v1`) >
  el, never the browser language (no `navigator.languages`); `<html lang>` follows. `tests/i18n.spec.ts` (22 listed: key/placeholder parity,
  every key used, Greek built-in texts, resolution, switcher + reload + cookie, blocked storage, 64 px at 360 px,
  axe in English light/dark); Playwright runs with `locale: 'el-GR'`. Test-count floor 112 -> 134. AST-22.
- GAME-STANDARD v1.3 (§5a): every save carries a `hub` object (`schema`, `completed`, `completedAt`, `milestones`, nothing
  else). A win sets `completed` once; `addMilestone` writes only valid ids, at most 50; an old save loads and gets it at
  the next save, marked completed if it already shows a win; a malformed object is cleaned on load. No new call, no new
  script. `tests/hub-progress.spec.ts`.

### Fixed
- Template shell bugs found by the tests (GAMES-TEMPLATE-T1..T5): T1 the HUD (z-index 30) is above the screen
  overlays, so ⏸ 🔊 🌓 ⛶ 🏠 can be clicked/tapped on title, slots, pause, win and lose; T2 at ≤ 520 px the HUD
  buttons are 56 px and the status line wraps under them (fits 360 px); T3 in portrait on touch the rotate hint
  covers the screen only while playing, on the menus it is a bottom strip that lets taps through; T4 light
  palette for the shell and a 🌓 switch in the HUD (auto → light → dark), stored as `theme` in `game.<slug>.v1`
  (schema stays 1, missing = `auto`); the canvas world keeps its colours; T5 a 401 from `/api/save` locks the
  level B session again (save stays dirty, level A kept), so the slot screen asks for the family PIN.
  The five `test.fail` marks are removed; a new test for the switch raises the floor 86 -> 88.

### Changed
- **CI on every PR** (owner decision D21, rulesets with required checks): `.github/workflows/ci.yml` now runs on
  `pull_request` into staging/main, on `push` to staging/main only (a PR branch commit runs CI once, not twice) and
  on `workflow_dispatch`. Before, CI ran on push only, so a PR whose branch moved through GITHUB_TOKEN showed no
  checks. Job ids / check names stay `test` and `gitleaks`.
  - Tests: new `tests/ci-workflow.spec.ts` (file check, desktop project): triggers and branches, no paths filter,
    workflow name `CI`, required jobs present, unconditioned and keeping their check names, no `${{ }}` inside a
    `run:` script. Red on the old ci.yml. Test-count floor 88 → 94 (`tests/floors.json` + `.coverage-floor`).
- README pass 02 (GAME-STANDARD v1.2 §2a): the README has the tester sections as a skeleton for every new game
  («Οθόνες και ροή», «Αποθήκευση», «Λίστα χειροκίνητων δοκιμών» AST-01..AST-21, «Τι άλλαξε στην τελευταία
  έκδοση», «Γνωστοί περιορισμοί», «Ασφαλής δοκιμή», «Αναφορά προβλήματος»), filled in for the Αστερόσκονη example.
  Issue forms `bug.yml` / `update.yml`, PR template checkbox, `tests/readme.spec.ts` (nine headings in order,
  unique numbered IDs, issue forms, no hostnames/IPs). `GAME-STANDARD.md` synced to v1.2.


## [2026-10-15] v1 (PR #1, release PR #2; UI identity doc PR #3, release PR #4)

### Added
- Template for the family's games (GAME-STANDARD v1): the "Αστερόσκονη" example game in one `index.html`.
- Common shell: title → slots/profile → game → win/lose; always-visible pause, sound, fullscreen and
  back-to-games buttons; keyboard map (arrows/WASD, 1–4, Space, P/Esc, M, F); touch joystick left and
  ability buttons right (≥ 64 px); rotate hint in portrait; auto-pause on hidden tab / lost focus; Web Audio
  sounds and music made in code, started on the first tap; canvas 2D loop with delta time; `CONFIG` at the top.
- Saves: level A on the device (`game.<slug>.v1`, schema version, 3 slots, try/catch) and level B on the hub
  (`/api/save/<slug>/<profile>/<slot>`, family PIN, profiles) with fallback to level A and later sync. Off by
  default (`CONFIG.save.server`).
- Playwright smoke (Chromium, desktop + touch tablet) under the hub's CSP; CI with gitleaks; Dependabot.
