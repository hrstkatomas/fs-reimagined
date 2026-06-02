# ADR 0009: Coalescing purge coordinator — cache purges are best-effort over a TTL floor

- **Status:** Accepted
- **Date:** 2026-06-02
- **Amends:** `docs/adr/0006-finished-match-handoff.md` (finish-sequence ordering relaxes from `commit → purge → close` to `commit → close`), `packages/durable-objects/README.md` (MatchDO `applyUpdate` hot path and finish sequence; adds the `PurgeCoordinatorDurableObject` section and the `PURGE_DO` binding), the top-level `README.md` (tech-stack table, system diagram, Live-state section, Key Architectural Patterns #5 and #6, package map), `CONTEXT.md` (new terms; the `Match Durable Object` entry), and `apps/flashscore/README.md` (the SSR caching note and the cache-invalidation step in the SSR flow).

## Context

`MatchDurableObject` purges the `match:<id>` cache tag on every accepted `applyUpdate`, issuing one Cloudflare purge-by-tag API call per event. Since 2025-04-01 purge-by-tag is available on all Cloudflare plans, but it is rate-limited by an **account-wide token bucket shared across all zones on the plan tier**:

| Plan | Bucket (burst) | Refill | Keys/request |
| --- | --- | --- | --- |
| Free | 25 | 5 / min | 100 |
| Pro | 25 | 5 / sec | 100 |
| Business | 50 | 10 / sec | 100 |
| Enterprise | 500 | 50 / sec | 100 |

We target the **Free** tier for now. One un-batched purge per event is non-viable at 5 requests/min: a handful of events drains the bucket, after which purges are rejected. The hot path needs to coalesce per-event purges into batched, rate-respecting API calls, while keeping higher tiers reachable through configuration alone.

## Decision

Introduce a singleton **`PurgeCoordinatorDurableObject`** in `@flash/durable-objects`, addressed `idFromName("purge:global")`. It is a domain-agnostic infrastructure write-sink: callers `markDirty(tag)` an opaque cache tag; the coordinator deduplicates tags into a pending set and flushes them in batches to the Cloudflare purge-by-tag API on a short alarm loop, throttled by a self-tracked model of the account purge bucket.

**Purge is best-effort acceleration over a TTL floor.** The `/match/:id` route is short-TTL cached (~2–3s) while a match is `LIVE`; that TTL is the correctness backstop. A purge that lands early refreshes the edge copy before its TTL would; a purge that is delayed or dropped costs at most one extra TTL of staleness. Purge is never required for correctness — which is precisely what makes a 5-requests-per-minute budget acceptable.

Mechanics (full detail in `packages/durable-objects/README.md`):

- State: an ordered `Set<string>` `pending` (deduped dirty tags, capped, oldest dropped on overflow → TTL backstops) and a `{ tokens, lastRefillMs }` local bucket model.
- `markDirty(tag)` adds to `pending` and arms a flush alarm if none is scheduled.
- The `alarm()` loop refills the bucket, flushes up to 100 oldest tags per available token as one purge call, and reschedules only while `pending` is non-empty — so an idle coordinator holds no alarm and scales to zero.
- On `429` it zeroes its local tokens and re-queues the batch (the live rejection resynchronises the model); on other errors it drops the batch (TTL backstops).
- All limits are environment variables (`PURGE_BUCKET_MAX`, `PURGE_REFILL_PER_SEC`, `PURGE_FLUSH_INTERVAL_MS`, `PURGE_MAX_PENDING`, `PURGE_TAGS_PER_REQUEST`), so a Free → Business move is two number changes, no code change.

Both the per-event live purge and the once-per-match `LIVE → FINISHED` purge route through the coordinator. Because the finish purge is now best-effort and no longer gates the WebSocket close, the ADR 0006 finish ordering relaxes from `commit → purge → close` to `commit → close`.

## Consequences

### Positive

- The Free purge budget becomes usable: many distinct matches collapse into one 100-tag purge call, and a re-dirtied match costs one purge regardless of event count.
- No 429s under normal operation — the coordinator self-throttles to its modeled bucket.
- Idle cost is zero: no pending tags means no alarm and the DO evicts.
- The paid-tier upgrade is configuration, not a rewrite.

### Negative

- A new singleton DO that every purge funnels through. At sparse v1 event rates its `markDirty` RPC load is trivial; if it ever saturates, shard by tag-hash (not built for v1).
- Cache freshness on `/match/:id` now leans on the short TTL rather than a guaranteed immediate purge — accepted explicitly by the best-effort contract.
- The coordinator's bucket is a *model* of Cloudflare's, so it can drift when other purges spend tokens; the `429` path is the resync mechanism.

### Trade-off summary

We trade "every score change purges immediately" for "every score change purges within one TTL, cheaply, on any plan." The cost is up to ~one TTL of extra edge staleness under budget pressure; the benefit is a purge path that works on Free and scales by config.

## Alternatives considered

### A. Singleton coordinator Durable Object (chosen)

Selected. The deduping `Set` *is* the coalescing; an alarm gives sub-TTL flush cadence; a local bucket avoids 429s. Consistent with the all-Durable-Object design; no new infrastructure primitive.

### B. Cloudflare Queues + batch consumer

Rejected. Queues guarantees delivery, so the consumer receives one message per event and must dedup anyway, and it must still track the purge bucket itself. It adds a primitive to do what a `Set` + alarm already do, and "guaranteed delivery" contradicts the best-effort contract.

### C. Cron-drained dirty list

Rejected. Workers cron granularity is one minute minimum — coarser than the ~2–3s TTL, so purge would lag the TTL instead of beating it.

### D. Status quo (per-event direct purge)

Rejected for Free. Viable only on Enterprise (50/s); on Free it is non-functional after the first 25 events.

## Follow-ups

- Implement `PurgeCoordinatorDurableObject` and its bindings when `@flash/durable-objects` is built; wire `MatchDO`'s purge call sites to `markDirty`. Design captured in `docs/superpowers/specs/2026-06-02-coalescing-purge-design.md`.
- Express the refill rate per-second in the implementation (`PURGE_REFILL_PER_SEC`, Free ≈ 0.0833) so sub-second paid-tier rates need no schema change.
- Revisit sharding only if the singleton's write rate saturates one instance.
