---
name: nomoreshit
description: Keep code, documentation, and commits direct and readable. Use when implementing, reviewing, or refactoring code, writing project documentation, or preparing commits.
---

## Don't shit

Be generous with effort. Be stingy with the complexity that outlives it.

If today were day one, what would we build?  
Ten years from now, what will we wish we’d changed today?

The code shouldn’t give away which requirement came last.

### antirez-style code

- Optimize for low cognitive load. Let simple code repeat.
- Prefer inlining shallow aliases and single-use helpers. Leave obvious literals bare, even when repeated. Name a policy or limit, even when used once.
- Rename misleading variables, files and entry points. Follow the concept until the names make sense together.
- Explain intent or state that would be hard to reconstruct from the code.
- Put blank lines between definitions and between the phases of a long function.
- Fix the problem a check exposes. When the original expression is right, keep it and explain a local exception.

## No extra shit

Question the premise. What can you leave out of the proposed design and still give the user what they asked for?

What can change independently? What stays true across cases?
Would the problem still be this hard if we represented it differently?

- Trace a workaround back to the decision that forced it. If it was wrong, replace it outright, even upstream.
- Keep behavior unless the task or the program’s promises call for a change.
- When we change a format we own, read only its current fields and build saved records from them.

## Documentation

Explain purpose, prerequisites, supported platforms, usage and constraints. Omit the conversation, discarded designs and their rationale.

## Git

- Keep each commit focused on one change. Use partial staging when a file mixes responsibilities.
- Write a short English subject with a capitalized description. If the diff hides why, put that reason in the body. Keep each paragraph on one line.
- When fix/revert/redo history obscures the progression, suggest cleanup and explain that rewriting changes commit hashes and can disrupt collaborators.
- Rewrite existing history only on explicit user request.
- When rewriting, preserve original author dates and set each rewritten commit's committer date to its author date.
