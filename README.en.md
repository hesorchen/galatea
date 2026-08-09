<h1 align="center">Galatea</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
  <a href="https://docs.claude.com/en/docs/claude-code"><img src="https://img.shields.io/badge/Claude%20Code-skill-8A63D2" alt="Claude Code"></a>
  <a href="https://developers.openai.com/codex"><img src="https://img.shields.io/badge/Codex-exec-111827" alt="Codex exec"></a>
  <a href="README.md"><img src="https://img.shields.io/badge/README-中文-informational" alt="中文"></a>
</p>

<p align="center"><strong>A goal-driven autonomous iteration skill — define a checkable rubric, then let the agent unattended-iterate: refine, self-grade, prune, explore, verify, closing in round after round until the goal is met.</strong></p>

<p align="center"><em>The name comes from the Pygmalion myth: a sculptor refines an ivory statue, Galatea, against the ideal in his mind until she is good enough — and comes to life.</em></p>

## The problem it solves

The hard part of running an agent autonomously toward an **open-ended / subjective** goal isn't model capability — it's the **lack of a judge**. When the agent is both player and referee, it tends to declare fake progress just to satisfy the loop, drifting further off course (the classic autonomous-agent failure mode).

Galatea compresses synchronous human involvement down to defining what "good" means. Once that is locked, the multi-agent loop explores, improves, evaluates, and verifies autonomously. During the run, a human can still steer the next round asynchronously through `human-guidance.md` without interrupting the loop.

## Design highlights

- **Two phases with a hard gate**: Phase 0 co-designs and freezes the rubric with you; Phase 1 runs unattended and keeps that frozen standard as its immutable judging authority.
- **Judge separated from executor**: each round an independent judge agent grades against the rubric; the agent making changes never grades its own work — no self-dealing.
- **Fresh context per round + on-disk memory**: the engine restarts the process each round (fresh context, resistant to context rot); cross-round memory lives entirely in `state.md` / `log.md` on disk.
- **Asynchronous human steering**: a human can edit `human-guidance.md` in natural language at any time; every fresh round reads it before planning, and the agent never modifies it, so guidance takes effect on the next round.
- **Never blocks**: anything needing a decision goes into `pending.md` and the loop moves on — it never hangs waiting for you.
- **Four knobs**: autonomy (propose-only / auto-fix objective / fully autonomous), impact boundary (directories and operations that are off-limits), runtime configuration (user-explicit backend / model mode / flags; model mode can be default or explicit, with no inference), post-convergence behavior (stop / tighten and re-sweep / move to next goal).
- **Stagnation circuit breaker**: if no progress (no new commit) for N consecutive rounds, the loop halts itself — no burning the budget spinning in place.
- **Event notifications**: on convergence / needs-decision / circuit-open / repeated failure, it pings you through a channel you configure (e.g. email), so unattended never means out of the loop.
- **Rubric quality self-check before freezing**: a bad rubric is a bad judge and wastes every round, so the rubric itself is checked against a quality checklist before it's locked.
- **Tiered adversarial review**: multi-subagent opposition kicks in only at high-stakes moments (passing a criterion / declaring convergence / getting stuck) — a prosecutor red-team vs. defender for acceptance to catch fake progress, two competing planners cross-critiquing to avoid tunnel vision — while ordinary small-step rounds stay lightweight.
- **Resource maximization within a hard safety line**: it's encouraged to fully leverage available compute (parallel sub-agents), installed skills, MCP servers, and tools instead of reinventing — while an **overriding environment safety line** forbids destructive / irreversible / out-of-scope / outbound actions under unattended, permission-skipped runs; when in doubt it hands the decision back to you.
- **Run report**: on any exit (converged / circuit-open / max-rounds / failed), a `run-report.md` is auto-generated — a flow-centric markdown overview (task flow diagram + per-round state changes + rubric state transitions + key decisions) so that after an unattended run a single flow diagram shows the whole journey at a glance.

## When to use / not use

**Use it** for tasks that have a goal, a definable notion of "done", and are iterable with feedback — e.g. bringing a set of documents up to a spec, getting a module's test suite fully green, producing a research report with adequate coverage, locating and fixing a reproducible bug, iterating a proposal until it can support a decision.

**Don't use it** for one-off small edits; for purely subjective tasks where no standard can be written (aesthetics / prose style — use "generate N variants and pick" instead); or for high-blast-radius, irreversible operations.

## Install

Copy the matching message below and send it to your agent — it will clone and install the skill for you:

Claude Code:

> Install the Galatea skill for me: clone https://github.com/hesorchen/galatea.git into `~/.claude/skills/galatea`, then remind me to restart the session to use it.

Codex:

> Install the Galatea skill for me: clone https://github.com/hesorchen/galatea.git into `~/.codex/skills/galatea`, then remind me to restart the session to use it.

Manual install for Claude Code:

```bash
git clone https://github.com/hesorchen/galatea.git ~/.claude/skills/galatea
```

Manual install for Codex:

```bash
git clone https://github.com/hesorchen/galatea.git ~/.codex/skills/galatea
```

After install, **restart your session** (the skill list is scanned at startup), then say "galatea" or describe a goal to trigger it.

## Usage

1. Invoke it and state your goal.
2. **Phase 0**: the skill spins up a dedicated, **git-managed task directory** for the goal, then works with you to break the goal into a checkable rubric, confirms and freezes it, and generates the per-round `iterate-prompt.md` plus the human steering entry point `human-guidance.md`. (If the goal is to work on an existing repo, it operates inside that repo instead.)
3. **Phase 1**: start the unattended loop with the Phase 0-generated `galatea-run.sh` (run it in a persistent environment / tmux so disconnects don't matter). The script freezes the backend, model mode, flags, and PATH tweaks the user explicitly chose; do not rely on engine auto-detection. If the run drifts, edit `human-guidance.md` with free-form guidance. The agent never modifies that file and reads it before planning the next round. If guidance conflicts with the frozen rubric or safety boundaries, those constraints win and the conflict goes to `pending.md`.

   There are two model modes:
   - `default`: omit `--model` and use the current default model configured by the `claude` / `codex` CLI. Use this when the user does not know which models are available.
   - `explicit`: append `--model <model>` to the flags when the user wants to pin a known model.

   Codex default-model example:

   ```bash
   export GALATEA_AGENT_BACKEND=codex
   export GALATEA_CODEX_FLAGS='--dangerously-bypass-approvals-and-sandbox'
   bash engine/loop.sh <goal-directory> [max-rounds]
   ```

   Codex explicit-model example:

   ```bash
   export GALATEA_AGENT_BACKEND=codex
   export GALATEA_CODEX_FLAGS='--dangerously-bypass-approvals-and-sandbox --model gpt-5.5'
   bash engine/loop.sh <goal-directory> [max-rounds]
   ```

   Claude Code default-model example:

   ```bash
   export GALATEA_AGENT_BACKEND=claude
   export GALATEA_CLAUDE_FLAGS='--dangerously-skip-permissions'
   bash engine/loop.sh <goal-directory> [max-rounds]
   ```

   Claude Code explicit-model example:

   ```bash
   export GALATEA_AGENT_BACKEND=claude
   export GALATEA_CLAUDE_FLAGS='--dangerously-skip-permissions --model claude-opus-4-8'
   bash engine/loop.sh <goal-directory> [max-rounds]
   ```

   If the backend executable is not on the default `PATH`, write the user-provided `export PATH=...:$PATH` into `galatea-run.sh`. The engine repeatedly runs one round with a fresh context; it backs off exponentially on usage limits, halts itself if there's no progress for several rounds, and exits automatically once converged. Each round's output lands in `<goal-directory>/logs/` for post-mortems.
   For notifications, point the `GALATEA_NOTIFY_CMD` env var at your own notify command (see the email example in `engine/notify.sh`).

## Safety

- The unattended loop relies on skipping interactive confirmation: Claude defaults to `--dangerously-skip-permissions`, and Codex defaults to `codex exec --dangerously-bypass-approvals-and-sandbox`. **Set the impact boundary in Phase 0 first** (no push / no delete / off-limit directories) and run it in an isolated environment.
- By default each round's passing changes are committed via `git commit` as a checkpoint, so a bad round can be reverted.

## Layout

```
galatea/
├─ SKILL.md                  # Core: Phase 0 co-design protocol + Phase 1 loop spec + behavior constraints
├─ engine/
│  ├─ loop.sh                # The outer loop engine (fresh-context restart + usage backoff + convergence exit)
│  ├─ circuit_breaker.sh     # Stagnation circuit breaker: halt after N consecutive rounds with no progress
│  └─ notify.sh              # Key-event notifications (GALATEA_NOTIFY_CMD; includes email example)
├─ templates/                # Starter templates for each output file
│  ├─ rubric.template.md     # Checkable rubric (frozen in Phase 0)
│  ├─ iterate-prompt.template.md   # Per-round instruction (executed repeatedly in Phase 1)
│  ├─ finalize-prompt.template.md  # Post-convergence wrap-up instruction
│  ├─ galatea-run.template.sh      # Launcher script freezing backend / model mode / flags
│  ├─ state.template.md      # Cross-round memory: current state snapshot
│  ├─ log.template.md        # Cross-round memory: append-only round log
│  ├─ pending.template.md    # Items needing your decision
│  ├─ human-guidance.template.md # Human-written, agent-read-only steering channel
│  ├─ run-report.template.md # Run overview report
│  └─ gitignore.template     # .gitignore for the task directory
├─ README.md                 # Chinese
├─ README.en.md              # English
└─ LICENSE
```

## Status

v1.0.0. Issues / PRs welcome.

## License

MIT
