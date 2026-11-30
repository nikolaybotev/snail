# spec.md — imapflow GHSA upgrade

| | |
|---|---|
| Derived from | [intent.md](intent.md) (2026-11-30) |
| Status | Draft 1 |
| Stage | 2 · Design |

## 1. Summary

Snail’s lockfile resolves **imapflow 1.7.8**. [GHSA-g78f-3cr8-fhw5](https://github.com/postalsys/imapflow/security/advisories/GHSA-g78f-3cr8-fhw5) (moderate) documents denial-of-service via unbounded allocation on hostile IMAP `SEARCH` and `FETCH BODYSTRUCTURE` responses on versions **≤ 2.11.0**; **2.12.0** patches it. Snail uses imapflow for TCP/TLS IMAP, `mailboxOpen`, per-UID `fetchOne` with `source`, and `idle()` beside an adapter that unblocks on the `exists` event (`snail.js` `createImapFlowClient`, `src/supervisor.js` account loop).

This change upgrades the dependency to **2.12.0 or later** and adapts call sites and tests to **imapflow 2.x** so observable behavior matches the current product. The locked version must sit on a patched release so the advisory no longer applies. The later build merge publishes the next patch after **`v0.1.12`** (current tag), with **GitHub Release notes** that state the imapflow **1.x → 2.x** dependency jump. **This intent pull request stays unmerged**, because squash-merge to `main` triggers the release workflow and the next patch tag.

## 2. Goals and non-goals

**Goals**

- G1. `package-lock.json` resolves **imapflow ≥ 2.12.0**. `npm ci` and `npm test` succeed on the supported Node engine (`package.json` `engines.node` is `>=26 <27`; imapflow 2.x requires Node **≥ 20**).
- G2. After upgrade, Snail preserves every runtime guarantee in `AGENTS.md` **Prohibitions** and the IMAP paths covered by existing tests (IDLE/`exists`, catch-up, one UID at a time, no mailbox held in memory, BigInt coercion at the adapter, notify durability, per-account isolation).
- G3. Production `createImapFlowClient` keeps today’s constructor options: host, port, `secure` from `tls === 'on'`, auth, `logger: false`, `disableAutoIdle: true`, `maxIdleTime: IDLE_REFRESH_MS` (`snail.js` lines 172–179), with the same optional third-argument overrides for harness tests (`maxIdleTime`, `socketTimeout` only).
- G4. The build-phase squash-merge that carries the upgrade, with **neither** `release:minor` **nor** `release:major`, publishes the next patch (after `v0.1.12`, that is **`v0.1.13`** unless a newer patch tag exists when it merges). **GitHub Release notes** for that tag explicitly mention upgrading imapflow from **1.x to 2.x** (security fix for GHSA-g78f-3cr8-fhw5).
- G5. Release tarball and documented install path remain valid on **macOS and Linux** (same `scripts/build.sh` layout, service wrapper, and Node requirement).

**Non-goals**

- A new config key for imapflow version, parser caps, or timeouts.
- Changing notifier payload shape, portable-mail intents, or unrelated dependencies.
- Editing other `intent/` folders in the spec or build pull requests except this folder’s `plan.md` when the plan phase starts.
- Running deploy or publishing a release from **this** spec pull request.
- Adding `release:minor` or `release:major` to the build pull request.
- Treating the advisory as reason to add Snail-side IMAP response parsing or caps beyond what imapflow 2.12+ provides.

**Release phasing.** This document is **spec-only**. `plan.md` and code land in a **later** pull request. This pull request **must not merge**; merging it would publish a patch tag that does not contain the upgrade. The build phase is one release (`v0.1.13` or the next patch at merge time) unless the default branch already has a higher patch tag.

## 3. Principles

- P1. **Trust boundary:** Snail connects to user-configured IMAP servers. Closing GHSA-g78f-3cr8-fhw5 means depending on a **patched imapflow**, not reimplementing tokenizer logic in Snail.
- P2. **Spec over plan:** Locked decisions here are not reopened in build without amending this file in the same commit as code.
- P3. **Behavior preservation:** Upgrade is a dependency bump plus the minimum adapter and test edits required for 2.x; not a feature change.
- P4. **No secrets on the wire Snail invents:** Notifier metadata-only and config hygiene rules in `AGENTS.md` are unchanged.
- P5. **Generic public text:** Examples use placeholders only (`imap.example.com`, `you@example.com`).

## 4. Users and scenarios

An operator runs Snail on Linux or macOS with Node 26 against a normal provider IMAP server. Accounts IDLE, save new mail to disk, and wake notifiers with metadata only, as today.

An operator points Snail at a **hostile** server. With imapflow **≥ 2.12.0**, crafted `SEARCH` / `BODYSTRUCTURE` answers must not reproduce the uncatchable heap out-of-memory described in GHSA-g78f-3cr8-fhw5 on the locked library version (advisory verification belongs on imapflow; Snail’s obligation is to ship the patched version).

CI runs `npm ci` and `npm test` with the new lockfile. Required checks `test` and `javascript` pass. The harness and mocked-imapflow unit tests still cover exists-driven pickup and BigInt coercion.

After the build merge, installing from the published tarball on macOS or Linux and running `npm ci` inside the tree yields the same Snail behavior with imapflow 2.x.

## 5. Functional requirements

- FR1. **Advisory and version floor.** GHSA-g78f-3cr8-fhw5 lists affected versions **≤ 2.11.0** and patched **2.12.0**. Snail’s declared dependency and lockfile must resolve **imapflow ≥ 2.12.0** (latest compatible 2.x at build time is acceptable if still ≥ 2.12.0).
- FR2. **Current pin (checked).** On `main`, `package.json` has `"imapflow": "^1.3.1"`. `package-lock.json` resolves `imapflow-1.7.8.tgz`. Snail does not import `imapflow/lib/*` in production code; only `require('imapflow')` in `snail.js` and tests. imapflow **2.0.0** breaking changes relevant here: **Node ≥ 20**; published entry is `dist/cjs` / `dist/esm`, not a top-level `lib/` tree (deep `imapflow/lib/*` imports may still work via export map but Snail production code does not rely on them).
- FR3. **Adapter surface to keep.** `createImapFlowClient` continues to expose: `connect`, `mailboxOpen` (returns coerced numeric `uidValidity` / `uidNext`), `fetchOne` (UID fetch with `envelope` and `source`, mailparser path unchanged), `idle()` (listener on `exists` before `client.idle()`, reject on `close` / `error`, ignore `idle()` fulfillment per `intent/idle-exists/`), `cancelIdle()` (uses `client.preCheck()` when present — still present in imapflow 2.12.2), `logout`, `close`. `IDLE_REFRESH_MS` export unchanged unless 2.x forces a different necessary value (if so, amend spec in the same commit).
- FR4. **Supervisor loop.** `src/supervisor.js` continues to use the adapter only; no new mailbox-in-memory holding; catch-up, `raceIdle`, keepalive, and sync-one-UID behavior unchanged at the observable level.
- FR5. **Tests.** All existing tests pass without weakening assertions. Any mock imapflow stubs updated for 2.x export shape. Harness cases that capture constructor options or construct `ImapFlow` directly keep validating production idle options (`disableAutoIdle`, `maxIdleTime`) where they do today.
- FR6. **Release notes.** The build pull request adds a **Release notes** section (or equivalent) that the release workflow will surface: state that Snail upgraded **imapflow from 1.x to 2.x** and cite GHSA-g78f-3cr8-fhw5 as the reason. `.github/workflows/release.yml` uses `generate_release_notes: true`; the build phase must ensure the merged release body **includes** that major-version sentence (supplement generated notes in the PR that publishes the tag if needed).
- FR7. **Platforms.** `bash scripts/build.sh` with `VERSION` set still produces `dist/snail-<tag>.tar.gz` and SHA256SUMS. Documentation does not claim a new OS or Node requirement beyond what `package.json` already states.
- FR8. **Config.** No new TOML/JSON key. Operators need not change config for the upgrade.
- FR9. **Labels.** The build pull request carries neither `release:minor` nor `release:major`.
- FR10. **Spec pull request.** Files in this pull request are only `intent/imapflow-upgrade/intent.md` and `intent/imapflow-upgrade/spec.md`. No `plan.md`, no application code, no lockfile change on this branch.

## 6. Acceptance criteria

| ID | Criterion | Check |
|---|---|---|
| AC1 | Lockfile resolves `imapflow` version **≥ 2.12.0**. | Inspect `package-lock.json` `node_modules/imapflow.version` after build merge. |
| AC2 | `npm test` exits 0. | CI job `test` and local `npm test`. |
| AC3 | CodeQL `javascript` completes successfully. | CI job `javascript`. |
| AC4 | `bash scripts/build.sh` with `VERSION=v0.0.0-test` succeeds. | Local or CI step before release. |
| AC5 | GitHub Release for the published patch tag mentions imapflow **1.x → 2.x** and GHSA remediation. | Human read of release body after build merge. |
| AC6 | No new config key in `snail.example.toml` or config schema. | Diff inspection. |
| AC7 | This spec-only pull request is **not** merged until superseded by an explicit owner decision to fold spec into a combined PR; default is **leave open**. | Process (stated in PR body). |

## 7. Design decisions

**D1 — Floor at 2.12.0, not merely 2.0.0.** GHSA-g78f-3cr8-fhw5 is patched in **2.12.0**. Snail must not stop on an intermediate 2.x that remains listed as affected (≤ 2.11.0). Checked 2026-11-30 on the advisory page and npm `imapflow@2.12.2` pack layout.

**D2 — Patch release only.** Dependency security fix does not change Snail’s user-visible API or config. The build pull request uses default patch bump (`scripts/release-version.sh` when neither `release:minor` nor `release:major`). Rejected: minor/major labels for a library major that is internal to Snail’s distribution.

**D3 — Preserve adapter contract, adapt to 2.x packaging.** imapflow 2.x keeps `ImapFlow`, `connect`, `mailboxOpen`, `fetchOne`, `idle`, events (`exists`, `close`, `error`), and `preCheck` for breaking IDLE (verified in `imapflow@2.12.2` `dist/cjs/imap-flow.js`). If build discovers a type-only or optional API drift, fix tests and JSDoc imports without changing supervisor semantics. Rejected: vendoring imapflow or pinning below 2.12.0.

**D4 — Keep production idle options as on current main.** `createImapFlowClient` sets `disableAutoIdle: true` and `maxIdleTime: IDLE_REFRESH_MS` (`4 * 60 * 1000`). This upgrade does not re-litigate `intent/auto-idle/`; it carries forward whatever idle options production uses at build time. Rejected: removing `maxIdleTime` as part of the security bump alone.

**D5 — Spec PR stays unmerged.** Checked 2026-11-30: latest semver tag on the repo is **`v0.1.12`**. `.github/workflows/release.yml` runs on push to `main` and tags the next patch when a squash-merge lands without conflicting release labels. Merging this spec-only pull request would publish **`v0.1.13`** without code. The build pull request that changes `package.json` is the merge that should publish the security release.

**D6 — Release notes are explicit about the major dependency jump.** Consumers who audit dependencies should see imapflow 2.x called out even though Snail’s version stays patch-level. The release workflow auto-generates notes from commits; the build pull request author ensures the merged release body still states the **imapflow 1.x → 2.x** upgrade and GHSA fix (FR6).

## 8. Open questions

None that block plan/build. If imapflow 2.x changes default timeouts or idle behavior in a way that revives `Socket timeout` on the production options in D4, the build phase must either adjust options within FR3’s override rules or stop and amend this spec — not ship a regression.

## 9. What was checked

Checked 2026-11-30. No live IMAP server was contacted.

- `package.json` and `package-lock.json` on `main`: imapflow **1.7.8** lock.
- Git tag `v0.1.12` is the latest `v0.1.*` tag (`git tag -l 'v0.1.*' | sort -V`).
- Advisory [GHSA-g78f-3cr8-fhw5](https://github.com/postalsys/imapflow/security/advisories/GHSA-g78f-3cr8-fhw5): affected ≤ 2.11.0, patched 2.12.0, moderate DoS.
- imapflow [CHANGELOG](https://github.com/postalsys/imapflow/blob/master/CHANGELOG.md) **2.0.0**: Node ≥ 20; `lib/` not published at package root (use package exports).
- `imapflow@2.12.2` npm pack: `main` `dist/cjs/imap-flow.js`, `engines.node` `>=20.0.0`, `preCheck` / `disableAutoIdle` / `maxIdleTime` present in published CJS build.
- `snail.js` `createImapFlowClient` (lines 156–322) and `src/supervisor.js` IMAP usage: adapter indirection, no direct deep lib imports.
- `.github/workflows/release.yml` and `scripts/release-version.sh`: patch publish on merge without `release:minor` / `release:major`.