# AGENTS.md maintainer

[Back to registry](../../README.md#available-skills)

The `agents-md-maintainer` skill helps agents review, restructure, or update a
repository's `AGENTS.md` and nested `AGENTS.md` files. It keeps each file to what an
agent cannot work out from the code (exact commands, rules, couplings between files,
and surprises) and moves the rest into code, docs, or files read only when relevant.

It works in two modes: **review** reports findings and changes nothing; **change**
edits the file. An ambiguous request gets a review with an offer to apply the changes.

See the [skill instructions](../../skills/agents-md-maintainer/SKILL.md).

## Install

Follow the [registry installation instructions](../../README.md#install), selecting
`agents-md-maintainer` and a published tag that contains it. For local development, use
the [directory-source configuration](../../README.md#develop-and-validate) with:

```yaml
resources:
  development:
    include: [skill/agents-md-maintainer]
```

Run `agent-marketplace sync` from the consuming repository.

## Runtime prerequisites

- No MCP server or external service is required.
- File search and read tools (or a shell with `ls` and `grep`) let the skill verify that
  paths, symbols and commands named in `AGENTS.md` still resolve.
