# Synthetic Example: Passing Swarm Run & Three-Lab Sweep

This example is completely synthetic. It shows the shape of a real `swarm` run on a made-up local note app (`notebook-cli`) where the user asks for an open-ended performance hunt.

## User prompt

> "My friend looked at `notebook-cli` and swore there's a 10x runtime speedup hiding in there. Hunt across the repo, prove every real win, sweep them with three labs, and stop before merge."

## 1. Earn-the-Right Gate

- **Unbound parallelism:** PASS — unknown number of independent bottlenecks across indexing, search, rendering, and startup.
- **Disjoint surfaces:** PASS — separate modules (`src/index.ts`, `src/search.ts`, `src/render.ts`, `src/startup.ts`) in isolated git worktrees.
- **Real self-validation:** PASS — repo has `npm test` (184 unit tests) plus `npm run bench -- --corpus fixtures/10k-notes`.
- **Compute & quota headroom:** PASS — local CPU idle, active account at 42% weekly.

## 2. Discovery & Same-Family Workers

- **Pass 1 (read-only scan, 3 cheaper same-family workers):** found 6 candidate hotspots; dropped 1 immediately (rare import command run once per install).
- **Worker Wave 1 (5 isolated worktrees, same-family main model):** built and benchmarked 5 draft PRs (`#41`–`#45`). All 5 passed `npm test` with before/after numbers.
- **Pass 2 (second-family read-only discovery):** found 1 more win (`#46` regex recompilation in live highlight loop), then yielded only low-value micro-opts -> **stopped on diminishing returns**.

## 3. Swarm Sweep (3 labs: OpenAI + Anthropic + Google, read-only, `high` effort)

| PR | Change | User frequency | Win | Risk (3 labs) | Complexity worth it? | Bucket |
|---|---|---|---|---|---|---|
| `#41` | Reuse compiled search regex across lines | Every keystroke | High | Low / Low / Low | Yes / Yes / Yes | **Ready for Yes** |
| `#42` | Stream index manifest instead of double JSON parse | Every launch | High | Low / Low / Low | Yes / Yes / Yes | **Ready for Yes** |
| `#46` | Cache markdown token lookup in preview pane | Every scroll | Medium | Low / Low / Low | Yes / Yes / Yes | **Ready for Yes** |
| `#43` | Parallelize tag backfill with worker pool | Weekly bulk edit | Medium | Med / Med / Low | Borderline / Yes / Borderline | **Hold (Safety Net)** |
| `#44` | Memoize frontmatter parser (missing invalidation on rename) | Every file save | High | High / Med / High | Yes / Yes / Yes | **Fix Once -> Ready (R2)** |
| `#45` | Custom allocator for export folder scan | Rare export | Low | Med / Low / Med | No / No / No | **Drop** |

- **Fix Once (`#44`):** Fixed cache invalidation on file rename (+14 lines, under 50% growth cap), re-ran `npm test` + rename regression test, re-swept in Round 2 -> unanimous `Low` risk -> moved to **Ready for Yes**.
- **Dropped (`#45`):** Closed draft PR and removed worktree (rare path + added complexity).

## 4. Hand Back (Stopped before merge)

```text
SWARM RESULT: Hunt for runtime speedups in notebook-cli
Gate: PASS (unbound · disjoint · self-validated · headroom ok)
Ready for Yes (4):
  1. PR #41 — Search keystroke latency 142ms -> 19ms (High win · unanimous Low risk · Complexity Yes)
  2. PR #42 — Cold startup 610ms -> 240ms (High win · unanimous Low risk · Complexity Yes)
  3. PR #44 — Save-loop frontmatter parse 38ms -> 4ms (High win · unanimous Low risk after R2 fix · Complexity Yes)
  4. PR #46 — Preview scroll frame drops eliminated (Med win · unanimous Low risk · Complexity Yes)
Hold / Separate Call (1):
  - PR #43 — Worker-pool tag backfill (Med risk on concurrent writes; recommend nightly soak or skip)
Dropped (1):
  - PR #45 — Export folder scan custom allocator (Low user frequency, Complexity No; draft PR closed)
Safety net: All 4 ready PRs are independent, green on CI, and revert cleanly in one commit each.
Resources used: 2 discovery passes · 6 worktree workers (max 5 concurrent) · 3-lab sweep (2 rounds on #44, 1 round on rest).
Recommended next action: Approve merging the 4 unanimous Low-Risk PRs (#41, #42, #44, #46) and leave #43 parked. Waiting for your Yes.
```
