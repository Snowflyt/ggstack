# Starting participants

Start each participant in a new CLI process, in its own empty directory outside any project. Give it a copy of the files it may change. Write the event log outside the working directory so it won't become part of the task. Resume the same session for follow-ups and the debrief.

When testing a rewrite, paste one version into the prompt. In Codex, typing the installed skill’s `$name` anywhere in the prompt can load the original alongside your candidate. Use a plain name in the example too. For a discovery test, install one version at a time and ask for the task in ordinary language.

Participants can run commands and write files without approval. Use a trusted, isolated environment.

The examples use Bash. Set `task` to the prompt and `log` to an absolute path unique to this participant. Keep the model and effort fixed across variants.

## Claude Code

```sh
env -u CLAUDECODE CLAUDE_CODE_ENTRYPOINT=skillcraft-test CLAUDE_CODE_DISABLE_CLAUDE_MDS=1 \
  claude -p "$task" --model opus --effort high \
  --dangerously-skip-permissions --output-format stream-json --verbose > "$log"

env -u CLAUDECODE CLAUDE_CODE_ENTRYPOINT=skillcraft-test CLAUDE_CODE_DISABLE_CLAUDE_MDS=1 \
  claude -p "$followup" --resume "$session_id" --model opus --effort high \
  --dangerously-skip-permissions --output-format stream-json --verbose >> "$log"
```

Save `session_id` from the stream.

## Codex

Run both variants on Sol XHigh and Astra High. Resolve the newest visible version of each family once per experiment.

```sh
family=sol  # or astra
case "$family" in
  sol) effort=xhigh ;;
  astra) effort=high ;;
  *) exit 1 ;;
esac
model=$(codex debug models | jq -er --arg family "$family" '
  [.models[] | select(.visibility == "list") | .slug | select(endswith("-" + $family))]
  | max_by(split("-")[1] | split(".") | map(tonumber)) // empty
') || exit 1

args=(-m "$model" -c "model_reasoning_effort=$effort" --dangerously-bypass-approvals-and-sandbox --skip-git-repo-check --json)
codex --no-daemon exec "${args[@]}" "$task" < /dev/null > "$log"
codex --no-daemon exec resume "$thread_id" "$followup" "${args[@]}" < /dev/null >> "$log"
```

Save `thread_id` from `thread.started`. A fresh thread can still see global instructions such as `~/.codex/AGENTS.md`. Check what the participant actually received before you count the result.

## Gemini via Antigravity

For A/B tests with `agy`, run both variants on Neon High and Helium XHigh. Resolve each model once from `agy models` and keep its ID for the whole experiment.

```sh
variant=neon-high  # or helium-xhigh
model=$(agy models | cut -f1 | grep -E "^gemini-([0-9.]+-)?$variant$" | sort -V | tail -1)
test -n "$model" || exit 1

agy --model "$model" --dangerously-skip-permissions --disable-slash-commands \
  --output-format stream-json -p "$task" < /dev/null > "$log"

agy --model "$model" --conversation "$conversation_id" --dangerously-skip-permissions \
  --disable-slash-commands --output-format stream-json -p "$followup" < /dev/null >> "$log"
```

Save `conversation_id` from `init` and check `init.model`. Read tool calls in `step_update` and the answer in `result.response`. Omit `--disable-slash-commands` when testing skill discovery.

## Weaker models

Run these models in both arms and report their results separately. Their mistakes can suggest tests for the main group. When the main group does equally well, spend a few extra words to help weaker models, half a sentence at most.
