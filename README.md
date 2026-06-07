# npm-publish-skill

A Claude Code plugin that provides a full npm publish workflow as a skill and slash command.

Works with any npm package where `package.json` version is permanently `0.0.0` and the git tag is the source of truth for the published version.

## Contents

| Type | Name | Description |
|---|---|---|
| Skill | `npm-publish` | Auto-triggered publish workflow: change analysis, version suggestion, annotated tag push |
| Command | `/npm-publish` | Explicitly kick off the publish workflow |

## How versioning works

The `version` field in `package.json` stays at `0.0.0` forever. The git tag (e.g. `1.2.3`) is the authoritative version. Your CI workflow reads the tag and passes it to npm at publish time — for example:

```yaml
- name: Publish
  run: |
    npm version ${{ github.ref_name }} --no-git-tag-version
    npm publish
```

The skill never modifies `package.json`.

## Per-repo overrides and additions

The plugin is the shared baseline. Each repo can extend or override it without touching the submodule.

### Add a repo-specific command

Create `.claude/commands/<name>.md` in the repo — shows up as `/<name>` alongside plugin commands:

```
my-repo/
└── .claude/
    └── commands/
        └── my-command.md
```

### Override skill behavior

There is no formal skill override mechanism. Use `CLAUDE.md` in the repo — it is always in context and Claude gives it priority over skill guidance:

```markdown
<!-- CLAUDE.md -->
## Publish notes
For this repo, always default to preview tags.
```

## Prerequisites

- [Claude Code](https://claude.ai/code)
- `gh` (GitHub CLI) authenticated
- `git` with push access to the repo

## License

MIT
