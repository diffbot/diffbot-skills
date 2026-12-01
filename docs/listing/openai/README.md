# ChatGPT / Codex listing: OpenAI Plugins Directory (skills-only)

**Status: packaging ready, not yet submitted.** The publisher has not been verified and no ZIP has been uploaded.

The package follows https://developers.openai.com/plugins ("Package your plugin" and "Upload and submit", read 2026-11-30). It uses the portable **Agent Plugins** layout, which those docs recommend:

```
diffbot-<version>.zip
├── plugin.json        # repo-root plugin.json + extensions.com.openai from openai-extension.json
├── LICENSE
├── assets/logo.png    # copy of .claude-plugin/icon.png (1024×1024)
└── skills/            # the ten diffbot-* skills, unchanged
```

**The package is skills-only.** It includes no `mcp.json`, no apps, and no hooks. The remote MCP half (`diffbot-mcp`) is out of scope until its production deploy is green again. Leave it out. OpenAI does not currently support adding an MCP server to an existing skills-only plugin, so adding the MCP server later means a **new plugin submission**, not an update to this one. Decide on the plugin name with that in mind before the first upload.

## Files

| File | Purpose |
| --- | --- |
| `plugin.json` (repo root) | Package identity: name, version, description, author, license, keywords. Also used by awesome-copilot and Open Plugins directories. Keep it free of OpenAI-specific fields. |
| `docs/listing/openai/openai-extension.json` | The `extensions.com.openai` object: listing text, category, capabilities, URLs, starter prompts, icon paths. It is merged into `plugin.json` only inside the ZIP. |
| `.github/workflows/openai-plugin.yml` | **The build script.** It builds the ZIP, checks it against the documented limits, and uploads it as an artifact. |

### Why the build script is a workflow, not `scripts/build-*.sh`

The Anthropic plugin directory scans `main` and refuses scripts, and any file starting with `#!`, from a non-Verified organization (`AGENTS.md`). A CI script added to `main` was itself refused. The build therefore lives inline in a GitHub Actions workflow (YAML is an allowed type), the same way `ci.yml` keeps its checks inline. The local build below repeats the same commands. Keep the two in step.

## Build the ZIP

**From CI (preferred):** the workflow runs on pull requests that touch `skills/`, `plugin.json`, the icon, or this folder. It also runs on every `v*` tag and on demand (Actions → *ChatGPT / Codex plugin ZIP* → Run workflow). Download the `diffbot-openai-plugin-<version>` artifact. GitHub wraps artifacts in a ZIP of their own, so unzip it once to get `diffbot-<version>.zip`. That inner file is the one you upload.

**Locally** (needs `jq` and `python3`; run from the repo root):

```bash
set -euo pipefail
version=$(jq -r .version plugin.json)
out=dist/openai
stage="$out/diffbot"
rm -rf "$out"
mkdir -p "$stage/assets"
cp -R skills "$stage/skills"
cp LICENSE "$stage/LICENSE"
cp .claude-plugin/icon.png "$stage/assets/logo.png"
jq --slurpfile ext docs/listing/openai/openai-extension.json \
  '. + {extensions: {"com.openai": $ext[0]}}' plugin.json > "$stage/plugin.json"
(cd "$stage" && python3 -m zipfile -c "../diffbot-${version}.zip" plugin.json LICENSE assets skills)
python3 -m zipfile -l "$out/diffbot-${version}.zip"
```

The output is `dist/openai/diffbot-<version>.zip`. `dist/` is gitignored, so never commit the ZIP. The workflow's check step also validates name format, listing-field lengths, icon paths, skill frontmatter (`name` == directory, description ≤ 1024 chars, `diffbot:<skill>` ≤ 64 chars), the absence of MCP and hook files, and ZIP size and entry count.

## Submission checklist

Do these in order. None of them has been done.

### 1. Publisher and access

- [ ] Decide which OpenAI organization owns the listing. Use a Diffbot company org, not a personal account.
- [ ] Complete **business verification** for that org in [organization settings](https://platform.openai.com/settings/organization/general). Every plugin submission must come from a verified individual or organization, and the directory shows the verified identity's name. Do not verify as an individual: it would publish under a person's name.
- [ ] The submitter is an org owner, or has the **Apps Management Write** role.

### 2. Pre-flight on the package

- [ ] Build from a tagged release, so the ZIP's `version` matches a tag. Every later upload needs a new `version` (`plugin_version_unchanged`), and `name` must stay `diffbot` (`plugin_name_mismatch`).
- [ ] Confirm the listing URLs in `openai-extension.json` still resolve and identify Diffbot:
  - `websiteURL` https://www.diffbot.com
  - `supportURL` https://github.com/diffbot/diffbot-skills/issues. Swap this for a Diffbot support page if marketing prefers one. Guideline 2.2 requires a support contact.
  - `privacyPolicyURL` https://www.diffbot.com/company/privacy. Guideline 4.1 requires a published privacy policy for every plugin, even though skills-only validation does not require the field.
  - `termsOfServiceURL` https://www.diffbot.com/company/terms
- [ ] Confirm the `category` (`Data & Analytics`) is offered in the dashboard. Alternatives are `Developer Tools` and `Education & Research`.
- [ ] Re-read [plugin guidelines](https://developers.openai.com/plugins/plugin-guidelines). The display name is plain "Diffbot", with no "Plugin" or "MCP" suffix (guideline 1.3).

### 3. Upload (manual, dashboard)

- [ ] [Plugins](https://platform.openai.com/plugins) → **Upload new or existing plugin** → choose the verified **Developer identity** → **Upload plugin** → `diffbot-<version>.zip`.
- [ ] **Metadata & Skills**: wait for the checks to finish. Use **Copy issues**, fix the problems here (in `openai-extension.json`, `plugin.json`, or the skills), rebuild, and use **Upload plugin to fix issues**.
- [ ] Wait for the required skill scans to finish. They can take up to 2 hours.

### 4. Review and publish

- [ ] **Submit for review**, then complete the policy attestations. Skills-only plugins need no MCP test cases or demo recording.
- [ ] Track progress under **Review status**. Feedback arrives by email. To appeal a rejection, reply to that email.
- [ ] Approval does not publish the plugin. Open the approved version and select **Publish plugin** when ready.
- [ ] After publishing, add a ChatGPT / Codex row to the README third-party catalog table with the directory link.

## Known review risk

The skills drive the local `db` CLI (`~/.diffbot/venv/bin/db`) and read a token from `~/.diffbot/credentials`. That works in Codex, which runs local commands. In a ChatGPT surface that cannot run local commands or reach PyPI, a skill stops at its CLI check and shows the install line. The `longDescription` states this requirement. Reviewers may still treat it as a limitation. If they do, the fix is the remote MCP plugin, submitted as a new plugin once `diffbot-mcp` is deployable. Do not work around it by bundling the CLI: that is the `cowork` branch's job, and a bundled CLI cannot live on `main`.
