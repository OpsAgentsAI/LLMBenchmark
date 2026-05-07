---
name: pinchbench-run
description: Kick off a PinchBench benchmark run against a model
---

Run a PinchBench benchmark.

Arguments (free-form, parse from the user's message):
- `model` — required. e.g. `openrouter/anthropic/claude-sonnet-4`, `anthropic/claude-sonnet-4-6`, `openai/gpt-4o`. Must include provider prefix.
- `suite` — optional. `all` (default), `automated-only`, or comma-separated task IDs.
- `judge` — optional. Judge model for LLM grading. If omitted, judge runs as an OpenClaw agent session.
- `runs` — optional. Number of runs per task for averaging (default 1).
- `upload` — optional. `true` to publish to the leaderboard, `false` (default for OpsAgents-internal runs) to keep local.

Steps:

1. Confirm prerequisites: `uv --version`, Python ≥ 3.10, and a reachable OpenClaw instance. If any is missing, surface the gap and stop.
2. `cd` to the repo root: `cd "$(git rev-parse --show-toplevel)"`.
3. Build the command:
   ```
   ./scripts/run.sh --model <model> [--suite <suite>] [--judge <judge>] [--runs <n>] [--no-upload]
   ```
   Default to `--no-upload` unless the user explicitly asks to publish.
4. Run it. Stream output. If a task times out, note the task ID and continue — don't kill the run.
5. After the run completes, summarize results from the latest JSON in `results/`:
   - Overall mean score
   - Top 3 and bottom 3 tasks by score
   - Any tasks that errored or timed out
6. If the user asked for a Trello / Notion log, append the summary to the relevant card or page.

Use the `pinchbench` skill for full reference. Defer all benchmark execution details to the skill — this command is just the launch wrapper.
