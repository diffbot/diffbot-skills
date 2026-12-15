# diffbot-skills

A multi-tool agent plugin that ships ten Diffbot skills (DQL-led structured web
knowledge). Skills-only — no commands/, no .mcp.json.

Distributed two ways from the same `skills/` tree:

1. **`npx skills`** — harness-agnostic install into each agent's skills directory
2. **Plugin manifests** — marketplace / native plugin install on Claude Code, Grok Build,
   Copilot, Cortex Code, and Factory (Droid)

The Anthropic plugin-directory criteria this repo must meet — what the directory
refuses, what it only warns about — are described in [`AGENTS.md`](../AGENTS.md) at the
repo root. Read it before changing anything on the plugin surface.

## Skill layering

`diffbot-dql` is the general-purpose escape hatch — powerful but too broad for
most agents to route to correctly. Five use-case skills sit on top of it, each
pinning an entity type and pre-selecting the levers for that shape:

| Skill | Type | Baked-in defaults |
| --- | --- | --- |
| `diffbot-news` | `Article` | `sortBy:date` unless the user names a sort; a date window does not switch it off (matches `diffbot-mcp` `search_news`) |
| `diffbot-organizations` | `Organization` | `categories.name` first; singular `location` = HQ |
| `diffbot-people` | `Person` | `employments.{…}` co-constraint is mandatory; `revSortBy:importance` |
| `diffbot-places` | `Place` + `City`/`Subregion`/`Region`/`Country` | narrowest subtype; no sort unless the ordering is the question |
| `diffbot-deals` | `Investment` / `Transaction` | newest first by default (`revSortBy:investment.date`); routes to `Organization.investments` / `.acquiredBy` when the filter is industry or M&A |

**organizations vs deals is settled by row shape**, not by subject matter: rows of
companies → `diffbot-organizations`; rows of transactions/investments/deals →
`diffbot-deals`. Both query the same `acquiredBy` and `investments` fields, so the
overlap is real and the descriptions of both skills state the rule explicitly. Don't
"fix" the apparent duplication by giving M&A wholly to one of them.

The row-shape rule stays in every description, but descriptions must not name the other
skill ("…use `diffbot-deals`"). Smaller models keyword-match on the competitor's name and
route to it.

Keep `diffbot-dql` as-is: the layered skills reference it for anything outside
their shape (products, patents, job posts, facets beyond the documented cases).
Its description deliberately makes the weakest claim of the ten — no `MUST USE` —
so it loses every routing contest against a specific skill.

`diffbot-people` owns `type:Person`; `diffbot-dql` no longer mentions people in its
description or triggers. Don't add them back.

`diffbot-people` states in its description, its intro, and a closing section that
coverage is **public online professional presence only** — the KG is built from the
public web and does not surface people who haven't published themselves. Keep all three:
the skill must not read as a people-finder, absence of a person must never be reported
as a factual negative, and person counts are a floor, not a census. This is a scope and
privacy boundary, not filler — don't trim it for length.

Their DQL guidance is verified against the live KG — including the traps
(`investee.categories` doesn't exist, unknown field paths are silently ignored and
return the unfiltered count, `type:Acquisition` records are name-only stubs,
`Person.employments` conditions inflate ~9x without a `{}` co-constraint,
`Person.descriptors` is unpopulated).

**Don't add a sort unless the ordering is the question.** For non-Article types the
default ranking already encodes relevance/prominence, and an explicit sort overrides it
— measurably for the worse (`homepageUri:"openai.com"` unsorted → OpenAI; with
`revSortBy:nbEmployees` → "OpenAI for Developers"). Articles and deals are the deliberate
exceptions: `diffbot-news` defaults to `sortBy:date` and `diffbot-deals` to
`revSortBy:investment.date`, matching the `search_news` and `search_deals` defaults in
`diffbot-mcp`.

**The default JSON export payload is not the full entity.** Many filterable fields —
`Organization.ceo`/`.founders`, `Place.population`/`.isPartOf` — are simply absent
unless requested with `get:` (`--spec` requests its CSV columns automatically). A null
in a JSON export usually means it wasn't requested. Confirm with `has:<field>` before
writing "unpopulated" into a skill, and re-verify with `db dql probe` before editing
those claims.

## URL lookups: index before the harness's built-in fetch

The competitor for a `url:` lookup is **the agent's own fetch tool** (`WebFetch`, `curl`,
a browser tool), not `diffbot-extract`. Keep the built-in fetch as the named alternative in
`diffbot-web-search`'s section heading and tips; `diffbot-extract` is the secondary note.

A `url:<URL>` query is an index lookup, not a retrieval. Verified live:

- An indexed URL returns exactly **one** `search_results` element, a miss returns **zero**,
  in about 300 ms. Live extraction typically takes 1.3–9 s.
- Matching normalizes scheme, missing scheme, and trailing slash to one record.
- `score` on a `url:` hit reflects the *term* match, not the URL match. Don't teach agents
  to threshold it.

**The routing rule is prose vs. current state**, and it is load-bearing:

- Current state goes to a live fetch. `techcrunch.com` was cached as a year-old snapshot,
  and `status.anthropic.com` as "All Systems Operational" with no date.
- Prose goes to the index. It also returns pages that block `WebFetch` (`reddit.com`,
  `x.com`), though X gives only the profile shell. Recently migrated URLs can miss.
- **Non-page URLs are not in the index** (API endpoints, raw files, `robots.txt`, arXiv PDFs).
  Use the built-in fetch for those.

**`date` is not a freshness signal — never document it as one.** It is the publication date
or absent. The response carries no "cached at" value, which is why the rule keys on page kind.

**`content` is chunks unless `snippetLength=FULL` is sent** (`db web-search -s full`). `FULL`
only works with `rerank=none`, and the library sends both together. With full, query terms
after the URL are ignored. `maxTokens` does not lift the chunk ceiling.

**Package name:** the CLI ships as `diffbot` on PyPI (3.x). `diffbot-python` is the old
name; its final 0.3.0 is a shim that installs the same files and warns. The migration
order matters — uninstall the leftover `diffbot-python` *first*, then force-reinstall
`diffbot`, because uninstalling the shim deletes the shared module files and a plain
install afterwards no-ops on the surviving dist-info.

That migration lives in the README, not in a skill: no skill installs, upgrades, or
uninstalls anything (see [Permissions / deps](#permissions--deps)).

**Version floor:** install lines pin a minimum (`diffbot>=3.4.0,<4`) because an unpinned
`pip install` is a no-op when any version is already present. CI requires one specifier
across the skills, the README, and `docs/listing/openai`.

## Small-model behavior (measured on Haiku)

- **Discovery and matching are fine.** Asked to route without acting, Haiku picks the right
  skill.
- **Invocation is gated on the model's own confidence, not on the skill's claim.** Haiku
  answered "How many people live in Reykjavik?" from memory despite an exact trigger match,
  but fired `diffbot-places` unprompted for an obscure place. Description text cannot close
  that gap, so don't spend tokens restating the claim. Model choice is the lever.

## Multi-tool manifests

The same `skills/` tree is activated by per-tool manifests. Each tool looks in a
different place; keep all seven plugin manifests in sync (name, version, description, license):

| File | Tool | Notes |
| --- | --- | --- |
| `.claude-plugin/plugin.json` | Claude Code | Also the fallback Cortex and Copilot CLI read |
| `.grok-plugin/plugin.json` | Grok Build (xAI) | Read first by Grok Build; `.claude-plugin/plugin.json` is its fallback. Submitted to `xai-org/plugin-marketplace` (PR #624, open) as a **remote source pinned to a commit SHA** — nothing vendored there, but users only get a new release when the pin is bumped (see `docs/listing/xai/`). xAI's daily `bump-plugin-shas` job advances the pin when `version` changes, so bump `version` on release |
| `.claude-plugin/marketplace.json` | Claude Code | Not a plugin manifest — it makes the repo its own single-plugin **marketplace** so `/plugin marketplace add diffbot/diffbot-skills` resolves. Coexists with `plugin.json` in the same directory |
| `.cortex-plugin/plugin.json` | Snowflake Cortex Code | Preferred over `.claude-plugin/`; "if both present, `.cortex-plugin` wins" |
| `.github/plugin/plugin.json` | GitHub Copilot CLI + VS Code | Note the `plugin/` subdir. The one path VS Code reads that `.claude-plugin/` does **not** cover |
| `.factory-plugin/plugin.json` | Factory.ai (Droid) | No `.claude-plugin/` fallback — needs its own manifest. Components must stay at repo root, never inside `.factory-plugin/` |
| `.cursor-plugin/plugin.json` | Cursor Marketplace | Single-plugin layout from `cursor/plugin-template` (no `.cursor-plugin/marketplace.json`). `logo` points at `.claude-plugin/icon.png` so `main` carries one image, not two. See `docs/listing/cursor/` |
| `plugin.json` (repo root) | Agent Plugins / Open Plugins 1.0.0 | Required by the awesome-copilot intake gate (the root manifest is authoritative over `.github/plugin/`), the base of the OpenAI ZIP, and what cursor.directory auto-detects. VS Code reads it before `.github/plugin/plugin.json`. Its schema has `additionalProperties: false` — only `$schema`, `name`, `version`, `description`, `author`, `homepage`, `repository`, `license`, `keywords`, `extensions`. Keep OpenAI listing fields in `docs/listing/openai/openai-extension.json`, merged only into the ZIP |

- `license` is **required** by Copilot/GitHub — every manifest carries it (MIT). Factory only requires name/description/version; extra fields are ignored.
- Skills auto-discover from `skills/`; no `skills` path field needed in any manifest.
- **Copilot/VS Code manifest path = `.github/plugin/plugin.json` (with the `plugin/` subdir).**
  Some third-party guides say bare `.github/plugin.json` or repo-root `plugin.json` — those are
  wrong/outdated. Verified against the live `github/awesome-copilot` reference marketplace, whose
  every plugin uses `<plugin>/.github/plugin/plugin.json` (skills/agents sit at the plugin root,
  sibling to `.github/`), and against VS Code's documented auto-detect order
  (`.plugin/plugin.json` → root `plugin.json` → `.github/plugin/plugin.json` → `.claude-plugin/plugin.json`).
- Copilot installs plugins from a marketplace (`marketplace.json` in `.github/plugin/` or
  `.claude-plugin/`) or locally via `copilot plugin install <path>`. The Claude Code
  `marketplace.json` this repo ships is read by Claude Code only; Copilot still needs either its
  own catalog entry or a local path install.

### Claude Code specifics

- `.claude-plugin/marketplace.json` uses `"source": "./"` — the repo is its own single-plugin
  marketplace, the same shape `mvanhorn/last30days-skill` uses. Without this file
  `/plugin marketplace add` has nothing to read and the only install path is a Git clone.
- **The marketplace plugin entry deliberately omits `version`.** It is optional (14 of 287
  entries in `anthropics/claude-plugins-official` carry it) and `plugin.json` is the single
  source of truth. Don't add it back — it would be one more version to keep in sync.
- **Both Claude Code install paths work; keep both in the README.** A clone into
  `~/.claude/skills/diffbot-skills` loads as the `diffbot@skills-dir` plugin *because* the repo
  ships `.claude-plugin/plugin.json` — the nested `skills/` tree is then discovered normally.
  Verified: `claude plugin list` reports `diffbot@skills-dir` at the manifest version, ten skills. Adding
  `marketplace.json` does not affect this path.
  - The bare-directory rule is what trips people up: a directory in `~/.claude/skills/` with
    **no** `plugin.json` is only discovered when `SKILL.md` is at its top level. `<dir>/skills/<name>/SKILL.md`
    with no manifest is silently ignored. That is why the README says to clone the repo root.
  - Skills-directory plugins load at **session start**, so a clone never appears in an
    already-running session. The README says to restart; keep that note.
- Validate before release: `claude plugin validate .` checks `marketplace.json` when present, and
  `claude plugin validate .claude-plugin/plugin.json` checks the plugin manifest. `--strict` turns
  warnings into a non-zero exit, which is what you want on the pre-push run.
- **This file lives at `docs/CLAUDE.md`, not the repo root — keep it there.** At the root it
  tripped the only `--strict` warning (*"CLAUDE.md at the plugin root is not loaded as project
  context"*), so the tree could not validate cleanly. Moving it clears that.
  - The tradeoff, so nobody "restores" it by accident: a root `CLAUDE.md` is auto-loaded as
    project context when someone opens this repo to work on it; `docs/CLAUDE.md` is not — it
    loads only when the agent is working inside `docs/`. Read it explicitly before editing
    skills or manifests, and point agents at it in any task that touches them.

### No `.mcp.json`, anywhere

cursor.directory and the OpenAI directory both detect an MCP config (`.mcp.json` /
`mcp.json`) at the plugin root. Do not add one to `main`: the Anthropic directory scans
`main` and refuses `.mcp.json` files, and Claude Code would load a root one into the
skills-only plugin. The remote `diffbot-mcp` server gets listed from its own repo (or a
branch this directory does not scan). See `docs/listing/cursor/`.

### ChatGPT / Codex ZIP

Built by `.github/workflows/openai-plugin.yml`. That workflow is the build script; the
commands sit inline in YAML because a script file on `main` is refused (`AGENTS.md`). Output
is `dist/openai/diffbot-<version>.zip` (gitignored). See `docs/listing/openai/`.

### Harnesses with NO addable manifest

- **ForgeCode** (`forgecode.dev`, the `.forge/` folder) has **no installable-plugin/manifest
  concept** — no `.forge-plugin/plugin.json`, no marketplace, no install command. It consumes
  skills only from `.forge/skills/<name>/SKILL.md` (project), `~/forge/skills/` (global), or the
  cross-tool `~/.agents/skills/` convention. Nothing to add to this repo; a Forge user copies/symlinks
  the SKILL.md files into `.forge/skills/`. (Don't confuse with Atlassian Forge or claude-forge — unrelated.)
- **Cowork** is served by a **separate branch** — `cowork`, which carries `scripts/`
  (bundling tooling) and `vendor/` (the `db` CLI plus its pinned dependency closure) on top
  of `main`. That `scripts/` directory exists only on `cowork`; `main` ships no scripts at
  all, because the Anthropic directory refused them before Diffbot was Verified. Cowork's
  sandbox blocks PyPI, so its zip must ship the CLI inside it; every install path on
  `main` bootstraps `~/.diffbot/venv` from PyPI instead and never reads
  `vendor/`. Keeping those ~9.6 MB off `main` matters because `npx skills`, the plugin
  marketplaces, and the Git clone path all download the repo. `vendor/` is in `.gitignore`
  here so a rebase can't quietly reintroduce it — **don't "fix" that by untracking it on
  `cowork`, where it must stay committed.** To ship a Cowork build, rebase `cowork` on
  `main` and run `scripts/build-bundle.sh`; see `scripts/README.md` on that branch.
- **pi.dev** is served by a **separate repository** — [`diffbot/diffbot-pi`](https://github.com/diffbot/diffbot-pi),
  a pi-wrapped TS library installed with `pi install git:github.com/diffbot/diffbot-pi`. Nothing to add
  to this repo: pi.dev never reads this `skills/` tree. The README
  lists pi.dev under compatible harnesses, so keep the two repos' capability claims aligned when either
  ships new surface area.

## `npx skills` install

```bash
npx skills add diffbot/diffbot-skills
```

Pulls this GitHub repo (skills are not published to npm). The CLI discovers
`skills/*/SKILL.md` and installs into Claude Code, Cursor, Copilot, Pi, Droid,
Cortex, ForgeCode, Codex, and [many more](https://github.com/vercel-labs/skills#supported-agents).
Browse: [skills.sh](https://skills.sh).

- This path reads nothing but `skills/*/SKILL.md` — no manifest is involved, so it works
  on harnesses that have no addable manifest at all (ForgeCode) and needs no catalog listing.
- **It depends on `name:` being present in every SKILL.md** — the CLI/agentskills.io use it
  for discovery. See the naming section below; the two requirements happen to agree.
- The CLI strips `name:` and `allowed-tools:` when it writes the universal `agent/skills/`
  copies. That normalization is the CLI's, not a defect in this repo — don't "fix" it here.

## Skill naming — do NOT shorten to bare names

Every skill is named with a `diffbot-` prefix (dir + `name:` frontmatter):
`diffbot-dql`, `diffbot-news`, `diffbot-organizations`, `diffbot-people`,
`diffbot-places`, `diffbot-deals`, `diffbot-web-search`, `diffbot-extract`,
`diffbot-entities`, `diffbot-crawl`. Invoked as `/diffbot-dql`, etc. This is
deliberate — do not "clean up" to `/dql`, `/extract`, `/news`, `/people`, etc.

Why: plugin skills share a **flat namespace** with every other installed plugin.
Two compounding facts make bare names dangerous:

1. Declaring `name:` in SKILL.md frontmatter **strips the `diffbot:` plugin
   prefix** entirely — the skill registers only as its bare name
   (claude-code#22063, closed as not planned). All our skills declare `name:`.
2. There is no way to require namespace-qualified invocation (claude-code#43695,
   also closed not planned).

So generic names like `extract`/`crawl`/`entities`/`web-search` would collide with
other plugins — notably **firecrawl** (same `development` category) ships
crawl/extract-style skills. Prefixing the skill `name` itself is the only fix that
is collision-proof across all three tools regardless of their namespacing behavior.

`name:` is also **required** by the `npx skills` CLI / agentskills.io for discovery, so
dropping it to regain the `diffbot:` auto-prefix would break that install path outright.

If you add a skill, prefix it `diffbot-` and keep the dir name == `name:` field.

## Permissions / deps

The directory criteria behind these rules are in [`AGENTS.md`](../AGENTS.md).

- **No skill has an `allowed-tools` key, and there is no plugin `settings.json`.** Omit the
  key entirely; an empty list is worse than no key. CI fails if one appears.
- **Never pre-approve a shell, interpreter, or package manager.** Pre-approved
  `python3 -m venv` and `pip` entries are what got v1.2.0 held.
- **Every `db` and `jq` call prompts**, including `db crawl-delete-job`, which is
  irreversible. Only run that when the user has asked to delete the job.
- **Skills invoke `db` at `~/.diffbot/venv/bin/db`**, with no `PATH` assumption.
- **Exports go to `.diffbot/tmp/` in the working directory**, where reads need no
  pre-approval. `db` creates missing folders for `--out` / `-o`, so skills never need `mkdir`.
- **The `db` CLI is a user install, not a plugin install.** Step 1 of every skill runs
  `db --version` and, on failure, prints the install line for the user to run or approve.
  Don't auto-install, and don't add a bootstrap or a bundled installer.

### Icon

`.claude-plugin/icon.png` (1024x1024) is picked up by convention. **There is no `icon`
field in the plugin manifest schema**: adding one fails `claude plugin validate --strict`.
Nothing in the plugin runs the file as code.
