# Design: Coalescing purge coordinator

- **Date:** 2026-06-02
- **Status:** Approved (brainstorming) — pending implementation plan
- **Scope:** New `PurgeCoordinatorDurableObject` in `@flash/durable-objects`; changes to `MatchDurableObject`'s purge calls; doc/ADR updates.

## Problem

`MatchDurableObject` purges the `match:<id>` cache tag on every accepted `applyUpdate`, issuing one Cloudflare purge-by-tag API call per event. Cloudflare's purge-by-tag is available on all plans since 2025-04-01, but it is rate-limited by an account-wide token bucket shared across all zones on the plan tier:

| Plan | Bucket (burst) | Refill | Keys/request |
| --- | --- | --- | --- |
| Free | 25 | 5 / min | 100 |
| Pro | 25 | 5 / sec | 100 |
| Business | 50 | 10 / sec | 100 |
| Enterprise | 500 | 50 / sec | 100 |

We target the **Free** tier for now (5 purge requests/min). One un-batched purge per event is non-viable at that budget: a handful of events drains the bucket, after which purges fail or are dropped. We need to coalesce per-event purges into batched, rate-respecting API calls, while keeping the door open to higher tiers via configuration only.

## Contract

**Purge is best-effort acceleration over a TTL floor.** The `/match/:id` route is short-TTL cached (~2–3s) while a match is `LIVE`; that TTL is the correctness backstop. A purge that lands early simply refreshes the edge copy before its TTL would. A purge that is delayed or dropped costs at most one extra TTL of staleness. Purge is **never** required for correctness.

This contract is what makes a tiny purge budget acceptable: under sustained load that outpaces the bucket, dirty matches fall back to their TTL rather than queueing unboundedly.

## Architecture

### Placement

New Durable Object **`PurgeCoordinatorDurableObject`** in `@flash/durable-objects`, alongside `MatchDurableObject` and `DayDurableObject`. It is a **singleton**, addressed `idFromName("purge:global")`.

It is a pure infrastructure component — domain-agnostic. It knows nothing about matches; it batches **cache tags** (opaque strings). The caller computes the tag. It holds no WebSockets, no Turso connection, broadcasts nothing. Its only outbound call is the Cloudflare purge-by-tag API. Like `DayDurableObject` it is a leaf, but a write-sink rather than a read-model.

A new binding `PURGE_DO` (`DurableObjectNamespace`) is added to any Worker/DO that originates purges — for v1 that is `MatchDurableObject`.

### Interface

```ts
class PurgeCoordinatorDurableObject {
  // Caller -> Coordinator. Mark a cache tag dirty. Fire-and-forget (waitUntil).
  // Deduped: marking the same tag N times before a flush costs one purge.
  markDirty(tag: string): Promise<void>;
}
```

### MatchDO call sites

Both the hot-path per-event purge and the `LIVE → FINISHED` finish purge route through the coordinator (decision recorded below):

```ts
// applyUpdate hot path (was: direct purge of match:<id>)
ctx.waitUntil(
  env.PURGE_DO.get(env.PURGE_DO.idFromName("purge:global")).markDirty(`match:${matchId}`)
);
```

The finish sequence's purge step uses the same call.

## State model

Stored in `state.storage`:

- `pending` — an ordered `Set<string>` of dirty tags. Dedup is automatic; insertion order lets us drop the oldest on overflow. Capped at `PURGE_MAX_PENDING` (default 500); beyond the cap the oldest tags fall off and rely on their TTL (best-effort contract).
- `bucket` — `{ tokens: number, lastRefillMs: number }`. A **local model** of Cloudflare's account-wide purge token bucket, used to self-throttle so we never receive a 429 under normal operation. Free: max 25, refill 5/min.

## Algorithm

### `markDirty(tag)`

1. Add `tag` to `pending` (dedup); enforce `PURGE_MAX_PENDING` by dropping oldest.
2. If no alarm is currently scheduled (`state.storage.getAlarm() === null`), `setAlarm(now + PURGE_FLUSH_INTERVAL_MS)` to start the flush loop.
3. Persist `pending`.

### `alarm()` — flush loop

1. **Refill:** `tokens = min(PURGE_BUCKET_MAX, tokens + (now - lastRefillMs) / 1000 × PURGE_REFILL_PER_SEC)`; set `lastRefillMs = now`. (Continuous bucket — fractional tokens accumulate; a flush requires `tokens >= 1`.)
2. **Flush while able:** while `tokens >= 1` and `pending` is non-empty — pop up to `PURGE_TAGS_PER_REQUEST` (100) oldest tags, issue **one** purge-by-tag API call with that batch, `tokens -= 1`.
   - On Free, refill yields ~1 token / 12s, so realistically one batch per tick; the loop matters only when draining accumulated burst tokens.
   - Tags are removed from `pending` only after a successful call (or an explicit best-effort drop) — never optimistically.
3. **Reschedule:** if `pending` is non-empty, `setAlarm(now + PURGE_FLUSH_INTERVAL_MS)`. If empty, schedule no alarm — the DO goes idle, is evicted, and **scales to zero** until the next `markDirty` re-arms it.

### Error handling

- **429** (the shared bucket was emptier than our local model — e.g. another zone or a manual purge spent tokens): set local `tokens = 0`, re-queue the popped batch to the front of `pending`, back off to the next tick. The 429 resynchronises the model to reality.
- **5xx / network error:** drop the popped batch, `console.error`. Best-effort — the TTL backstops. No retry storm.

## Configuration (the paid-tier upgrade lever)

All tunables are environment variables, not code constants:

| Var | Free default | Meaning |
| --- | --- | --- |
| `PURGE_BUCKET_MAX` | 25 | local bucket ceiling |
| `PURGE_REFILL_PER_SEC` | 0.0833 (≈ 5/min) | token refill rate, tokens per second |
| `PURGE_FLUSH_INTERVAL_MS` | 1000 | alarm cadence |
| `PURGE_MAX_PENDING` | 500 | pending-set cap before oldest drops |
| `PURGE_TAGS_PER_REQUEST` | 100 | Cloudflare hard max; do not exceed |

A single tier-agnostic per-second rate keeps the math identical across plans. Moving Free → Business is changing two numbers (`PURGE_BUCKET_MAX` 25→50, `PURGE_REFILL_PER_SEC` 0.0833→10). No code change.

## Finish-purge / ADR 0006 interaction

**Decision: route the `LIVE → FINISHED` purge through the coordinator too** — one uniform purge path.

This amends ADR 0006, whose strict ordering is `commit → purge → close`. With a best-effort coordinator the purge may lag the close, so the ordering relaxes to **`commit → close`**, with the purge issued best-effort via the coordinator.

Correctness is preserved by the TTL floor, not the purge: the `/match/:id` cache entry is short-TTL (~2–3s) while `LIVE`. When a match finishes, that entry expires within one TTL and the next request re-renders from Turso (now `FINISHED`) with the long finished-match TTL. The page therefore self-heals within ~3s **even if the coalesced purge never lands**. The WebSocket close (`1000 finished`) already redirects clients to Turso reads, and a post-finish upgrade still returns `410 Gone` (unchanged). The coalesced purge only shaves the self-heal window.

## Observability

Per flush, emit one structured log:

```ts
console.log(JSON.stringify({
  event: "purge_flush",
  flushed,            // tags purged this tick
  dropped_overflow,   // tags evicted from pending since last flush
  bucket_tokens,      // tokens remaining after flush
  purge_429,          // boolean: did this tick hit a 429
}));
```

This makes Free-budget saturation visible on the Cloudflare Workers Logs dashboard.

## Retention

None. The coordinator is a singleton and always relevant. It self-evicts when `pending` is empty (no alarm scheduled). No retention sweep is needed, unlike `MatchDO` tombstones or per-day `DayDO`s.

## Document / ADR impact

- **New ADR 0009** — "Coalescing purge coordinator; per-event cache purges are best-effort over a TTL floor." Records the component, the best-effort contract, the Free token-bucket sizing, and the configuration upgrade path.
- **Amend ADR 0006** — finish sequence becomes `commit → close`; purge best-effort via coordinator; correctness rests on the live short-TTL self-heal.
- **`packages/durable-objects/README.md`** — add the `PurgeCoordinatorDurableObject` section; update `MatchDO`'s `applyUpdate` hot-path step and finish sequence to call `markDirty`; add the `PURGE_DO` binding.
- **Root `README.md`** — update the system diagram (MatchDO → PurgeCoordinator → Cloudflare purge API), the bindings, and Key Architectural Pattern #6 (cache invalidation).
- **`CONTEXT.md`** — add terminology: *Purge coordinator*, *Dirty tag*, *Best-effort purge*.

## Out of scope (YAGNI for v1)

- Sharding the coordinator across multiple instances (the singleton's `markDirty` RPC load is trivial at sparse-event v1 volume; revisit only if it saturates).
- Priority / event-classification (purging goals before cards).
- Persistent retry queues or guaranteed-eventual purge.
- Tags beyond `match:<id>` (the component is generic, but no other caller exists in v1).
