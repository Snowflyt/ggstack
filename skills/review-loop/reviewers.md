# Run a reviewer

Use the signed-in CLI for the chosen model. Run these Bash commands from the checkout under review. On Windows, use Git Bash as your regular user.

Create a private folder with `work=$(mktemp -d)`. Start with `n=1` and write each request to `$work/brief$n.md`. Include the actual diff and the contents of new files. The reviewer gets read access to the checkout, so wait for its reply before editing.

## Opus

Start with `model=opus` for the current Opus. Use a specific model ID if requested.

```sh
resume=()
if (( n > 1 )); then resume=(--resume "$session_id"); fi
env -u CLAUDECODE CLAUDE_CODE_ENTRYPOINT=review-loop claude -p "${resume[@]}" \
  --model "$model" --effort xhigh --tools Read,Glob,Grep --permission-mode dontAsk \
  --strict-mcp-config --output-format json < "$work/brief$n.md" > "$work/r$n.json"
```

Read `result` on success and save `session_id`. If `modelUsage` identifies a single Opus version, use that ID for the rest of this review.

## Sol or Astra

Set `family` to `sol` or `astra`. Select the newest visible version once, or use the exact model ID requested.

```sh
model=$(codex debug models | jq -er --arg family "$family" '
  [.models[] | select(.visibility == "list") | .slug | select(endswith("-" + $family))]
  | max_by(split("-")[1] | split(".") | map(tonumber)) // empty
') || exit 1
```

```sh
codex --no-daemon exec -m "$model" -c model_reasoning_effort=xhigh -s read-only \
  --skip-git-repo-check --json -o "$work/r1.md" - \
  < "$work/brief1.md" > "$work/r1.jsonl"
```

Read `r1.md` and save `thread_id` from the `thread.started` event. For subsequent rounds increment `n` and resume.

```sh
codex --no-daemon exec resume "$thread_id" -m "$model" -c model_reasoning_effort=xhigh \
  -c sandbox_mode=read-only --skip-git-repo-check --json -o "$work/r$n.md" - \
  < "$work/brief$n.md" > "$work/r$n.jsonl"
```

## Neon

Resolve the newest Neon High once.

```sh
model=$(agy models | cut -f1 | grep -E '^gemini-[0-9.]+-neon-high$' | sort -V | tail -1)
test -n "$model" || exit 1
```

Send each brief as one JSON line. Plain `-p` ignores a redirected brief.

```sh
resume=()
if (( n > 1 )); then resume=(--conversation "$conversation_id"); fi
jq -Rsc '{event:"user",message:{content:.}}' < "$work/brief$n.md" |
  agy --model "$model" "${resume[@]}" --disable-slash-commands \
    --settings '{"permissions":{"deny":["write_file(*)","command(*)","mcp(*)","execute_url(*)","download_url(*)"]}}' \
    --input-format stream-json --output-format stream-json > "$work/r$n.jsonl"
```

Check `init.model` and save the first event’s `conversation_id`. Read `result.response` when `result.status` is `SUCCESS`.

## If a round fails

Keep the review open on an error or an empty reply. If the thread is gone, restore the scope, evidence and unresolved questions in a fresh one with the same model. Tell the user if the requested reviewer is unavailable.

Quote the review on request. Remove your temporary files when done.
