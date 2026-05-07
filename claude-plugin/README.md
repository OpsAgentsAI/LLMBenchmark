# PinchBench — Claude plugin

This folder packages the PinchBench benchmark as a **private Claude plugin**, installable directly from the OpsAgents fork at `OpsAgentsAI/LLMBenchmark`. It is intentionally not registered in the public MSApps marketplace.

The plugin is a thin Claude-facing wrapper. The actual benchmark runtime (`scripts/`, `tasks/`, `tests/`, `pyproject.toml`, `Dockerfile.benchmark`) lives at the **repo root** and is reused unchanged from the upstream `pinchbench/skill` fork.

## What's inside

```
claude-plugin/
  .claude-plugin/
    plugin.json           # plugin manifest (name, version, author, bundled skills/commands)
  skills/
    pinchbench/
      SKILL.md            # the skill Claude loads on demand to drive a benchmark run
  commands/
    pinchbench-run.md     # /pinchbench-run — kick off a benchmark run
    pinchbench-results.md # /pinchbench-results — summarize the latest run
  README.md               # this file
```

## Installing in Claude Code

Until/unless this plugin is added to a marketplace, install it by pointing Claude Code at the repo:

1. **Clone the repo locally** (one time):
   ```bash
   gh repo clone OpsAgentsAI/LLMBenchmark
   ```
2. **Register the plugin path** in your Claude Code settings (Settings → Plugins → Add local plugin) and point it at:
   ```
   <path-to-clone>/LLMBenchmark/claude-plugin
   ```
3. Restart the Claude Code session. You should see:
   - `/pinchbench-run` and `/pinchbench-results` in the slash-command palette
   - The `pinchbench` skill available to invoke (or auto-trigger on benchmark-related prompts)

## Running a benchmark via the plugin

```
/pinchbench-run model=openrouter/anthropic/claude-sonnet-4 suite=automated-only
```

The slash command reads arguments from your message, then delegates to the `pinchbench` skill. The skill runs `./scripts/run.sh` from the repo root and summarizes the resulting JSON.

For OpsAgents-internal runs against `openclaw-vertexai`, default to `--no-upload`. The public leaderboard is not the right destination for sandbox or in-progress runs.

## Why `claude-plugin/` and not the repo root?

The repo root is the upstream PinchBench skill — `pinchbench/skill` ships `SKILL.md` at the root for OpenClaw to load. We keep that intact and put the **Claude plugin** packaging in a sibling folder so:

1. Upstream rebases stay clean (`upstream/main` doesn't conflict with our plugin scaffolding).
2. The benchmark runtime and the Claude plugin shell stay in one repo (one source of truth).
3. The plugin is opt-in — installing it doesn't pull the upstream `SKILL.md` into Claude Code automatically; the bundled skill at `claude-plugin/skills/pinchbench/SKILL.md` is the one Claude loads.

## Updating

When upstream `pinchbench/skill` ships a new task or scoring change:

```bash
git fetch upstream
git merge upstream/main
# Reconcile any drift between the upstream root SKILL.md and claude-plugin/skills/pinchbench/SKILL.md
# Bump version in claude-plugin/.claude-plugin/plugin.json
git commit -m "Sync upstream PinchBench + bump plugin version"
git push
```

The plugin's bundled SKILL.md is allowed to drift from the upstream root SKILL.md — the upstream copy is what OpenClaw loads, the bundled copy is what Claude Code loads. Keep the task list in sync; let the OpsAgents-specific notes (Vertex tier guidance, openclaw-vertexai context, no-upload defaults) live only in the bundled copy.

## Links

- Upstream: https://github.com/pinchbench/skill
- Fork: https://github.com/OpsAgentsAI/LLMBenchmark
- Leaderboard: https://pinchbench.com
- OpenClaw: https://github.com/openclaw/openclaw
