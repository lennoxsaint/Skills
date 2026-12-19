# Swarm Sweep Rubric (Three-Lab Batch Review)

Use this rubric whenever a swarm produces 2 or more candidate changes, draft PRs, or verified audit findings. Every review seat gets the exact same frozen snapshot (commit SHAs, diffs or `file:line` proof, and worker test/benchmark outputs) and reviews read-only at `high` effort.

## Reviewer prompt template

```text
You are reviewing a batch of swarm outputs independently (read-only, start no subagents).
Score EVERY item below on three axes. Do not mix problem severity with shipping risk.

Axes:
1. WIN (High / Medium / Low):
   How meaningful is this win for real users? Weight by how often users actually hit this path.
   A huge speedup on a path hit once a week is Low. A modest speedup or fix on a path hit every minute is High.

2. SHIPPING RISK (Low / Medium / High):
   What is the risk of shipping THIS EXACT DIFF right now?
   - Low = I would ship this exact current diff as-is with ZERO fixes, extra tests, or caveats. Green CI alone does NOT make a PR Low risk.
   - Medium = Real uncertainty, missing edge-case proof, or non-trivial blast radius; needs a fix, test, or staged rollout.
   - High = Likely regression, security/data risk, broad surface change, or unverified core path.

3. COMPLEXITY WORTH IT? (Yes / Borderline / No):
   Does this change introduce more maintenance complexity than its real-world win is worth?

Also flag:
- Exact duplicates or overlapping diffs between items in this batch.
- P0/P1 bugs ONLY in lines changed by that item (label everything else non-blocking/out-of-scope).

Return one compact table plus <=3 lines per item explaining any Medium/High risk, Complexity=No, or P0/P1 blocker.
```

## Consensus & bucketing rules

| Bucket | Requirement across review seats | Action |
|---|---|---|
| **Ready for Yes** | Unanimous `Low` risk + majority `High` or `Medium` Win + unanimous Complexity `Yes` + zero open P0/P1 + no file overlap | Put in the recommended batch for the user's explicit Yes. Never merge without user approval unless pre-authorized. |
| **Fix Once** | `High` or `Medium` Win, but a seat proved a real P0/P1 bug or missing proof | Run at most 1 scoped fix pass (max 2 review rounds total, diff growth <=50% of first push), then re-sweep. |
| **Hold / Safety Net Needed** | `High` Win with `Medium` or `High` Risk, or unresolved model disagreement after round 2 | Keep out of the low-risk batch. Surface separately with trade-offs and a rollout safety net (staging, nightly, or feature flag). |
| **Drop** | Duplicate, `Low` Win + `Borderline`/`No` Complexity, or unprovable claim | Close draft PR / discard branch and record in the Dropped list so nothing lingers. |

## Honesty rules

- **Never shrink the panel silently.** If a third lab is unavailable, label the sweep `PARTIAL (2-lab)` (or `SINGLE-LAB`) and name the missing lab.
- **Stop at round 2.** Only P0/P1 bugs in changed lines or failing proof send an item back; nits become follow-ups.
