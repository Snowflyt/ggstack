---
name: review-loop
description: Ask a second model to review a change, verify the findings and bring fixes back to the same thread. Run only when the user asks for a review loop.
argument-hint: "[opus|sol|astra|neon] [scope]"
disable-model-invocation: true
---

# Review loop

Check every finding yourself.

Use one [reviewer](reviewers.md) throughout, with Sol for Claude Code and Opus for Codex unless the user picks a model.

Give the reviewer the patch, relevant untracked files, callers and check results. Leave out unrelated edits and private data.

> What’s the shortest way to make this change fail? Run tests as needed. Keep reproductions in a temporary directory and leave the patch unchanged. Point to the line responsible and suggest the smallest fix. What can we delete?

For each new test, show a realistic regression it catches that the existing tests miss. Try it on the broken code first.

After a fix, rerun the affected checks and send the same thread only the delta and your decisions on open findings.

Stop when nothing but preferences remains, even if the reviewer wants another round. Allow three rounds, up to five for a concrete risk of data loss, unauthorized access or a race. Take a repeated disagreement to the user.

Only report approval when a complete review covers the behavior you would ship and you agree with the verdict.
