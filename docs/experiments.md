# Empirical Studies and Failure-Mode Postmortems

Selected engineering experiments from building and running `warehouse-fleet`. These notes summarize observed defects, protocol changes, and bounded validation runs rather than claiming general multi-agent benchmarks.

---

## 1. Nonblocking Scheduling and Coalesced Queues

**Problem:** Running four LLM-driven robots behind a shared barrier stalls the entire warehouse floor whenever one robot waits on model inference.

**Change:** Decoupled movement ticks (1,500 ms) from inference completion with a bounded per-robot queue and FIFO admission matching server slots (`InferenceQueue`). Repeated queued events coalesce, aging prevents constant traffic checks from starving older work, and models always observe fresh state when their queue turn begins.

**Failure mode caught in live testing:** Ordinary idle reminders preempted useful active inference calls. Regression tests and priority rules now ensure urgent traffic or low-battery events can cancel optional calls, while routine idle reminders never abort productive in-flight work. Cancellation propagates directly to the underlying HTTP request.

**Stale-decision defense:** Before applying any returned decision, the runner re-validates route, parcel ownership, lifecycle, and position relevance against the current menu. Obsolete answers are discarded and recorded as stale rather than silently turning into unintended waits.

---

## 2. Yielding and Passage Deadlock Repairs

**Problem:** A parallel shift completed four deliveries and then stalled after turn 391. Two root causes were reproduced in tests:
1. An idle robot executing `move_aside` triggered a new trip back to parking instead of holding clear.
2. `task_assigned` inference calls were invalidated on every ordinary cell step, causing `reconsider()` to repeatedly reissue the same prompt.

**Fix:**
* An idle robot that retreats now stays stationary until passage completes, its own need changes, or a 64-turn upper bound expires.
* Negotiated passage (`request_pass` / `yield_pass` with `hold_position`) is tied to physical passage completion (including destination arrival when the contested cell is the destination), independent of free-form radio narration.
* Assignment contexts ignore ordinary progress steps along the same route while keeping route, parcel, and lifecycle invalidation checks intact.
* Obsolete traffic holds are released before movement without blocking on HTTP abort completion.

---

## 3. Compact Observation Prompt Engineering

**Goal:** Reduce prompt token overhead and context clutter without altering engine physics, negotiation rules, or model personalities.

**Changes tested against the baseline formatter:**
* Moved repeated yielding and charger-exit rules into the cached system prefix.
* Under random idle assignment, filtered observations to the robot's own active orders and only the other robots involved in its current conflict or open interactions (preserving full raw observations in replay archives).
* Removed duplicate participant listings between conflict descriptions and the `Others` summary, and dropped redundant acknowledgment reminders while keeping silence an explicit valid choice.

**Method:** Evaluated across 12 matched scenarios (4 captured live observations + 8 engine-generated fixtures covering assignment, pickup, carrying, packing, full charger, low battery, shared-cell conflict, and incoming passage request) across all 4 personalities at temperature 0 with reversed variant ordering and fresh turn prefixes to prevent accidental cache hits from skewing timing.

---

## 4. Mixed Resident Fleet + Browser WebLLM Visitor Seat

**Setup:** Three resident robots (`R1` running `gemma-4-E2B-it-Q4_K_M` on one server slot; `R2` and `R3` running synchronous `GreedyAgent`), plus an optional fourth seat (`R4`) controlled by a visitor's browser running `Qwen2.5-0.5B-Instruct` via WebLLM (`q4f16` when `shader-f16` is available, `q4f32` fallback).

**Observed behavior:**
* Scripted greedy agents execute synchronously with zero inference latency and never occupy the model slot.
* In a live checkpoint run through turn 175: 6 on-time deliveries (2 by `R1`), zero invalid actions, zero timeouts, zero battery deaths; 11 inference attempts for `R1` (10 applied, 1 stale cancellation). Cold first prompt took 21.3 s; subsequent steady-state calls completed in 5.6 to 8.2 s.
* **Browser WebLLM quirk uncovered:** WebLLM `0.2.84` can leave its internal interrupt flag set after cancellation, causing the next non-streaming call to return an empty string. Switching the browser visitor path to the streaming API and draining interrupted streams cleanly resets the worker lock.

---

## 5. Continuous World Persistence and Recorded Playback

To keep the public demo resilient across worker restarts and server downtime:
* World state and history deltas commit atomically in SQLite `FULL` synchronous WAL mode.
* Viewer-only display updates (`bubble`, up to 240 chars, 12-second TTL) are stored alongside decision commits for replay but strictly excluded from engine restart state, future observations, and radio history.
* When the live feed is unavailable, the viewer falls back cleanly to a recorded kit-production shift so visitors can still inspect real decisions, reasons, and timeline scrubbing.
