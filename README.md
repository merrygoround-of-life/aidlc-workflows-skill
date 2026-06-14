# aidlc-workflows-skill

A Claude Code plugin that packages
[awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows) as an
**explicitly-invoked** skill, so the AI-DLC workflow can be run without
overwriting your project's `CLAUDE.md`.

## Why

Upstream's recommended install copies `aws-aidlc-rules/core-workflow.md` over
your `CLAUDE.md` (or `AGENTS.md`). The first line of that file declares
*"This workflow OVERRIDES all other built-in workflows"* — which globally
displaces any conventions you keep in `CLAUDE.md`.

This plugin keeps the same workflow available, but gated behind an explicit
slash command. Your `CLAUDE.md` stays untouched, and AI-DLC runs only when
you call it.

## Use

```text
/aidlc-workflows-skill:using build a recommendation engine for cross-selling
```

or with no argument, to resume an in-progress session:

```text
/aidlc-workflows-skill:using
```

## Layout

```text
.claude-plugin/plugin.json    plugin manifest
skills/using/SKILL.md         skill body — trigger is /aidlc-workflows-skill:using
aidlc-rules/                  vendored from awslabs/aidlc-workflows@0.1.8
  └── NOTICE.md               provenance + sync procedure
AGENTS.md                     repo-level conventions (shared with Codex)
CLAUDE.md                     @AGENTS.md import
```

Claude Code maps `/<plugin>:<skill-name>` directly to skill execution, so no
separate `commands/` file is needed.

## Vendored content

`aidlc-rules/` is sourced from upstream `0.1.8`. The only local modification
is a single line in `aws-aidlc-rules/core-workflow.md` that adds
`${CLAUDE_PLUGIN_ROOT}/aidlc-rules/aws-aidlc-rule-details/` as the first
rule-details candidate path. All 28 detail files are verbatim. See
`aidlc-rules/NOTICE.md` for the full provenance and sync procedure.
