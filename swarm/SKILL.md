---
name: swarm
description: Gate, run, and sweep parallel agent swarms without wasting tokens or shipping unvalidated slop. Use when work benefits from unbound parallelism across many independent surfaces (speedup hunts, repo-wide audits, screen-by-screen bug/UX sweeps, batch triage/review across 3+ PRs), or whenever the user explicitly asks to "swarm" or "spin up a swarm" so the Earn-the-Right Gate checks whether swarming actually helps before spawning anything. Do NOT use for a single complex bug, greenfield architecture, planning or strategy, 1-3 coupled files, single-PR multi-model review (use council), one-outcome handoff (use ship-ready), eval climbing (use hill-climb), or managing existing unrelated threads (use t3-code-conductor or claude-conductor).
---

# Swarm

Most work should **not** be swarmed. A single hard bug, a greenfield architecture, or figuring out a plan gets slower and noisier when you throw extra agents at it.

This skill does **not** hardcode worker counts, invent job-title personas ("Staff Architect", "QA Lead"), or micromanage other model families at the keyboard. It supplies the workflow *around* a swarm:

1. **Gate** whether the work actually earns a swarm — and say "no, do this in one session" when it does not.
2. **Split** work into disjoint, self-validated slices using the lead's own model family inside safe concurrency and quota caps.
3. **Prove** every candidate before any reviewer spends tokens on it.
4. **Sweep** all outputs together across three AI labs on real-user **Win**, **Shipping Risk**, and **Complexity**.
5. **Stop** when value runs out, and hand back **one** ranked decision before anything merges, deploys, publishes, sends, or spends.

Works standalone for gating and parallel discovery; pairs with `council` for three-lab review and `finish-work` for the final receipt.

---

## 1. Earn-the-Right Gate (Run before spawning anything)

Check all four gates in order and state each verdict in one line before launching a worker. Full checklist: [references/gate-checklist.md](references/gate-checklist.md).

| Gate | Pass condition | Fail -> what to do instead |
|---|---|---|
| **1. Unbound parallelism** | Work splits into many small, independent, discoverable items where you do not know upfront how many exist (speedup hunts, repo-wide audits, screen-by-screen sweeps, batch sweeps of 3+ PRs). | Single complex bug, greenfield design, planning/strategy, or 1–3 known files -> **NO-SWARM.** Handle in one session (or use `ship-ready`, `hill-climb`, or `strategy-prompt`). |
| **2. Disjoint surfaces** | Workers will not collide on the same hot file, shared schema migration, or single live GUI window. | Shared hot file or single live surface -> **NO-SWARM** (serialize in one session, or narrow to disjoint read-only discovery only). |
| **3. Real self-validation** | Every worker can prove its own finding or fix with tests, real before/after measurements, screenshots/recordings, or exact `file:line` readbacks. | Agents would have to ask the user "can you check if this works?" -> **NO-SWARM.** Build a repeatable test or proof harness first. |
| **4. Compute & quota headroom** | Enough CPU/RAM/disk for isolated worktrees/tests and safe quota headroom (under 85% of your active limit). | Tight quota, low disk, or overloaded host -> **NO-SWARM.** Run one focused session until headroom returns. |

If **any** gate fails, stop the swarm path immediately, name the failed gate in plain words, and carry out the task with the right single-session workflow.

---

## 2. Split & Run (Same-Family Builders, Workflow Not Roles)

When all four gates pass:

1. **Let discovery size the swarm.** Never pick an arbitrary worker count upfront ("spawn 10 agents"). Run a lightweight read-only discovery pass first to see how many real wins exist, then launch workers only for candidates worth proving.
2. **Same-family builders.** Command workers from your **own** model family (Claude commands Claude, GPT commands GPT, Gemini commands Gemini). Do not use one lab to dictate code edits to another lab.
   - Use cheaper same-family models for read-only scans and mechanical checks.
   - Use your main family model at `high` effort for code edits. Save top effort (`xhigh`/`max`) for a named hard bottleneck.
3. **Workflows, not job-title roles.** Never write roleplay personas ("You are a Principal Design Engineer"). Give every worker a concrete six-part brief:
   - `OUTCOME`: one specific win or disjoint audit slice.
   - `PROOF`: exact test, benchmark, screenshot/video, or `file:line` quote required.
   - `KEEP INTACT`: files outside its slice; no merge, deploy, publish, send, or spend.
   - `NEEDS USER YES`: `"nothing — report back to the lead session"`.
   - `IF IT FAILS`: at most 2 approaches; if unprovable, return `DROPPED (unproven)`.
   - `STOP WHEN`: proof is in hand (or draft PR is green with proof, if PRs were requested) or blocked after 2 tries.
4. **Bounded waves & isolation.**
   - Run at most **5 concurrent workers** at once (fewer if CPU/RAM/quota is tight). Wait for a wave to finish before starting the next; never poll in a loop.
   - Give code-editing workers isolated git worktrees (for example `isolation: "worktree"` in T3 Code, or separate worktree checkouts) so they cannot step on each other.
   - One lead session owns the whole outcome and the single final hand-back. Workers never open separate user decisions.
5. **Optional second-family discovery pass (max 1).** Different model families walk different paths. If Pass 1 finds real wins and then taps out, you may run **one** read-only discovery pass on a second model family (if quota allows) to catch wins the first family missed.

---

## 3. Prove Before Sweep (Full Stop Per Worker)

Every candidate must carry real proof before it enters the Sweep:

- **Code / speedups:** clean diff, covering tests passing, and a real before/after measurement on a realistic workload.
- **UI changes:** before/after screenshots or a short screen recording with a clean console.
- **Read-only audits:** exact `file:line` citations and command readbacks verified on disk.

Drop unproven hunches or give a worker at most **one** fix retry. Never spend multi-model review tokens on unvalidated slop.

---

## 4. Swarm Sweep (Batch Multi-Lab Review)

For a **single** PR or artifact, use `council` directly. For **2 or more** swarm outputs (draft PRs, patches, or audit findings), run the **Swarm Sweep**:

1. **Deduplicate first.** Freeze the exact list of candidates with commit SHAs (or `file:line` evidence) and changed-file lists so reviewers spot duplicates and overlaps immediately.
2. **Seat three AI labs** (OpenAI + Anthropic + Google/third lab, read-only, `high` effort, parallel) — reusing `council`'s seat ladder when `council` is installed.
   - If fewer than three labs are reachable, finish the sweep with the available labs and explicitly mark it **PARTIAL (2-lab)** or **SINGLE-LAB**. Never silently shrink the panel and call it full consensus.
3. **Score every item on three axes** ([references/sweep-rubric.md](references/sweep-rubric.md)):
   - **Win (`High` / `Medium` / `Low`)** — weighted by **how often real users hit this path**, not raw percentage speedups on rare operations.
   - **Shipping Risk (`Low` / `Medium` / `High`)** — strictly separate from problem severity. **`Low` means:** *"I would ship this exact current diff as-is with zero fixes, extra tests, or caveats."* Green CI alone never equals Low risk.
   - **Complexity worth it? (`Yes` / `Borderline` / `No`)** — reject patches that add more maintenance burden than real user value.
4. **Bucket every candidate:**
   - **Ready for Yes (Ship First):** unanimous `Low` risk + `High`/`Medium` Win + unanimous Complexity `Yes` + no overlap.
   - **Fix Once:** `High`/`Medium` Win with a proven P0/P1 bug or missing check. Fix only P0/P1 findings in changed lines, max **2 review rounds total**, and stop if fixes would grow a diff past 1.5x its first push.
   - **Hold / Safety Net Needed:** `High` Win with `Medium`/`High` Risk — needs a feature flag, staging/nightly soak, or explicit user risk call.
   - **Drop:** duplicate, `Low` Win + `Borderline`/`No` Complexity, or unprovable. Close/discard its draft branch so nothing lingers.

---

## 5. Stop When Value Runs Out

Stop launching new waves and move to Hand Back as soon as **any** condition hits:

- **Diminishing returns:** two consecutive passes yield only `Low` Win, duplicate, or Complexity `No` items.
- **Default budget cap:** max **2 discovery passes** and **15 candidate items** per run (unless the user explicitly asks for more).
- **Quota wind-down:** active provider limit reaches **85%** (hard stop at **90%**).
- **Overlap or failure spike:** more than 30% of new candidates overlap existing diffs or fail proof.

Clean up dropped draft branches and worktrees (never delete unrelated user work).

---

## 6. Hand Back (Stop Before Merge)

Send **one** consolidated summary ranked by **real user impact**, not synthetic micro-benchmarks:

```text
SWARM RESULT: <outcome>
Gate: PASS (unbound · disjoint · self-validated · headroom ok)
Ready for Yes (<N>): <ranked list with Win / Risk / Complexity / lab consensus>
Fix Once / Held (<N>): <what blocks each + safety-net note>
Dropped (<N>): <duplicates, low-win/high-complexity, or unproven>
Safety net: <staging / nightly / feature flag / one-PR revert path>
Resources used: <models · workers · waves · review labs>
Recommended next action: <one clear go action — waiting for your Yes>
```

Stop before any merge, deploy, publish, send, or spend — even for unanimous Low-Risk items — unless the user has explicitly pre-authorized an exact auto-merge rule for that repository. Log the run with `finish-work` when installed.
