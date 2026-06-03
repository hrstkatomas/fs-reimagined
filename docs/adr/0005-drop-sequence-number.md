# ADR 0005: Drop `sequence_number` from `MatchState`

- **Status:** Accepted
- **Date:** 2026-05-15
- **Amends:** `packages/schema/README.md` (the `MatchState` proto definition), the top-level README (the "Ingestion" and "Live state" sections), `apps/flashscore/README.md` (the "Hydration Flow" section), `packages/durable-objects/README.md` (the `applyUpdate` RPC return type and the per-event sequence-number stamping step), and `packages/ingestion/README.md` (the note that the worker does not assign sequence numbers).

## Context

The v1 protobuf schema stamps a monotonic `sequence_number` (uint64) on every `MatchState` broadcast by the `MatchDurableObject`. The documented use cases for this field are:

1. Clients can detect missed updates across WebSocket reconnects.
2. Clients can order frames received during a brief drop.
3. The DO has an authoritative ordering for its own state mutations.

Each of these dissolves under examination:

- **Out-of-order frames on a live connection are impossible.** WebSocket runs over TCP; frames are in order by construction.
- **Frames missed during a drop and reconnect are subsumed by the next first frame.** On reconnect, the DO sends the current `MatchState` as the first frame — a full snapshot, not a delta. The client doesn't need to fill a gap; there's a newer truth waiting that supersedes anything missed.
- **The DO does not lose state across restart.** `state.storage` is durable. A sequence stamp would only matter if the DO could regress, and it cannot.
- **Idempotency of `applyUpdate` is already handled by `providerEventId`** (or a content hash when the provider doesn't supply one), tracked in a bounded dedup set in `state.storage`. The DO does not need a sequence number to dedup.

What `sequence_number` actually costs:

- A `uint64` (varint, ~1–9 bytes) on every wire frame to every connected client across every live match.
- A storage write to advance the counter on every accepted `applyUpdate`.
- A field that has to be carried forward through every future schema revision.
- Recurring cognitive overhead: every code review on the DO has to consider "do I increment seq here?".

What it would buy *if* we changed the wire protocol:

- If WebSocket frames switched from full snapshots to deltas, then yes — gap detection becomes load-bearing. That change is a v2 protocol bump and is out of v1 scope.

## Decision

Remove `sequence_number` from the v1 `MatchState` protobuf definition. Reserve the field number to prevent accidental reuse:

```proto
message MatchState {
  string match_id = 1;
  Status status = 2;
  Team home = 3;
  Team away = 4;
  Score score = 5;
  uint32 minute = 6;
  repeated MatchEvent events = 7;
  reserved 8; // formerly sequence_number, removed in v1 (see ADR 0005)
  uint64 updated_at_ms = 9;
}
```

The `MatchDurableObject` no longer stamps or stores a per-match sequence counter. The `applyUpdate` RPC return shape becomes:

```ts
applyUpdate(encoded: Uint8Array, providerEventId: string | null): Promise<{ accepted: boolean }>;
```

`accepted: true` on a new event, `accepted: false` on a dedup hit. The connector does not use this beyond a counter for observability.

The client-side WebSocket handler simply overwrites its cached `MatchState` with every incoming frame, with no per-frame ordering logic.

## Consequences

### Positive

- **Smaller wire frames** on every WebSocket broadcast across every connected client. Compound saving at fan-out scale.
- **One less storage write per `applyUpdate`** (the counter update goes away).
- **Simpler DO code.** No counter to manage, no monotonicity invariant to preserve across edits.
- **Simpler client code.** No "last seen seq" to track, no reconnect comparison logic.
- **Schema is honest.** Fields that exist correspond to fields that affect behaviour. No vestigial future-option fields.

### Negative

- **If a future product or technical need demands delta frames before a `v2` schema bump, the field has to be re-added.** Proto3 makes adding an optional scalar wire-compatible, so this is bounded — the cost is a coordinated DO + client deploy, not a data migration.
- **The `reserved 8;` placeholder is a small ongoing memo to future readers.** Someone will eventually try to add a new field at slot 8 and the compiler will yell at them. That is the intended behaviour, but it is a friction point in the editing experience.

### Trade-off summary

We are trading "optionality for a v2 protocol pattern (deltas) that may never happen" for "honest, minimal v1 wire shape and a simpler DO." The optionality cost is bounded (re-adding the field later is cheap), and YAGNI here is the right call.

## Alternatives considered

### A. Keep `sequence_number` and document it as currently not load-bearing

Rejected. Keeping vestigial fields lies to future readers and breeds wrong assumptions. The next engineer building anything live-stream-shaped will look at this and either think it's load-bearing (and write code against it) or wonder why it's there (and write code to remove it). Both are wasted effort.

### B. Keep the field but populate with a constant zero

Rejected. Same problem as A, with the additional sin of misleading wire data.

### C. Move `sequence_number` to an envelope outside `MatchState` (e.g. WebSocket frame header)

Rejected. Pushes the same complexity to a different layer with no benefit. If we want to reintroduce ordering metadata later, it can live in a `v2` schema where its purpose is explicit.

## Follow-ups

- Sweep the affected READMEs (listed at the top of this ADR) and remove references to `sequence_number`. Batch this with the README sweep already pending from ADRs 0002, 0003, and 0004.
- Update the `applyUpdate` RPC signature in `packages/durable-objects/README.md` to the new `Promise<{ accepted: boolean }>` shape.
- Add the connector-side counter `dedup_hits_total` / `accepted_total` to whatever observability surface is chosen (deferred to the observability ADR if/when one is written).
