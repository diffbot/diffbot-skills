# Anthropic listing

- **Community marketplace (`claude-community`)**: the active submission path.
  [`community-submission.md`](community-submission.md) has the form URLs, paste-ready
  fields, and install lines.
- **Official marketplace (`claude-plugins-official`)**: Anthropic curates this at its
  discretion. It has no application process, and the community form does not feed it.

Review results appear in the [developer portal](https://claude.ai/directory/manage). The
criteria the directory has applied to this plugin are in [`AGENTS.md`](../../../AGENTS.md).
Anthropic also publishes a
[pre-submission checklist](https://claude.com/docs/plugins/pre-submission-checklist).

CI covers part of this: `claude plugin validate --strict`, matching manifest versions, and
no `allowed-tools` key in any skill. It does not check file types, so check those against
`AGENTS.md` before merging to `main`.
