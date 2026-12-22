# Earn-the-Right Gate & Wave Caps

Run this check before spawning any swarm worker.

## 1. The four gates (all must pass)

1. **Unbound parallelism:** You expect an unknown number of small, independent wins across many files, screens, routes, PRs, or tasks.
   - *Pass examples:* "Find every 10x runtime speedup in this repo", "Audit every screen for dead buttons and empty states", "Sweep these 10 open perf PRs".
   - *Fail examples:* "Fix this race condition", "Design our new auth system", "Build a 3-file feature", "Write our pricing strategy", "Review this one PR".
2. **Disjoint surfaces:** Workers will not edit the same hot file, run conflicting migrations, or fight over one live app window.
3. **Real self-validation:** Each worker can prove its own result with tests, real benchmarks, screenshots/video, or exact `file:line` readbacks. If the user would have to manually test every branch to see if it works, stop — fix the test/proof setup first.
4. **Compute & quota headroom:** Machine CPU/RAM/disk can handle isolated worktrees and test runs, and active model limits are below 85%.

## 2. Default wave & budget guardrails

| Guardrail | Default limit | Why |
|---|---|---|
| Concurrent workers | **Max 5** active at once | Prevents CPU/RAM thrashing, merge collisions, and runaway token burn |
| Discovery passes | **Max 2** (optional second model family on pass 2) | Catches different bottlenecks without infinite hunting |
| Candidate items | **Max 15** per run (unless expanded by user) | Keeps the final Sweep legible and reviewable |
| Review rounds | **Max 2** per item, P0/P1 in changed lines only | Prevents infinite nitpick loops and diff bloat |
| Diff growth cap | **<= 50%** over first push during fixes | Forces small, surgical fixes instead of scope creep |
| Quota wind-down | **85%** (hard stop at **90%**) | Keeps active accounts usable for interactive work |
| Diminishing returns | Stop after **2** consecutive Low-win / duplicate checks | Stops the swarm when value runs out |

## 3. Redirect table when a gate fails

| What the task actually is | Use instead |
|---|---|
| Single bug or targeted 1–3 file fix | One focused session (or `ship-ready`) |
| Single PR or doc needing three-lab review | `council` |
| Long task climbing a measured eval bar | `hill-climb` |
| Business or architecture decision | `strategy-prompt` |
| Polishing one local draft | `loop` |
| Managing existing unrelated threads | `t3-code-conductor` or `claude-conductor` |
