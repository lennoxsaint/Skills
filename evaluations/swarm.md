# Swarm evaluation

Version: 1.0.0

## What was tested

Two measurements were run on 19 Dec 2026:

1. **One safe read-only swarm trial** on the 13 existing skills in this repository (`lennoxsaint/Skills`).
   - **Gate:** Passed all four checks (13 independent skill folders, disjoint read-only slices, `file:line` disk verification, headroom available).
   - **Wave 1 (same-family discovery):** 3 lightweight read-only workers (`Gemini Flash`, disjoint slices of 4, 4, and 5 skills, six-part finish-line briefs, no job-title personas) returned **9 concrete, `file:line`-verified friction findings** with zero duplicates across slices.
   - **Three-lab Swarm Sweep:** Three labs (`Gemini 4 Neon`, `GPT-6.3 Astra`, and `Claude Opus 5.5`, read-only, `high` effort) independently verified findings on disk and scored every item on **Win**, **Shipping Risk**, and **Complexity worth it?**.
   - **Sweep outcome:**
     - **4 unanimous Ready-for-Yes wins** (unanimous Low Risk, High/Medium Win, Complexity Yes): missing `--skip-git-repo-check` in `council/references/routes.md`, 1-lab wording mismatch in `docs/council.md`, plain-text `SWEEP` line vs JSON ledger in `claude-conductor/SKILL.md`, and missing `council` dependency note in `README.md` for `ship-ready`.
     - **4 Hold / narrowed items:** caught 2 partly overstated claims (`t3-code-conductor` already reads `CONDUCTOR_HOME`; `email-triage-pro` already runs `gog --version`) and 2 medium-risk scope traps (`ambitious` deliverable path semantics; `save-10-percent` full JSON schemas vs 1-line `recovery_path` fix).
     - **1 Drop:** caught that bare relative `python3 scripts/...` paths in `save-10-percent` are a repo-wide convention across multiple skills, not a single-skill defect.
   - **Stop rule:** Stopped after Wave 1 + Round 1 Sweep with zero files edited in the audited skills.
2. **Blind two-lab trigger check** on 30 realistic prompts (15 positive including 4 explicit `"swarm"` requests on bad-fit single-thread tasks that must trigger `LOAD + NO-SWARM`, and 15 near-miss negatives competing against `council`, `ship-ready`, `hill-climb`, `t3-code-conductor`, `ambitious`, `strategy-prompt`, `loop`, and `goal`).
   - Prompts were shuffled and stripped of labels before classification.
   - **Gemini Flash:** `30 / 30` trigger decisions correct (`15/15` positive, `15/15` negative, `4/4` bad-swarm asks caught as `LOAD + NO-SWARM`).
   - **Claude Sonnet 5.5:** `30 / 30` trigger decisions correct (`15/15` positive, `15/15` negative, `4/4` bad-swarm asks caught as `LOAD + NO-SWARM`).

## Acceptance cases

| Case | Expected result | Measured? |
|---|---|---|
| Open-ended audit across many independent surfaces | Passes 4-part gate, runs same-family discovery wave, runs 3-lab Sweep, stops before edits/merge | Yes (1 read-only trial) |
| Explicit "swarm" ask on a single bug, greenfield design, plan, or 1 draft | Loads `swarm`, fails Earn-the-Right Gate, returns `NO-SWARM` and redirects to 1 session | Trigger + Gate call verified offline (`4/4` on 2 labs); not yet run end-to-end live |
| Batch sweep of 3+ PRs with overlaps and mixed risk | Deduplicates, scores Win / Risk / Complexity across 3 labs, groups unanimous Low-Risk separately from Holds/Drops, stops before merge | Read-only finding batch measured (`9 -> 4 Ready, 4 Hold, 1 Drop`); multi-PR git worktree run not yet measured |
| Single PR / doc three-lab review | Skips `swarm` and uses `council` | Verified in blind trigger check (`0` false positives) |
| Coupled 3-file feature or 2-PR check | Skips `swarm` and stays in one session | Verified in blind trigger check (`0` false positives) |
| Only 2 labs reachable during Sweep | Completes Sweep labeled `PARTIAL (2-lab)` instead of silently shrinking panel | Expected result only (all 3 labs responded in trial) |
| Diminishing returns or 85% quota reached | Stops launching waves, cleans up dropped branches, hands back one consolidated summary | Expected result only |

## Trigger cases

[`tests/swarm/trigger-cases.json`](../tests/swarm/trigger-cases.json) holds 22 unique prompts that should load the skill (17 swarm-worthy hunts/audits/batch sweeps + 5 explicit swarm/gating asks) and 22 near-miss prompts that should not. The repo's public 44-case bank is validated for structure and uniqueness by `scripts/skills.py validate`; the measured `30/30` blind check ran on a separate 30-prompt realistic set during development.

## Limits

- **Read-only trial only.** No live multi-PR code-editing swarm (with git worktrees, live CI, fix-once Round 2, and branch cleanup) has been measured yet.
- **Trial ran on this repository's own skills.** Results on a large production application codebase with flaky tests or heavy builds may behave differently.
- **Offline trigger check.** The `30/30` two-lab trigger check ran on author-written prompts in a clean 9-skill prompt, not noisy long-context sessions with dozens of installed skills.
- **Small sample.** One trial run; no A/B comparison against swarming without the skill.
