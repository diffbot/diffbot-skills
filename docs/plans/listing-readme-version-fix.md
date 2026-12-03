# Plan: fix stale "latest release" refs in listing docs

## 0. TL;DR

`docs/listing/README.md` said the latest release was `v1.3.0`. The current stable
release is `v1.4.0`. The fix updates two lines in that file: the "Latest release" line and
the awesome-copilot row. The "Latest release" line now also points at GitHub Releases, so
readers can check for anything newer. No other file claims a different "latest" release.
The per-platform pins listed in §1b are submission snapshots and are left alone. **This PR
includes the fix.**

Version confirmed from three sources:

- Tag `v1.4.0` (annotated) points to `4f3814598b338ffde1766a9b511218bf6776924f`.
- The GitHub Release for `v1.4.0` is published: not a draft, not a prerelease.
- All seven `plugin.json` manifests have `"version": "1.4.0"`.
- `CHANGELOG.md` has a `## 1.4.0 - 2026-12-02` entry.

## 1. Inventory

### a. "Latest release" claims that were stale (fixed in this PR)

| File | Was | Now |
| --- | --- | --- |
| `docs/listing/README.md:9` | ``**Latest release:** `v1.3.0` @ `f60776f…` `` | ``**Latest release:** `v1.4.0` @ `4f38145…` (check GitHub Releases for anything newer)`` |
| `docs/listing/README.md:15` (GitHub Copilot row) | "submit from the first tag after `v1.3.0`" | "submit from `v1.4.0` or later". `v1.4.0` is the first tag with the root `plugin.json` the intake requires. |

### b. Older pins in submission snapshots (intentionally unchanged)

The README already says "some per-platform folders still name an older pin". These files
record what was submitted or prepared at the time. Re-pinning them means deciding what to
resubmit, which is outside this cleanup.

- `docs/listing/anthropic/README.md:28`, `handoff.md`, `marketplace-entry.json`,
  `positioning-brief.md`, `community-submission.md:48` all pin `v1.1.0` @ `466f802…`.
- `docs/listing/cortex/handoff.md` and `cortex/README.md:11` pin `v1.1.0`.
- `docs/listing/factory/README.md:36` pins `v1.1.0`.
- `docs/listing/xai/README.md:35` records the submitted pin `c8d410c…` (v1.1.1 + manifest).
  It is a factual record and stays.

### c. Historical or still-correct mentions (leave as-is)

- `CHANGELOG.md` 1.3.0 / 1.2.x entries, plus "the 1.3.0 version are unchanged" in the 1.4.0
  entry. These are history.
- `docs/listing/github/copilot-intake-issue.md:5`: "Do NOT file against v1.3.0". Still correct.
- "As of 1.2.x / 1.3.0" notes in `AGENTS.md`, `docs/CLAUDE.md`, `README.md`, and
  `validation-proof.md`. These are history.
- The root `README.md` install lines already pin `v1.4.0`.
- The `pip install 'diffbot>=…'` floors in skill files are not "latest release" claims.
  They are not touched (no routine floor bumps).

## 2. Recommended fix

Applied in this PR: the two-line update described in §1a. The "check GitHub Releases"
pointer keeps line 9 accurate if someone forgets to update it at the next release. Keeping
the tag and SHA there still gives submitters a concrete pin.

Follow-up worth considering: add "update `docs/listing/README.md` Latest release line" to
the release checklist. Releases ship stable tags directly, not RCs: this repo is not on
npm and nothing depends on it.

## 3. Outward-facing impact

This is an internal docs fix. It files no listing submission, opens no external PRs, and
creates no tag or release. If any listing draft already went out quoting `v1.3.0` as
latest, update it to `v1.4.0` before anything public goes out. For awesome-copilot, the
draft must be `v1.4.0` or later anyway. Nothing was posted as part of this work.

## 4. Open questions for Andrew

- Should the per-platform `v1.1.0` pins (§1b) be refreshed to `v1.4.0` now, or only when
  each catalog is actually (re)submitted? This plan assumes the latter.

## 5. Does this PR include the fix?

Yes: **plan + the trivial fix** (two lines in `docs/listing/README.md`).
