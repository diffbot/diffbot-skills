# GitHub Copilot listing: `awesome-copilot`

**Status: packaging ready, not yet submitted.** As of 2026-11-30 there is no Diffbot
entry in `github/awesome-copilot` `plugins/external.json`, no Diffbot path in its tree,
and no issue or PR that mentions Diffbot (checked read-only).

Everything needed to submit `diffbot` to the `github/awesome-copilot` external plugin
marketplace. Copilot can install the plugin from Git today without this listing
(`copilot plugin install https://github.com/diffbot/diffbot-skills.git`).

## What changed since the November draft

The intake process was rechecked against `github/awesome-copilot` `CONTRIBUTING.md` and
`.github/ISSUE_TEMPLATE/external-plugin.yml` on 2026-11-30.

- **A root `plugin.json` in Agent Plugins 1.0.0 format is now a blocking quality gate.**
  Intake checks for "a root `plugin.json` with the required schema and supported fields".
  If legacy manifests such as `.github/plugin/plugin.json` are also present, the root
  manifest wins and the legacy files are not a fallback. This repo now ships that root
  `plugin.json` (same name, version, description, author, license, keywords).
- Skills are linted with `vally lint` for Agent Skills spec compliance. The earlier
  `skill-validator check --plugin` step is gone. Install is smoke-tested via Copilot CLI,
  and the form version is checked against the source manifest.
- The form accepts a ref, a SHA, or both. Supply both.
- Approved issues get re-reviewed every six months.

## The submitted ref must contain the root `plugin.json`

**`v1.3.0` (`f60776f`) predates the root `plugin.json` and would fail the manifest
gate.** Submit against the first release tag cut after this packaging lands on `main`.
Its `plugin.json` version must equal the version entered in the form. Cutting that
release (and any version bump) is a separate step and is not part of this change.

## What to do

1. Cut the release that contains root `plugin.json`, and note its tag and full 40-character SHA.
2. Open the **External plugin submission** issue form at
   https://github.com/github/awesome-copilot/issues/new/choose. Do **not** PR
   `plugins/external.json` directly.
3. Fill the form from **`copilot-intake-issue.md`**, replacing the ref/SHA/version placeholders.
4. Intake automation validates metadata, runs the quality gates (manifest compliance,
   `vally lint`, Copilot CLI install smoke test, version match), and labels the issue:
   - `ready-for-review` → a maintainer decides with `/approve` or `/reject`. On approval,
     automation opens the PR that adds the entry to `plugins/external.json` (expected
     shape: **`marketplace-entry.json`** in this folder, plus `ref`/`sha`).
   - `requires-submitter-fixes` → fix the plugin, edit the issue or comment `/rerun-intake`.
5. Once approved and merged, change the README third-party catalog row to listed.
   The install line is `/plugin install diffbot@awesome-copilot`.

The listing page renders this repo's root `README.md` at the pinned revision. No extra
README is needed.

**Updates:** a new release needs a PR that updates `version`, `ref`, and `sha` in
`plugins/external.json`. Automation runs the same quality gates on it.
