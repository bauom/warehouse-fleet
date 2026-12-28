# warehouse-fleet

Architecture notes, decision contract schema, and empirical studies for a persistent multi-agent warehouse simulation running interchangeable LLM and scripted robot controllers.

**Live demo:** [mouadelalj.com/warehouse-fleet/](https://mouadelalj.com/warehouse-fleet/)

> The full application source lives in my private portfolio repository. This public showcase repository documents the system architecture, the structured decision contract, and empirical findings from live multi-agent runs.

---

## Overview

`warehouse-fleet` simulates a continuous warehouse floor where autonomous robots collect components, pack kits, charge, yield in shared aisles, and stage deliveries for scheduled trucks.

Key design principles:

* **Engine-owned physics and rules:** The simulation engine owns movement ticks (1,500 ms), routing, collisions, battery drain, cargo ownership, and deadline accounting. Models choose only from the physical actions and directed interactions offered for their current observation.
* **Nonblocking asynchronous inference:** Model calls run asynchronously with a bounded FIFO admission queue (`InferenceQueue`), event coalescing, and starvation-preventing aging. Safe existing routes keep moving while a robot waits for inference.
* **Stateless prefix-cached model calls:** Every decision request sends the cached system prompt plus a single current observation with a dynamically built JSON Schema (`additionalProperties: false`) restricting `option` and `interaction` to currently valid moves.
* **Persistent SQLite FULL-WAL state across epochs:** Restarting the worker increments an epoch and resumes from the last committed operating turn rather than resetting the world. Downtime does not advance arrivals, deadlines, or truck schedules.
* **Separate read-only gateway:** A dedicated gateway process serves current status, bounded historical windows, durable cursor-resumable SSE streams, and recorded-shift playback when the live worker is stopped.
* **Browser visitor seat (`R4`):** Visitors on WebGPU-capable browsers can load a local `Qwen2.5-0.5B-Instruct` model via WebLLM and control a live robot seat using a memory-only ephemeral bearer token and a 60-second lease, independent of the server's inference slot.

---

## Architecture

```mermaid
flowchart LR
    subgraph Controllers["Interchangeable Controllers"]
        LLM["Server LLM (Gemma E2B / llama-server)"]
        Greedy["Scripted GreedyAgent (sync)"]
        Visitor["Browser Visitor R4 (WebLLM WebGPU)"]
    end

    subgraph Worker["World Worker Process"]
        Engine["Continuous Engine Loop (1500 ms tick)"]
        Queue["Nonblocking Inference Queue + Coalescing"]
        Maint["Maintenance State Machine"]
    end

    subgraph Storage["Durable Store"]
        DB["SQLite FULL-WAL (State + Recorded Revisions + Fencing)"]
    end

    subgraph Gateway["Read-Only Gateway"]
        API["Status / Historical Windows / Recorded Playback"]
        SSE["Durable Cursor SSE + Ephemeral Presence"]
    end

    Viewer["Browser Floor Viewer + Timeline Scrubber"]

    Engine --> Queue
    Queue --> LLM
    Engine --> Greedy
    API <--> Visitor
    Engine <--> Maint
    Engine -->|"Single transaction: restart state + delta"| DB
    DB --> API
    DB --> SSE
    API --> Viewer
    SSE --> Viewer
```

---

## Persistence, Recovery, and Maintenance

* **Atomic checkpoints and writer fencing:** Each commit writes restart state (robot/parcel ownership, cargo, paths, batteries, all five RNG states, arrival timer, monotonically increasing IDs, coordination holds, and recent verified outcomes) together with recorded deltas in a single SQLite `FULL` synchronous WAL transaction. A revision check fences out stale writers; unsupported schema versions fail closed.
* **Clean cancellation across restarts:** In-flight HTTP inference is never resumed blindly after restart. Robot generations increment, stale holds release, and pending calls are cancelled and logged.
* **Historical playback without re-simulation:** Timeline scrubbing replays recorded frames, decisions, radio messages, and timestamped display updates directly from storage rather than re-running models or re-simulating history on newer engine code.
* **Maintenance lifecycle:** Controllers transition cleanly through `secure cargo -> enter repair -> paused -> queued re-entry -> running`. Normal warehouse clocks freeze during administrative service moves so batteries, deadlines, and arrival rates are not distorted.

---

## Contents

* [docs/experiments.md](docs/experiments.md): Summary of empirical multi-agent runs (nonblocking scheduling, yielding deadlock repairs, compact prompt filtering, mixed LLM + scripted + WebLLM visitor latency).
* [schemas/decision-contract.json](schemas/decision-contract.json): JSON Schema for the per-turn model decision contract (`option`, required `reason`, optional transient `bubble`, and optional `interaction`).
