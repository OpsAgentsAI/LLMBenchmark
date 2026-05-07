---
name: pinchbench
description: Run PinchBench benchmarks to evaluate OpenClaw agent performance across real-world tasks (calendar, email, research, coding, multi-step workflows). Use when testing model capabilities, comparing models, submitting benchmark results to the leaderboard, or checking how well your OpenClaw setup handles a task suite. Trigger on "pinchbench", "benchmark a model", "evaluate this LLM", "compare Claude vs GPT vs Gemini on agent tasks", "run the agent benchmark", "submit to the leaderboard", "task_calendar", "task_stock", or any explicit benchmark/eval request against an OpenClaw agent.
metadata:
  author: PinchBench / OpsAgents
  version: "2.0.0"
  homepage: https://pinchbench.com
  repository: https://github.com/OpsAgentsAI/LLMBenchmark
  upstream: https://github.com/pinchbench/skill
---

# PinchBench Benchmark Skill

PinchBench measures how well LLM models perform as the brain of an OpenClaw agent. Results are collected on a public leaderboard at [pinchbench.com](https://pinchbench.com).

This is the OpsAgents fork of the upstream pinchbench/skill, packaged as a private Claude plugin so it can be installed directly from `OpsAgentsAI/LLMBenchmark` without going through the public marketplace.

## Prerequisites

- Python 3.10+
- [uv](https://docs.astral.sh/uv/) package manager
- A running OpenClaw instance (e.g. `openclaw-vertexai` on Cloud Run, or local)
- Provider API keys as needed: `OPENROUTER_API_KEY`, `ANTHROPIC_API_KEY`, or `OPENAI_API_KEY`

## Repo layout (consumer view)

When this plugin is installed from `OpsAgentsAI/LLMBenchmark`, the runtime files (`scripts/`, `tasks/`, `tests/`, `pyproject.toml`, `Dockerfile.benchmark`) live at the **repo root**, not inside the plugin folder. The plugin folder (`claude-plugin/`) only contains the Claude-facing manifest, skill, and slash commands. To actually execute a benchmark you `cd` to the repo root.

## Quick Start

```bash
# From the repo root (one level up from this skill)
cd "$(git rev-parse --show-toplevel)"

# Run benchmark with a specific model
./scripts/run.sh --model openrouter/anthropic/claude-sonnet-4

# Run only automated tasks (faster)
./scripts/run.sh --model openrouter/anthropic/claude-sonnet-4 --suite automated-only

# Run specific tasks
./scripts/run.sh --model openrouter/anthropic/claude-sonnet-4 --suite task_calendar,task_stock

# Skip uploading results
./scripts/run.sh --model openrouter/anthropic/claude-sonnet-4 --no-upload
```

> Model IDs must include their provider prefix (e.g. `openrouter/`, `anthropic/`, `openai/`). [OpenRouter](https://openrouter.ai) is the default routing provider.

## Available task categories

| Category         | Examples                                          | What's tested                            |
| ---------------- | ------------------------------------------------- | ---------------------------------------- |
| **Productivity** | `task_calendar`, `task_daily_summary`             | Event creation, time parsing, scheduling |
| **Research**     | `task_stock`, `task_events`, `task_market_research` | Web search, data extraction, synthesis |
| **Writing**      | `task_blog`, `task_email`, `task_humanizer`       | Content generation, tone, formatting     |
| **Coding**       | `task_weather`, `task_files`                      | Code generation, file operations         |
| **Analysis**     | `task_summary`, `task_spreadsheet_summary`, `task_eli5_pdf_summary` | Data processing, summarization |
| **Email**        | `task_email_triage`, `task_email_search`          | Inbox management, filtering              |
| **Memory**       | `task_memory`, `task_second_brain`                | Long-term memory, recall                 |
| **Skills**       | `task_clawdhub`, `task_skill_search`              | OpenClaw ecosystem integration           |
| **Knowledge**    | `task_openclaw_comprehension`                     | Docs comprehension                       |

The exact task list is defined under `tasks/` at the repo root — run `ls tasks/` (or read `tasks/TASK_TEMPLATE.md` to write a new one).

## Command Line Options

| Flag                     | Description                                                                   |
| ------------------------ | ----------------------------------------------------------------------------- |
| `--model MODEL`          | Model to test (e.g., `openrouter/anthropic/claude-sonnet-4`)                  |
| `--judge MODEL`          | Judge model for LLM grading; uses direct API when set                         |
| `--suite SUITE`          | `all`, `automated-only`, or comma-separated task IDs                          |
| `--runs N`               | Number of runs per task for averaging                                         |
| `--timeout-multiplier N` | Scale timeouts for slower models                                              |
| `--thinking LEVEL`       | Reasoning depth: `off`, `minimal`, `low`, `medium`, `high`, `xhigh`, `adaptive` |
| `--output-dir DIR`       | Where to save results (default: `results/`)                                   |
| `--no-upload`            | Skip uploading to leaderboard                                                 |
| `--register`             | Request an API token for submissions                                          |
| `--upload FILE`          | Upload a previous results JSON                                                |
| `--official-key KEY`     | Mark submission as official (or use `PINCHBENCH_OFFICIAL_KEY` env var)        |

## Token Registration

```bash
# Register for an API token (one-time)
./scripts/run.sh --register

# Run benchmark — auto-uploads with token
./scripts/run.sh --model openrouter/anthropic/claude-sonnet-4
```

For OpsAgents-internal runs against `openclaw-vertexai`, prefer `--no-upload` until results are reviewed; the public leaderboard is not the right home for half-finished or sandbox runs.

## Reading results

Results are saved as JSON in `results/`:

```bash
# Per-task scores
jq '.tasks[] | {task_id, score: .grading.mean}' results/0001_anthropic-claude-sonnet-4.json

# Failed tasks
jq '.tasks[] | select(.grading.mean < 0.5)' results/*.json

# Overall score
jq '{average: ([.tasks[].grading.mean] | add / length)}' results/*.json
```

Session transcripts are saved alongside as `results/{run_id}_transcripts/{task_id}.jsonl` for post-run analysis.

## Adding custom tasks

Create a markdown file in `tasks/` following `TASK_TEMPLATE.md`. Each task needs:

- YAML frontmatter (`id`, `name`, `category`, `grading_type`, `timeout`)
- Prompt section
- Expected behavior
- Grading criteria
- Automated checks (Python grading function)

## When to invoke this skill

- "Benchmark `claude-sonnet-4-6` on the calendar tasks"
- "Compare GPT-5 and Gemini 2.5 Pro on PinchBench"
- "Run the automated-only suite against our openclaw-vertexai"
- "Why is task_email_triage scoring 0.3 — show the transcript"
- "Submit these results to the leaderboard"
- "Add a new task that tests Vertex tier routing"

## When NOT to invoke this skill

- Ad-hoc smoke tests of `openclaw-vertexai` chat completions (use a direct curl against `/v1/chat/completions` instead — PinchBench is heavyweight).
- Pure latency measurement (PinchBench grades correctness, not TTFB; for latency profiling see the openclaw-master skill).
- Anything that needs to run without a working OpenClaw instance — PinchBench routes through OpenClaw by design.

## Leaderboard

Public results: [pinchbench.com](https://pinchbench.com). Per-model rankings, per-task breakdowns, historical trends.
