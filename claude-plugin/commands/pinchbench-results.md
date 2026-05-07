---
name: pinchbench-results
description: Summarize the latest PinchBench results JSON
---

Summarize the most recent PinchBench run.

Steps:

1. `cd` to the repo root: `cd "$(git rev-parse --show-toplevel)"`.
2. Find the latest results JSON:
   ```
   ls -t results/*.json 2>/dev/null | head -n 1
   ```
   If no results exist, tell the user to run `/pinchbench-run` first and stop.
3. Extract:
   - Run ID, model, judge, suite, timestamp
   - Overall mean score (`[.tasks[].grading.mean] | add / length`)
   - Per-task scores, sorted descending
   - Tasks below 0.5 (failures) with one-line failure reason from the transcript
4. If the user asked to compare against a previous run, find the prior results JSON for the same model and compute deltas per task.
5. Output a compact table — model, overall score, top 3, bottom 3, any errors.
6. If a Trello card or Notion page is in context, append the summary there per the standing logging rules.

Use the `pinchbench` skill for full reference on the JSON shape and grading semantics.
