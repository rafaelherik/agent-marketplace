---
name: "agents-md-maintainer"
description: "Review, restructure or update a repository's AGENTS.md (and nested AGENTS.md files). Use when asked to audit, improve, shorten, split or add a rule to AGENTS.md, or after a change that makes it stale."
license: MIT
metadata:
  tags:
    - documentation
    - agents-md
---

# Maintaining AGENTS.md

AGENTS.md is loaded into every agent session in the repository, so each line costs context on every task and competes with the task for attention. The file earns its place only with what an agent cannot work out from the code: exact commands, rules, couplings between files, and surprises. Everything else belongs in the code, in the docs, or in a file that is read only when relevant.

This skill has two modes. Pick by what the user asked for:

- **Review**: report findings, change nothing.
- **Change**: edit the file (add a rule, fix a stale line, restructure).

If the request is ambiguous ("look at our AGENTS.md"), do a review and offer the changes.

## What belongs in the file

Classify every statement into one of these. The class decides where it goes.

| Class | Example | Where it goes |
|---|---|---|
| Command | `mise run check`, how to run one test | Root file, near the top |
| Rule | "Never add an `--allow-*` flag to the sandbox" | A "Never / Always" list, in the file whose scope it covers |
| Coupling | "Changing `domain.py` means updating `frontend/src/api.ts`" | An "if you change X, also do Y" table |
| Surprise | "There is no ACP support", "Moving a task to Ready never launches it" | The file for that area, one line each |
| Pointer | "Start at `main.py:create_app`" | Short repository map, or the area file |
| Description | How a feature behaves, step by step | Not in AGENTS.md. Leave it to the code, or move it to a reference doc |
| Platitude | "Write clean code" | Delete |

A statement that describes behaviour often hides a rule. Extract the rule before moving or cutting the description. "The server never runs Git itself: every run goes through a worker" is a rule; the three sentences after it about how the worker does that are description.

## Review

1. **Find every file in play.** Look for `AGENTS.md` at the root and in subdirectories, and for tool-specific files (`CLAUDE.md`, `GEMINI.md`, `.cursor/rules/`, `.github/copilot-instructions.md`). Note whether those are symlinks, imports or separate copies. Separate copies that have drifted are a finding.
2. **Measure.** Count words in total and per line or bullet (`wc -w`, or `awk '{print NR": "NF}'`). Line counts mislead when bullets are paragraphs. Flag any bullet over about 60 words and a root file over about 1,000 words.
3. **Classify** each statement with the table above. Rules and couplings buried in the middle of a long paragraph are the most valuable finding, because an agent is likely to miss them where they are.
4. **Verify against the repository.** For each path, symbol, command, environment variable and test named in the file, check that it exists (`ls`, `grep`, the task runner's list of tasks). Do not run commands that have side effects just to check them. A reference that no longer resolves is worse than a missing one, since the agent will act on it.
5. **Look for values that drift.** Literal numbers and durations ("cached for a minute", "default 7200"), counts ("migrations 001-038") and dated documents go stale quietly. Prefer naming the constant or setting.
6. **Check for gaps.** Is there a clear way to run one test? A fast check for each area as well as the full one? A statement of what must pass before the work counts as finished? A list of things never to touch?
7. **Report.** Lead with the overall verdict in two sentences, then findings ordered by impact. For each finding give the location, a quoted example from the file, and the concrete fix. Say what is already good and should be kept. Do not edit anything in review mode.

## Change

Read the whole file, and any nested or referenced files, before editing. Then follow the rule that fits.

### Adding a rule

Add a rule when an agent got something wrong that the file could have prevented, or when the user asks. Before adding:

- Check that it is not already there in other words. If it is, sharpen the existing line instead of adding a second.
- Decide its scope. A rule for one package goes in that package's AGENTS.md; only repository-wide rules go in the root.
- Prefer enforcement to instruction. If a test, linter rule or hook could catch the mistake, suggest that to the user and keep the line in AGENTS.md short ("`tests/test_boundaries.py` fails if the server imports a worker").

Write it as one imperative sentence that names the file or symbol, and add the reason when it is not obvious, since an agent applies a rule better when it knows what the rule protects:

```markdown
- Keep network calls outside database transactions: the store has a single connection, so a slow call blocks every other writer.
```

### Fixing a stale line

Correct it against the code, not against memory. If the thing it described is gone, delete the line. If a change you are making to the code breaks a statement in AGENTS.md, fix the statement in the same change.

### Restructuring

Restructuring moves a lot of text, so agree the plan with the user before editing: the target layout, and what moves where. Then:

1. **Move, do not drop.** Unless the user approved a cut, every rule, coupling and surprise in the old file must exist somewhere in the new layout. Descriptions may be cut only with the user's agreement; otherwise move them to a reference doc.
2. **Lay out the root file** in this order, leaving out sections with nothing to say:
   - Two or three sentences on what the project is.
   - Commands: setup, run, the full check, one test, per-area checks.
   - Never / Always: repository-wide rules.
   - If you change X, also do Y: the coupling table.
   - Repository map: one line per top-level area, with its entry point.
   - Before you finish: what must pass.
   - Commits and pull requests.
   - More context: links to area files, each with a one-line "read when..." description.
3. **Split by area.** Use a nested `AGENTS.md` where the area is a directory an agent works inside (a package, the frontend, the docs site), since agents pick up the nearest file. Use a reference doc (for example `docs/agents/<topic>.md`) where the topic cuts across directories. A reference doc is read only if the root file says when to read it, so write that description with care.
4. **One rule per bullet**, under a heading that names the area. Break up paragraph-sized bullets.
5. **Keep one source of truth** across tools. If `CLAUDE.md` or similar exists as a copy, propose a symlink or import to AGENTS.md and let the user decide.

### After any change

- Re-run the verification from the review (paths, symbols and commands resolve).
- For a restructure, check nothing was lost: list the rules and couplings from the old file and find each in the new layout.
- Re-measure and report the word count before and after.
- Show the user the diff, or a summary of what moved where, and name anything you cut.
- Follow the repository's own commit rules if asked to commit; a change to AGENTS.md alone is usually `docs`.

## Writing style for the file

- Imperative and specific: "Add a numbered SQL file in `persistence/migrations/`", not "migrations should be handled carefully".
- Name the path and symbol (`work.py:require_enabled`) so the agent can jump to it.
- Describe what the repository does today, never what the team hopes it will do.
- Plain Markdown with no front matter, readable on the code host.
- No emphasis by capitals or repetition. If a rule keeps being ignored, make it more specific or enforce it in a test.

## What not to do

- Do not regenerate the file from a scan of the codebase. A generated overview repeats what the code already says and buries the hand-written rules.
- Do not add a rule for a one-off mistake that will not recur.
- Do not paste README or docs content in; link to it.
- Do not put secrets, tokens or personal data in the file.
- Do not rewrite sections the user did not ask about. Mention what you noticed and leave it.