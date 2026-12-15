# Changelog

## Unreleased

## 1.4.1 - 2026-12-15

Version bump to trigger a new Anthropic plugin directory check. Skills and tool behavior are unchanged.

### Changed

- Maintainer docs in `docs/` are shorter and corrected.
- `AGENTS.md`, the README, and the listing docs record that Diffbot is now a Verified organization.

### Removed

- Outdated listing drafts in `docs/listing/`: the Anthropic and Cortex handoff bundles, and the GitHub and Factory marketplace entries.
- `.github/dependabot.yml`. The Anthropic plugin directory refuses the plugin for file-type reasons (LOCAL_CODE_FILE_TYPE), and this file is the suspected cause. The repo has no package dependencies, and Dependabot only bumped GitHub Actions.

## 1.4.0 - 2026-12-02

### Added

- Root `plugin.json` in Agent Plugins 1.0.0 format. The awesome-copilot external-plugin intake requires it. It is also the base of the OpenAI ZIP and what Open Plugins directories (cursor.directory) detect.
- `.cursor-plugin/plugin.json` for the Cursor Marketplace.
- `.github/workflows/openai-plugin.yml`, which builds and checks the skills-only ChatGPT / Codex plugin ZIP and uploads it as an artifact.
- Listing playbooks in `docs/listing/cursor/` and `docs/listing/openai/`. `docs/listing/github/` now matches the current awesome-copilot intake. None of these catalogs has been submitted to.

Skills, tool behavior, and the 1.3.0 version are unchanged. No `.mcp.json` ships (Anthropic directory policy).

## 1.3.0 - 2026-11-17

### Changed

- Built on 1.2.3. Skills still omit `allowed-tools`, and exports stay in `.diffbot/tmp/` in the working directory.
- Install lines require `diffbot>=3.4.0,<4`. 3.1.x and 3.2.x are not new enough.
- The DQL skill states `POST https://kg.diffbot.com/kg/v3/dql` with a JSON body. The token stays the `token` query parameter. GET is the low-level escape hatch. Agents keep using `~/.diffbot/venv/bin/db`.
- Plugin manifests are 1.3.0. Tag this release `v1.3.0`.

There is no npm or PyPI package. The tag-triggered workflow creates the GitHub Release only. Marketplace SHA bumps (xAI and others) stay a separate step.
