# Swarm

Swarm helps your agent decide whether a task actually earns a parallel agent swarm — and runs the workflow around it when it does.

Most work should not be swarmed. A single hard bug, a greenfield architecture, or figuring out a plan gets slower and noisier with extra agents. This skill puts a four-part gate at the door, keeps parallel builders in the lead's own model family with real proof, sweeps all outputs together across three AI labs on real-user Win, Shipping Risk, and Complexity, and stops before anything merges or ships.

## When it runs

- "Hunt across this repository for 10x runtime speedups, prove each one with real benchmarks, and stop before merge."
- "Audit every screen in our app for dead buttons, clipping, and broken empty states, prove each with a screenshot, and rank by user impact."
- "Do a PR sweep across these 12 open performance PRs: score win vs shipping risk with three AI labs, drop duplicates, and tell me which ones are safe."
- "Spin up a swarm of 10 agents to fix the checkout race condition." *(Loads the skill so the Earn-the-Right Gate catches it, says NO-SWARM, and redirects to one focused session.)*

Do not use it for a single bug, greenfield design, planning, 1–3 coupled files, single-PR multi-model review ([Council](council.md)), one-outcome handoff ([Ship-ready](ship-ready.md)), eval climbing ([Hill Climb](hill-climb.md)), or managing existing unrelated threads ([T3 Code Conductor](t3-code-conductor.md) / [Claude Conductor](claude-conductor.md)).

## How it works

1. **Earn-the-Right Gate.** Four checks before spawning a single worker: unbound parallelism, disjoint surfaces, real self-validation, and compute/quota headroom. If any fails, the skill stops the swarm path and runs the right single-session workflow instead.
2. **Split and run (same-family builders, workflow not roles).** Discovery sizes the work — no fixed agent count upfront and no job-title personas. The lead commands workers in its own model family (cheaper same-family models for read-only scans, main model at `high` effort for edits), capped at 5 concurrent workers in isolated git worktrees. One optional second-family read-only discovery pass is allowed if pass 1 taps out.
3. **Prove before sweep.** Every candidate carries real tests, before/after timings, screenshots/video, or exact `file:line` readbacks before any reviewer spends tokens on it.
4. **Swarm Sweep (three AI labs).** For 2 or more outputs, three labs score every item together on **Win** (weighted by real user frequency), **Shipping Risk** (Low means ship this exact diff as-is with zero caveats — green CI alone is never enough), and **Complexity worth it?**. Duplicates are dropped, P0/P1 fixes get at most 1 pass (2 rounds max, <=50% diff growth), and partial panels are labeled honestly.
5. **Stop when value runs out.** Stops automatically on diminishing returns (2 consecutive Low-win/duplicate passes), default budget cap (2 discovery passes / 15 candidates), 85% quota wind-down, or >30% overlap/proof failures.
6. **Hand back.** One consolidated ranked summary with safety-net notes, resource usage, and one clear go action — stopped before merge, deploy, publish, send, or spend.

## What it will not do

- It will not swarm a single complex bug, greenfield architecture, or strategy decision.
- It will not hardcode worker counts or invent fake roleplay personas.
- It will not merge, deploy, publish, send, or spend without your explicit Yes — even on unanimous Low-Risk PRs (unless you pre-authorized an exact auto-merge rule).
- It will not silently shrink a three-lab sweep to two labs and call it full consensus.

## Install

Swarm pairs with [Council](council.md) for three-lab review (and [Finish Work](finish-work.md) for receipts):

```bash
git clone --depth 1 https://github.com/lennoxsaint/Skills.git
python3 Skills/scripts/skills.py install swarm council --host claude
```

Use `--host codex` for Codex, or `--host both` for both. Start a new session if the skill does not show up right away.

Then try:

```text
Use swarm: check if this repo-wide speedup hunt earns a swarm, prove each win in parallel, sweep the results with three labs, and stop before merge.
```

## What you need

A host that can spawn subagents or isolated worktree tasks (such as T3 Code, Claude Code, or Codex). For the three-lab Swarm Sweep, install `council` and have reviewers from three AI labs your agent can reach.

## Files in the skill

| File | What it is |
|---|---|
| `SKILL.md` | The Earn-the-Right Gate, wave rules, proof bar, Sweep, stop rules, and hand-back |
| `references/gate-checklist.md` | Four-part gate checklist, wave/budget caps, and single-session redirect table |
| `references/sweep-rubric.md` | Exact three-lab Swarm Sweep prompt template and consensus bucketing rules |
| `agents/openai.yaml` | Codex and agent UI metadata |

Synthetic examples live in [`examples/swarm/`](../examples/swarm/sample-sweep.md) (passing sweep) and [`examples/swarm/sample-gate-no.md`](../examples/swarm/sample-gate-no.md) (honest NO-SWARM rejection). The test evidence is in the [evaluation](../evaluations/swarm.md).

## Changelog

**1.0.0** (19 Dec 2026) - first public release. Tested with a blind two-lab trigger evaluation (30/30 on Gemini Flash and 30/30 on Claude Sonnet 5.5) and one safe read-only swarm trial on `lennoxsaint/Skills`.
