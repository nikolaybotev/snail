# intent.md — imapflow GHSA upgrade

| | |
|---|---|
| Author | Snail maintainers |
| Captured | 2026-11-30 |
| Status | Draft |
| Stage | 1 · Plan |
| Feeds | [spec.md](spec.md) → [plan.md](plan.md) |
| Model | small intent |
| Builds on | — |

## Problem

Snail depends on imapflow through `package.json` (`"imapflow": "^1.3.1"`) and locks **1.7.8** in `package-lock.json`. That version is inside the affected range for [GHSA-g78f-3cr8-fhw5](https://github.com/postalsys/imapflow/security/advisories/GHSA-g78f-3cr8-fhw5): a **moderate** denial-of-service when a malicious or compromised IMAP server returns crafted `SEARCH` or `FETCH BODYSTRUCTURE` answers that allocate unbounded heap outside imapflow’s tokenizer caps. The advisory lists patched versions **2.12.0** and later.

Staying on 1.7.8 leaves every Snail process that opens a real IMAP session exposed to process-aborting out-of-memory from server-controlled responses on ordinary `.search()` or `.fetch()` paths inside the library. Snail does not implement its own IMAP parser; it trusts imapflow for connect, mailbox selection, per-UID fetch, and IDLE.

## Proposed outcome

Depend on **imapflow 2.12.0 or later** (lockfile resolves to a patched release). Adapt Snail and its tests to the **1.x → 2.x** breaking surface so runtime behavior matches today: multi-account IDLE, exists-driven fetch, catch-up, durable notify, and every prohibition in `AGENTS.md` stay true. The advisory no longer applies to the locked dependency.

The build phase ships on the next **patch** tag after merge (`v0.1.12` is the current tag). **GitHub Release notes** for that tag call out the imapflow major-version bump. No new config key. Release artifacts stay usable on **macOS and Linux**. This spec pull request does not merge, because every squash-merge to `main` publishes the next patch.

## Affected users and systems

- **Users:** anyone running Snail against an IMAP server they do not fully control (typical mail hosting).
- **Systems:** `package.json`, `package-lock.json`, `snail.js` (`createImapFlowClient` and IMAP adapter), `src/supervisor.js`, IMAP-related tests and harnesses, CI (`test`, `javascript`), release workflow and generated release notes, install docs that mention the dependency stack.

## Constraints and principles

- **Small intent:** follow the ai-native SDLC; this thread is spec-only (no `plan.md`, no code in this pull request).
- The spec wins over a later plan. No behavior in `AGENTS.md` prohibitions may regress.
- No new config key for imapflow version, timeouts, or parser limits.
- No `release:minor` or `release:major` on the build pull request.
- Public repo text stays generic: no personal names, emails, hostnames, or machine paths.
- This pull request must **not merge**; merging would publish `v0.1.13` without the fix.
- No deploy or release publish from this pull request.

## Open questions (carried into spec.md)

1. Exact code and test edits required for 2.x API or packaging differences — to be discovered in plan/build against a locked **≥ 2.12.0** tree.

## Original prompt (verbatim)

> Write only the spec for a small Snail intent: upgrade imapflow off GHSA-g78f-3cr8-fhw5. Do not write plan.md or code. Do not merge.
>
> Repo: https://github.com/nikolaybotev/snail, branch from current main. Read the installed ai-native-sdlc skill and follow its spec template. Also read AGENTS.md and REVIEW.md. Read /cursor/stores/bc-f079d122-ca2f-512a-8a00-2445a0e2928b/personal-data.md and /cursor/stores/bc-f079d122-ca2f-512a-8a00-2445a0e2928b/review-and-merge.md. Do not copy either file, or any personal name, email, hostname, or machine path, into the repo or the PR. Public text stays generic and author-agnostic.
>
> New folder intent/imapflow-upgrade/. This first pull request contains intent.md and spec.md only if the skill's small-intent spec phase includes the intent record; otherwise spec.md only. Do not edit other intent folders. Do not write plan.md.
>
> Facts to lock, checked by you against the repo and the advisory, with no host names:
> - Snail currently pins imapflow 1.7.8. Advisory GHSA-g78f-3cr8-fhw5 (moderate, denial of service from a malicious IMAP server) is fixed in imapflow 2.12.0: https://github.com/postalsys/imapflow/security/advisories/GHSA-g78f-3cr8-fhw5
> - Outcome: depend on imapflow 2.12.0 or later, and adapt Snail to breaking changes in the 1.x to 2.x jump, so behavior stays the same and the advisory no longer applies.
> - The release must work on macOS and Linux. Release notes must call out the imapflow major-version change. No new config key. No deploy from this PR.
> - Every squash-merge to main publishes the next patch (v0.1.12 is the current tag). This spec PR must stay unmerged. Say that. Do not add release:minor or release:major.
>
> Open one pull request against main. In the PR body, say this is spec only and must not merge. Request review from GitHub user nikolaybotev-bloom (cc). If the reviewer request is refused, post a comment that cc's @nikolaybotev-bloom and says the PR is for their awareness. Do not use BLOOM_GH_TOKEN. Do not review the PR yourself and do not merge it.
>
> Report the PR URL and the full head SHA. Stay available for revisions.