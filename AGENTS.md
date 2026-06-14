# AGENTS.md

## Project overview

This repository repackages [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows)
as a Claude Code plugin so the AI-DLC workflow can be invoked explicitly
via `/aidlc-workflows-skill:using` without overwriting the consumer's
`CLAUDE.md`.

## What this repo is NOT

This is the plugin's **source**, not a workspace for running the AI-DLC
workflow. Do not invoke `/aidlc-workflows-skill:using` here unless
deliberately exercising the plugin. The skill's description in
`skills/using/SKILL.md` is narrowly gated against auto-triggering on
generic planning, brainstorming, or architecture asks — keep it that way
when editing.

## Vendored content (`aidlc-rules/`)

`aidlc-rules/` is a near-verbatim copy of upstream. Treat it as third-party:

- Modifications are allowed when small and explicit. Prefer a one-line
  patch to vendored content over a prompt-based override that has to
  fight upstream MANDATORY directives at runtime.
- Every modification to a vendored file must update the modification
  ledger in `aidlc-rules/NOTICE.md`.
- When pulling a new upstream release, split commits by intent:
  `chore(vendor): import …` for the verbatim refresh, then a separate
  `feat(rules): …` re-applying local patches. This keeps
  `git log -p --follow <vendored-file>` answering "what did we change vs.
  what is verbatim" cleanly.

## Commit boundaries

Split commits by intent, not by mechanics. Vendor refresh, patches to
vendored files, and packaging work each get their own commit. Use
conventional-commits prefixes (`chore(vendor):`, `feat(rules):`, `feat:`,
`docs:`, `chore:`).

## Build / test

No build step. All content is Markdown.

## License

MIT-0, matching the vendored content from upstream. See
`aidlc-rules/NOTICE.md` for provenance.
