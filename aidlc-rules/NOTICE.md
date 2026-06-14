# Vendored from awslabs/aidlc-workflows

This `aidlc-rules/` directory is sourced from the
[`aidlc-rules/`](https://github.com/awslabs/aidlc-workflows/tree/main/aidlc-rules)
distributable of [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows).

- **Upstream version**: see `VERSION` (currently `0.1.8`)
- **Upstream commit at vendor time**: `b19c81928bdf1b8d13856f462fcf2ede1720b4cb`
- **Upstream license**: MIT No Attribution (MIT-0), © Amazon.com, Inc. or its
  affiliates. Full text: <https://github.com/awslabs/aidlc-workflows/blob/main/LICENSE>
- **Local modifications**: a single line added to
  `aws-aidlc-rules/core-workflow.md` (rule-details lookup adds
  `${CLAUDE_PLUGIN_ROOT}/aidlc-rules/aws-aidlc-rule-details/` as the first
  candidate path). All 28 detail files remain verbatim.

To audit local modifications:

```bash
git log -p --follow aidlc-rules/aws-aidlc-rules/core-workflow.md
```

## Why vendored

Upstream's recommended install copies `aws-aidlc-rules/core-workflow.md` over
the consumer's `CLAUDE.md` (or `AGENTS.md`). The first line of that file
declares *"This workflow OVERRIDES all other built-in workflows"*, which
globally displaces any project conventions kept in `CLAUDE.md`.

This repository repackages the same content as a Claude Code skill + plugin
so the workflow is gated behind the explicit
`/aidlc-workflows-skill:using` slash command. The consumer's existing
`CLAUDE.md` stays untouched.

## Updating

```bash
# from this repo root
git clone --depth 1 https://github.com/awslabs/aidlc-workflows.git /tmp/aidlc-workflows-upstream

# preserve our NOTICE and core-workflow patch by re-applying after copy
cp -R /tmp/aidlc-workflows-upstream/aidlc-rules/. ./aidlc-rules/
# (NOTICE.md is overwritten — restore from git, and re-apply the
# CLAUDE_PLUGIN_ROOT patch to core-workflow.md)
git restore aidlc-rules/NOTICE.md
# then re-apply the one-line patch — see the most recent
# `feat(rules): prefer plugin-local rule details` commit for the exact diff.
```

Then bump `aidlc-rules/VERSION` to match upstream and run the skill end-to-end
to verify nothing in the workflow text depends on a path or convention we
haven't accounted for.
