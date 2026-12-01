<!--
  Draft for the awesome-copilot "External plugin submission" issue form.
  File at: https://github.com/github/awesome-copilot/issues/new/choose
  Do NOT PR plugins/external.json directly. Use the issue form.
  Do NOT file against v1.3.0: it predates the root plugin.json the intake gate requires.
-->

# [External Plugin]: diffbot

## Form fields

| Field | Value |
| --- | --- |
| Plugin name | `diffbot` |
| Short description | Structured web knowledge for agents: query Diffbot's Knowledge Graph (organizations, people, places, news, deals) with DQL, plus web search, page extraction, entity resolution, and crawling. |
| GitHub repository | `diffbot/diffbot-skills` |
| Plugin path inside the repository | *(leave empty: repository root)* |
| Ref to review | `<first release tag with root plugin.json>` |
| Commit SHA to review | `<full 40-character SHA of that tag>` |
| Version | `<version in that tag's plugin.json>` |
| License identifier | `MIT` |
| Author name | `Diffbot` |
| Author URL | `https://diffbot.com` |
| Homepage URL | `https://docs.diffbot.com/docs/getting-started-with-diffbot` |
| Keywords | `web-knowledge`, `structured-data`, `dql`, `knowledge-graph`, `entity-search`, `company-research`, `developer-tools` |

Keywords must be lowercase and hyphenated. They match `plugin.json`.

## Additional notes for reviewers

> Skills-only plugin: ten Agent Skills under `skills/`, no agents, hooks, MCP config,
> or scripts. Root `plugin.json` is Agent Plugins 1.0.0. `.github/plugin/plugin.json`
> carries the same metadata for older VS Code/Copilot builds.
>
> Skills are prefixed `diffbot-` for flat-namespace collision safety: `diffbot-dql`,
> `diffbot-news`, `diffbot-organizations`, `diffbot-people`, `diffbot-places`,
> `diffbot-deals`, `diffbot-web-search`, `diffbot-extract`, `diffbot-entities`,
> `diffbot-crawl`.
>
> Paid service: the skills call the Diffbot API through the `diffbot` CLI
> (`pip install 'diffbot>=3.4.0,<4'` into `~/.diffbot/venv`), and they need a Diffbot API
> token. A free tier is available at https://app.diffbot.com/get-started/. The skills never install
> software or write credentials. If the CLI is missing, they stop and show the user the
> install line. The install smoke test needs no token. Invoking a skill without one
> stops at the credentials check.
>
> `diffbot-people` covers only people with a public online professional presence. It is
> not a people-finder.

## Submission checklist (form checkboxes)

- [ ] The plugin lives in a public GitHub repository. (`diffbot/diffbot-skills` is public.)
- [ ] The ref and/or SHA is immutable (release tag + full SHA), not a branch.
- [ ] The submission follows awesome-copilot's contribution, security, and responsible AI
      policies. Read the paid-services guidance first:
      https://github.com/github/awesome-copilot/discussions/968
- [ ] The plugin is not already listed. (None was listed as of 2026-11-30. Re-check before filing.)

## Pre-flight (in this repo, at the tag being submitted)

- [ ] Root `plugin.json` exists, has the Agent Plugins `$schema`, and has no other top-level keys (CI checks this)
- [ ] `plugin.json` `version` == form version == every other manifest (CI checks this)
- [ ] Every `skills/*/SKILL.md` has `name` == directory and a non-empty `description` (CI checks this)
- [ ] `copilot plugin install https://github.com/diffbot/diffbot-skills.git` installs ten skills
