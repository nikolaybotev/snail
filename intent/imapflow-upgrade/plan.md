# plan.md — imapflow GHSA upgrade

| | |
|---|---|
| Implements | [spec.md](spec.md) Draft 1 |
| Status | Draft 1 |
| Stage | 3 · Build |
| Model | small intent (Composer 2.5 for build and review threads unless the intent names another model) |

Spec wins. An amendment that keeps the goals is written into the spec in the same commit, and the coverage row moves in that commit. An amendment that drops a goal is a cut. A procedure fix that does not contradict the spec is recorded in the plan only.

This file is the draft. Do not start the build phase from the pull request that only adds `intent/imapflow-upgrade/plan.md`. That pull request targets `cursor/imapflow-upgrade-spec-767c` and must not merge to `main`. The spec-only pull request on that branch stays unmerged to `main` as well (D5): every squash-merge to `main` publishes the next patch after `v0.1.12` without waiting for the dependency upgrade.

## Stops

None that block the build phase today.

If `npm test` or a harness run against imapflow **≥ 2.12.0** shows `imap disconnected: Socket timeout` on the production options in spec D4 (`disableAutoIdle: true`, `maxIdleTime: IDLE_REFRESH_MS`), stop and amend [spec.md](spec.md) in the same commit as any option change. Do not ship a regression (spec §8).

If the locked imapflow version would remain **≤ 2.11.0**, stop. The advisory still applies (FR1, D1).

## Build gate

1. A fresh-context review reads `spec.md` against [intent.md](intent.md). It does not edit.
2. Apply the findings that are right. Re-check any external fact the review disputes.
3. A fresh-context review reads this `plan.md` against the spec. It does not edit.
4. Apply those findings the same way.
5. Start Phase 1 only after both reviews are applied and the owner says to build.

Phase 1 is one branch and one pull request (application code and lockfile). Squash-merge it only when the required checks `test` and `javascript` have succeeded (AGENTS.md). A cancelled check has not succeeded. Do not use an admin override. Do not add `release:minor` or `release:major` (FR9, D2). That merge to `main` is the publish that should ship imapflow **≥ 2.12.0** (D5, G4).

## Acceptance-criteria coverage

| AC | Check | Phase |
|---|---|---|
| AC1 | `node -pe "require('./package-lock.json').packages['node_modules/imapflow'].version"` is **≥ 2.12.0` | 1 |
| AC2 | `npm test` exits 0 | 1 |
| AC3 | CI job `javascript` (CodeQL) succeeds | 1 |
| AC4 | `VERSION=v0.0.0-test bash scripts/build.sh` succeeds | 1 |
| AC5 | GitHub Release body for the published patch tag states **imapflow 1.x → 2.x** and GHSA-g78f-3cr8-fhw5 | 1 (owner read after merge; build PR body carries the sentence for release workflow) |
| AC6 | Diff shows no new config key in `snail.example.toml` or config parsing | 1 |
| AC7 | Spec-only pull request on `cursor/imapflow-upgrade-spec-767c` stays unmerged to `main` until an explicit owner decision | — (process; this plan pull request does not change that) |

## Phase 1 — imapflow 2.12+ and adapter compatibility

Files: `package.json`, `package-lock.json`, `snail.js`, `src/supervisor.js` (only if 2.x forces an adapter-only fix), `test/idle-exists-runner.js`, `test/idle-exists.test.js`, `test/imap-client-ac6-runner.js`, `test/imap-client.test.js`, `test/imap-harness.test.js`, any other test files that mock or construct `ImapFlow`, optional `AGENTS.md` if commands or pitfall text changes (not expected), build pull request description (Release notes section for FR6)

1. **Dependency floor (FR1, G1, D1).** In `package.json`, declare imapflow so `npm ci` resolves **≥ 2.12.0** (for example `"imapflow": "^2.12.0"`). Run `npm install` and commit the lockfile. Confirm `package-lock.json` `node_modules/imapflow.version` is **≥ 2.12.0**, not merely 2.0.x–2.11.x.
2. **Discover breakage.** Run `npm ci` and `npm test`. Record failures. imapflow **2.x** publishes from `dist/cjs` (FR2); Snail production code already uses `require('imapflow')` inside `createImapFlowClient` (`snail.js`). Do not add `imapflow/lib/*` imports. If tests patch `require` for `'imapflow'`, keep stubs compatible with the package export shape.
3. **Preserve the adapter contract (FR3, G3, D3, D4).** Keep `createImapFlowClient` exposing `connect`, `mailboxOpen` (numeric `uidValidity` / `uidNext`), `fetchOne` (`envelope` + `source`, mailparser path unchanged), `idle()` (`exists` before `client.idle()`, reject on `close` / `error`, ignore `idle()` fulfillment per `intent/idle-exists/`), `cancelIdle()` (`preCheck` when present), `logout`, `close`. Production constructor options stay: host, port, `secure` from `tls === 'on'`, auth, `logger: false`, `disableAutoIdle: true`, `maxIdleTime: IDLE_REFRESH_MS`. The optional third argument for harness/tests may override only `maxIdleTime` and `socketTimeout` (FR3). Leave `IDLE_REFRESH_MS` exported unless 2.x requires a different value; if it does, amend spec in the same commit (spec §8).
4. **Supervisor unchanged at the observable level (FR4).** `src/supervisor.js` keeps using the adapter only: no mailbox held in memory, catch-up, `raceIdle`, keepalive, one-UID sync, per-account isolation, and every `AGENTS.md` prohibition. Touch `supervisor.js` only if 2.x exposes a bug through the adapter boundary.
5. **Tests and harness (FR5).** Fix mocks and `installImapFlowOptionsCapture` in `test/imap-harness.test.js` so they still validate `disableAutoIdle` and `maxIdleTime` where tests do today. Keep `test/idle-exists.test.js`, `test/imap-client.test.js`, and supervisor tests at the same assertions—no weakened AC1–AC3 / AC6 coverage. Do not edit other `intent/` folders except this folder’s `plan.md` when recording departures.
6. **Release notes and patch publish (FR6, G4, D2, D6).** The Phase 1 pull request body includes a **Release notes** section (or equivalent) with an explicit sentence that Snail upgraded **imapflow from 1.x to 2.x** for [GHSA-g78f-3cr8-fhw5](https://github.com/postalsys/imapflow/security/advisories/GHSA-g78f-3cr8-fhw5). `.github/workflows/release.yml` uses `generate_release_notes: true` and appends build metadata; ensure the merged release still contains that major-version sentence (supplement in the PR description if generated notes omit it). Neither `release:minor` nor `release:major` on the build pull request.
7. **Platforms and config (FR7, FR8, G5).** Run `VERSION=v0.0.0-test bash scripts/build.sh`. Do not add a TOML/JSON config key. Do not change Node `engines` beyond what `package.json` already states (`>=26 <27` satisfies imapflow’s Node **≥ 20**). Do not run deploy from the build pull request.
8. **Compliance.** Do not copy owner-specific names, emails, hostnames, or machine paths into repo text. Examples stay `imap.example.com` and `you@example.com`.

DoD: `npm ci` and `npm test` exit 0; `VERSION=v0.0.0-test bash scripts/build.sh` succeeds; AC1 and AC6 hold on the branch; required CI checks `test` and `javascript` are green on the build pull request.

The phase pull request has neither `release:minor` nor `release:major`. Squash-merge it to `main` when `test` and `javascript` are green. That merge publishes the next patch after **`v0.1.13`** (or the next patch tag at merge time if `main` already advanced) and is the release that must ship imapflow **≥ 2.12.0** (D5).

### Build notes (Phase 1)

- **2026-11-30:** Locked **imapflow 2.12.2** (`^2.12.0` in `package.json`). `npm test` (173 tests) and `VERSION=v0.0.0-test bash scripts/build.sh` passed with no application-code edits; production already used `require('imapflow')` only.

## Publishing wait

Snail’s `release` workflow runs on push to `main`. Only the Phase 1 squash-merge that includes the lockfile upgrade should be the push that publishes the security patch (D5). This plan pull request and the spec-only pull request on `cursor/imapflow-upgrade-spec-767c` must not merge to `main` before that build.