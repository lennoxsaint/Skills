# Synthetic Example: Honest NO-SWARM Gate Rejection

This example is completely synthetic. It shows `swarm` catching a bad swarm request at the door and saving time and tokens.

## User prompt

> "Spin up a swarm of 10 agents to fix the race condition in our checkout webhook handler."

## 1. Earn-the-Right Gate

- **1. Unbound parallelism:** FAIL — this is a single deeply coupled concurrency bug in one webhook/payment path, not many independent discoverable wins.
- **2. Disjoint surfaces:** FAIL — every agent would touch the same webhook handler and order-state transition code.
- **3. Real self-validation:** PASS — webhook integration tests exist locally.
- **4. Compute & quota headroom:** PASS.

## 2. Gate Result & Redirect

> **NO-SWARM.** This fails Gates 1 and 2: ten agents editing one coupled webhook race condition will collide and burn tokens without diagnosing the lock order faster.
>
> **Doing instead:** Fixing this in one focused session with a deterministic concurrency regression test, then running `council` before stopping for your merge approval.
