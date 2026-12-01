# Cursor listing: Cursor Marketplace and cursor.directory

**Status: packaging ready, not yet submitted.** Nothing below has been filed.

Cursor can install the skills today without either listing:
`npx skills add diffbot/diffbot-skills -a cursor` (see the README Install section).

## What this repo ships for Cursor

| File | Read by | Notes |
| --- | --- | --- |
| `.cursor-plugin/plugin.json` | Cursor Marketplace | Single-plugin layout from [`cursor/plugin-template`](https://github.com/cursor/plugin-template): the manifest sits in `.cursor-plugin/` at the repo root and there is no `.cursor-plugin/marketplace.json`. Fields: `name`, `displayName`, `version`, `description`, `author`, `license`, `repository`, `homepage`, `keywords`, `logo`. |
| `plugin.json` (repo root) | cursor.directory (Open Plugins auto-detection), awesome-copilot, OpenAI | The [Agent Plugins / Open Plugins](https://open-plugins.com/plugin-builders/specification) 1.0.0 manifest. The schema allows only `$schema`, `name`, `version`, `description`, `author`, `homepage`, `repository`, `license`, `keywords`, `extensions`. |
| `skills/*/SKILL.md` | both | Auto-discovered. No `skills` path field in either manifest. |
| `.claude-plugin/icon.png` | Cursor Marketplace | `logo` points at the existing 1024×1024 icon by relative path. That avoids adding a second image file to `main` (see `AGENTS.md`, image warning). |

No rules (`rules/*.mdc`), agents, commands, hooks, or MCP config ship. The plugin is skills-only on every harness.

Keep `version` and the shared metadata the same as the other manifests. CI checks this: `.cursor-plugin/plugin.json` and `plugin.json` are part of the version check, and the release workflow checks them against the tag.

## Why there is no root `.mcp.json`

The brief asked for a root `.mcp.json` for cursor.directory unless that would break the Anthropic directory listing. Both conditions apply, so none ships:

1. **The Anthropic plugin directory scans `main`, and `.mcp.json` is on its list of refused files** (`AGENTS.md`, "Files outside the allowed types"). Even if a root `.mcp.json` passed the file-type check, Claude Code loads a root `.mcp.json` as part of the plugin. That would add an MCP server to the Claude plugin, which is skills-only on purpose (`docs/CLAUDE.md`).
2. **There is no MCP server to point it at yet.** The only Diffbot MCP server is the remote `diffbot-mcp` deployment, and it is blocked until the production deploy is green again. A config pointing at it would advertise a broken server.

cursor.directory does not need one: it auto-detects components, and a repo with `skills/*/SKILL.md` and no MCP config is a valid skills-only plugin.

**When the remote MCP is ready:** do not add `.mcp.json` (or `mcp.json`) to `main` here. List the MCP server on cursor.directory from the repo that owns it (`diffbot-mcp`). If it must be bundled with these skills, do it on a separate branch or repository that the Anthropic directory does not scan, as the `cowork` branch does for the Cowork bundle. The shape cursor.directory and the Cursor template expect is:

```json
{
  "mcpServers": {
    "diffbot": {
      "url": "https://<remote MCP endpoint>"
    }
  }
}
```

(Cursor's template names the file `mcp.json` inside a plugin folder. Open Plugins uses root `mcp.json`. The cursor.directory README names root `.mcp.json`. Check which name the directory detects at the time of listing.)

## Cursor Marketplace: submission steps

1. Before submitting, check that `main` (or the tag you point Cursor at) has `.cursor-plugin/plugin.json` at the same version as the other manifests, and that the `logo` path resolves.
2. Read the current requirements at https://cursor.com/marketplace/publish. The page renders client-side, so it could not be read during packaging. The checklist below comes from Cursor's official `cursor/plugin-template` README instead:
   - a valid `.cursor-plugin/plugin.json`
   - a plugin name that is unique, lowercase, and kebab-case (`diffbot`)
   - frontmatter metadata (`name`, `description`) in every skill (CI enforces this)
   - a committed logo referenced by relative path
3. Submit the repository link, `https://github.com/diffbot/diffbot-skills`, through the publish page. Use the field values below.
4. After approval, add a Cursor row to the README third-party catalog table with the install path Cursor documents. Do not add the row before approval.

| Field | Value |
| --- | --- |
| Name | `diffbot` |
| Display name | Diffbot |
| Repository | https://github.com/diffbot/diffbot-skills |
| Version | `1.3.0` (or the current manifest version) |
| License | MIT |
| Author | Diffbot (https://diffbot.com) |
| Description | Use the `description` from `.cursor-plugin/plugin.json`. |
| Logo | `.claude-plugin/icon.png` (1024×1024 PNG) |

## cursor.directory: submission steps

cursor.directory itself returned HTTP 429 during packaging. These steps come from its source repo, [`cursor/community-plugins`](https://github.com/cursor/community-plugins). Confirm them on the live site before you submit.

1. Go to the cursor.directory plugin submit page (`/plugins/new`).
2. Sign in with GitHub or Google.
3. Paste `https://github.com/diffbot/diffbot-skills`. Components are auto-detected per the Open Plugins standard: `skills/*/SKILL.md` (found: ten skills), root `.mcp.json` (absent on purpose), `rules/*.mdc`, `agents/*.md`, `hooks/hooks.json`, `.lsp.json` (all absent).
4. Submit. The directory runs an automated security scan (`safe` / `suspicious` / `malicious`). Nothing in the repo runs code, and the only binary is the icon.
5. After it is listed, add the cursor.directory link to the README third-party catalog table.

Data entries are submitted through the website. Do not open a pull request against `cursor/community-plugins`.
