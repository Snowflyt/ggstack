---
name: nomoreshit
description: Keep code, documentation, and commits direct and readable. Use when implementing, reviewing, or refactoring code, writing project documentation, or preparing commits.
---

## Don't shit

Be generous with implementation effort. Be stingy with lasting complexity.

### antirez-style code

- Optimize for low cognitive load, not the smallest diff or fewest characters. Prefer direct code to layers of wrappers; allow a little repetition when extracting it would obscure simple logic.
- Prefer inlining shallow aliases and single-use helpers. Make a separate name earn its lookup cost.
- Rename misleading variables, files, and entry points as you work. Follow the concept through the codebase and fix related names that have drifted. If existing callers block the rename, propose a migration and a good time to do it.
- Use comments to spare readers from reconstructing non-obvious intent or state. Omit comments that merely narrate obvious syntax.
- Fix the problem a check exposes. When the original expression is right, keep it and explain a local exception.

Apply these layout rules only to the functions and types the task requires you to change:

- Put blank lines between function and type definitions.
- Separate logical phases inside long functions with blank lines.

## No extra shit

Question the premise. What can you leave out of the proposed design and still give the user what they asked for?

- Preserve public contracts outside the requested change. Leave unrelated code untouched.
- Before a breaking change, check releases, deployed users, and callers.
- For an unpublished candidate with no dependents, migrate directly without aliases or special rejection paths for the old design.
- Keep compatibility that actual users still need unless the user authorizes a breaking migration.

## Documentation

- Write documentation for a new reader: explain purpose, usage, and constraints needed to use or adapt it.
- Keep it concise; omit the conversation and defensive explanations behind the change.
- State actual prerequisites instead of assuming the reader shares your machine, paths, or operating system.

## Git

- Keep each commit focused on one change. Use partial staging when a file mixes responsibilities.
- Write a short English subject with a capitalized description. If the diff hides why, put that reason in the body.
- When fix/revert/redo history obscures the progression, suggest cleanup and explain that rewriting changes commit hashes and can disrupt collaborators.
- Rewrite existing history only on explicit user request.
- When rewriting, preserve original author dates and set each rewritten commit's committer date to its author date.
