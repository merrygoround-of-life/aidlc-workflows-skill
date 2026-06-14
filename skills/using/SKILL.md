---
name: using
description: Use when the user explicitly invokes /aidlc-workflows-skill:using or names "AI-DLC" by acronym (e.g. "use AI-DLC", "run AI-DLC", "start an AI-DLC workflow") — enters the AI-DLC (AI-Driven Development Life Cycle) adaptive workflow vendored from awslabs/aidlc-workflows. Do not trigger on generic planning, brainstorming, architecture, or "let's build X" requests; the user must name AI-DLC.
---

# AI-DLC workflow (vendored from awslabs/aidlc-workflows@0.1.8)

## Entry

Read and follow
`${CLAUDE_PLUGIN_ROOT}/aidlc-rules/aws-aidlc-rules/core-workflow.md`.
That file is the authoritative workflow definition.

## Precedence

The vendored `core-workflow.md` opens with *"This workflow OVERRIDES all
other built-in workflows"*. That global precedence is correct only when
the user has actually opted in — which is precisely what happens by
invoking this skill. For the duration of this skill's session, treat its
MANDATORY, CRITICAL, and PRIORITY directives as binding, in preference to
the project's usual `CLAUDE.md` conventions.

## Rule-details directory

`core-workflow.md` lists
`${CLAUDE_PLUGIN_ROOT}/aidlc-rules/aws-aidlc-rule-details/` as the first
candidate path for rule detail files. Use that path — it ships with this
plugin.

## Generated artifacts go in the user's CWD

All generated artifacts (`aidlc-docs/`, `aidlc-state.md`, audit logs,
design documents) belong in the **user's current working directory**, not
under `${CLAUDE_PLUGIN_ROOT}`. The plugin directory is read-only from the
workflow's perspective.

## Resuming a session

If `/aidlc-workflows-skill:using` was invoked with no arguments, look for
an existing `aidlc-docs/aidlc-state.md` in the user's CWD and resume from
there. If no state file exists, start a fresh workflow.

## User arguments

When invoked via `/aidlc-workflows-skill:using <text>`, treat `<text>` as
the user's initial task description for a new workflow run.
