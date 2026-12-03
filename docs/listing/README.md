# Marketplace listing playbooks

Internal docs for getting `diffbot` into each harness's curated catalog.

**Universal install (any Agent Skills harness):** `npx skills add diffbot/diffbot-skills` — see the README Install section. That path does not require marketplace listing.

**Plugin / marketplace install:** native plugin commands and curated catalogs below. Git-based plugin install from this repo also works on every listed platform today.

**Latest release:** `v1.4.0` @ `4f3814598b338ffde1766a9b511218bf6776924f` (check [GitHub Releases](https://github.com/diffbot/diffbot-skills/releases) for anything newer). Some per-platform folders still name an older pin; use the latest release, or the first tag that carries the files a catalog needs (see below), when submitting.

| Platform | Catalog | Submission path | Folder |
| --- | --- | --- | --- |
| Claude Code | `claude-plugins-official` | Partner / curator handoff (no public form) | [`anthropic/`](anthropic/) |
| Grok Build (xAI) | `xai-official` | PR to `xai-org/plugin-marketplace` (remote source, SHA-pinned) | [`xai/`](xai/) |
| GitHub Copilot | `awesome-copilot` | External-plugin intake issue. Needs root `plugin.json`, so submit from `v1.4.0` or later | [`github/`](github/) |
| Snowflake Cortex Code | Official Cortex marketplace | Partner channel (no public PR form) | [`cortex/`](cortex/) |
| Factory (Droid) | `factory-plugins` | PR to `Factory-AI/factory-plugins` | [`factory/`](factory/) |
| Cursor | Cursor Marketplace + cursor.directory | Publish form at cursor.com/marketplace/publish, and repo-URL submit on cursor.directory | [`cursor/`](cursor/) |
| ChatGPT / Codex | OpenAI Plugins Directory | ZIP upload at platform.openai.com/plugins (skills-only; needs a verified publisher) | [`openai/`](openai/) |

Cursor, awesome-copilot, and ChatGPT / Codex are **packaging ready, not yet submitted**.

Manifests in this repo (keep in sync):

| Harness | Path |
| --- | --- |
| Claude Code | `.claude-plugin/plugin.json` |
| Grok Build | `.grok-plugin/plugin.json` |
| Cortex Code | `.cortex-plugin/plugin.json` |
| Copilot / VS Code | `.github/plugin/plugin.json` |
| Factory (Droid) | `.factory-plugin/plugin.json` |
| Cursor Marketplace | `.cursor-plugin/plugin.json` |
| Agent Plugins 1.0.0 (awesome-copilot intake, OpenAI ZIP, Open Plugins directories such as cursor.directory) | `plugin.json` (repo root) |

OpenAI listing fields live in `openai/openai-extension.json` and are merged into `plugin.json` only inside the built ZIP. Root `plugin.json` stays limited to the keys the Agent Plugins schema allows.

No `.mcp.json` ships at any path: the Anthropic directory scans `main` and refuses it (see `AGENTS.md` and [`cursor/`](cursor/)).

Skills auto-discover from `skills/` at the repo root (`diffbot-*` dirs with required `name:` frontmatter for both plugin hosts and `npx skills`). No `skills` path override in any manifest.
