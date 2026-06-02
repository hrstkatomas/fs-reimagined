# Package: @flash/durable-objects

Defines the platform's two Durable Objects:

- **`MatchDurableObject`** — the live engine. One instance per live match (`idFromName(matchId)`); owns full per-match state and the browser WebSockets.
- **`DayDurableObject`** — the day scoreboard read-model. One instance per match day (`idFromName("day:<providerDate>")`); holds a compact tile per match and serves Home/Calendar ([ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)).
- **`PurgeCoordinatorDurableObject`** — the cache-purge write-sink. A singleton (`idFromName("purge:global")`) that batches `match:<id>` cache-tag purges into rate-respecting Cloudflare purge-by-tag calls. Best-effort over the match route's short-TTL floor ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)).

The bulk of this document describes `MatchDurableObject`; `DayDurableObject` is described in its own section below.

## MatchDurableObject

Exactly **one DO instance per live match**, addressed by `idFromName(matchId)`.

The DO is:

- the **single source of truth** for the current state of a live match,
- the **WebSocket origin** for every client watching that match,
- the **publisher** that marks the match's cache tag dirty on the purge coordinator when state changes ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)),
- the **sole writer** of every Turso row touched during a match's live lifetime: the `SCHEDULED → LIVE` flip on the first event, and the final snapshot + event log on `LIVE → FINISHED` (see [ADR 0002](../../docs/adr/0002-matchdo-owns-status-transitions.md)).

## Bindings

- `state.storage` — embedded SQLite for the DO. Holds the canonical `MatchState` and the event log.
- `DB` — `@flash/db` Drizzle/Turso client for the post-match flush.
- `PURGE_DO` — `DurableObjectNamespace` for `PurgeCoordinatorDurableObject`. MatchDO calls `markDirty("match:<id>")` instead of purging the Cloudflare API directly; the coordinator owns the API token and the rate budget ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)).
- `DAY_DO` — `DurableObjectNamespace` for `DayDurableObject`. Used to push the match's tile into the day scoreboard on each change ([ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)).

## State Model

The DO holds:

- `match_state` — a single `MatchState` object (teams, score, minute, status, events). No monotonic counter; each frame is a complete snapshot ([ADR 0005](../../docs/adr/0005-drop-sequence-number.md)).
- `events` — append-only log of `MatchEvent` rows (kind, minute, player, etc.) in `state.storage`. The most recent N (e.g. 20) are also kept in RAM for instant catch-up.
- `tombstone` — a tiny `{ status: FINISHED, flushed_at_ms }` record written after the post-match flush. Replaces `match_state` once the match has finished and the flush has succeeded ([ADR 0006](../../docs/adr/0006-finished-match-handoff.md)).
- `dedup_set` — bounded set of recently-seen `providerEventId` values for idempotency on `applyUpdate`.

`match_state` is stored as a structured object via `state.storage.put` (structured clone). No encode on write, no decode on read; the broadcast path `JSON.stringify`s it per frame ([ADR 0007](../../docs/adr/0007-drop-protobuf-for-json-and-native-rpc.md)).

## RPC Methods (called by other Workers)

```ts
class MatchDurableObject {
  // Ingestion -> DO. Apply a state update or event from the connector.
  // The update is a plain object (Workers RPC structured clone — no codec).
  // `providerEventId` is Flashscore's event id when available, otherwise a content
  // hash supplied by the Connector. Used for dedup.
  applyUpdate(update: MatchStateUpdate, providerEventId: string | null): Promise<{ accepted: boolean }>;

  // Optional: pre-warm a DO before the first event arrives.
  initialize(matchMeta: MatchMeta): Promise<void>;

  // Web SSR -> DO. Read the current state for server rendering of the
  // `/match/:matchId` page. Home and Calendar SSR do NOT call this method
  // (see ADR 0004). Returns a MatchState object directly over RPC.
  getState(): Promise<MatchState>;
}
```

`applyUpdate` is the hot path. On each call it:

1. **Reject post-finish writes.** If a tombstone exists in `state.storage`, return `{ accepted: false }` without touching state ([ADR 0006](../../docs/adr/0006-finished-match-handoff.md)).
2. **Dedup.** If `providerEventId` was already processed (tracked in a bounded set in `state.storage`), drop the update and return `{ accepted: false }`.
3. **First-event-of-lifetime check.** If `state.storage` has no prior `match_state` for this DO, the upcoming update is the first event. Schedule a Turso `UPDATE matches SET status='LIVE', ... WHERE match_id=? AND status='SCHEDULED'` as part of step 6 ([ADR 0002](../../docs/adr/0002-matchdo-owns-status-transitions.md)). The `WHERE status='SCHEDULED'` clause keeps the flip idempotent across retries.
4. Merge the update into `match_state`. Append to the event log.
5. Persist the new snapshot and any new events to `state.storage` (structured objects).
6. Broadcast the new `MatchState` as a JSON text frame to every attached WebSocket. (Each frame is a full snapshot; no per-frame counter — [ADR 0005](../../docs/adr/0005-drop-sequence-number.md).)
7. Mark the match's cache tag dirty via the purge coordinator: `` env.PURGE_DO.get(env.PURGE_DO.idFromName("purge:global")).markDirty(`match:${matchId}`) ``. Best-effort and batched — the coordinator coalesces repeat events for the same match into one purge and respects the account purge-rate budget ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)). No `day:<YYYY-MM-DD>` purge — Home and Calendar are TTL-cached only ([ADR 0003](../../docs/adr/0003-no-day-cache-tag-on-home-and-calendar.md)).
8. Push the match's tile into the day scoreboard: `env.DAY_DO.get(env.DAY_DO.idFromName("day:" + providerDate)).updateTile(matchId, { matchId, score, minute, status })`. The `providerDate` is read from the DO's own state (set at `initialize`/first event from the `matches` row). Tile only — no event log ([ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)).
9. Return `{ accepted: true }`.

The coordinator `markDirty` call, the DayDO tile push, and the lifetime-first status flip on Turso (when applicable) are all issued via `ctx.waitUntil(...)` so none slows the hot path. The Turso flip is best-effort with respect to a single attempt; the idempotent `WHERE` clause means a failed attempt retries naturally on the next event. The DayDO push is likewise best-effort per event — a dropped tile self-heals on the next accepted update, and the ~2–3 s poll TTL already bounds grid freshness.

## WebSocket Flow (Hibernation API)

The DO uses the hibernation API so it does not accrue billable CPU while connections are idle.

1. Client connects via the Worker → `MATCH_DO.get(id).fetch(req)` with the `Upgrade: websocket` header.
2. **Tombstone check.** If the DO has a `tombstone` in `state.storage`, the upgrade is refused with `410 Gone`. The client should stop reconnecting for this `match_id` and fall back to `/match/:matchId`, which reads finished-match data from Turso ([ADR 0006](../../docs/adr/0006-finished-match-handoff.md)).
3. Otherwise the DO calls `state.acceptWebSocket(server)` — the connection is now hibernation-eligible.
4. As the first frame, the DO sends the current `MatchState` as JSON so the client is immediately in sync.
5. On `webSocketMessage` — currently a no-op aside from `ping`. Clients send no data.
6. On `webSocketClose` / `webSocketError` — clean up local references; no further action.

Each broadcast frame is a complete `MatchState` snapshot; a reconnecting client simply overwrites its cached state with the first frame after reconnect. There is no per-frame ordering metadata ([ADR 0005](../../docs/adr/0005-drop-sequence-number.md)).

Between events, the DO is evicted from memory. Sockets stay open. The DO wakes on `applyUpdate` or on the persistence alarm.

## HTTP Polling Endpoint

`fetch(req)` also handles:

- `GET /state` → returns the current `MatchState` as `application/json`.
- Anything else → `404`.

This is the fallback path for clients that cannot use WebSockets.

## Persistence to Turso

**No per-event mid-match Turso writes.** While the match is live, `match_events` and the running snapshot live in `state.storage` only. Turso writes during a live match are a cost we explicitly avoid.

Two bounded transitions are exceptions ([ADR 0002](../../docs/adr/0002-matchdo-owns-status-transitions.md)):

- The `SCHEDULED → LIVE` flip on the first `applyUpdate` of the DO's lifetime, executed as an idempotent `UPDATE matches SET status='LIVE', ... WHERE match_id=? AND status='SCHEDULED'`. See the `applyUpdate` hot-path description above.
- The `LIVE → FINISHED` flush on the terminal event, described next.

### Finish sequence (`LIVE → FINISHED`)

On receipt of the terminal-status event, the DO executes a strictly ordered handoff ([ADR 0006](../../docs/adr/0006-finished-match-handoff.md)):

1. Set in-memory `status = FINISHED`.
2. `await` a single Turso transaction: upsert the final snapshot into `matches` (id, score, status, last_minute, updated_at) and bulk-insert the full event log into `match_events`. If the transaction fails, schedule a retry via `state.storage.setAlarm()` with exponential backoff (e.g. 5s, 30s, 5m, 30m) and stop here — steps 3–5 do not run on this attempt.
3. `` ctx.waitUntil(env.PURGE_DO.get(env.PURGE_DO.idFromName("purge:global")).markDirty(`match:${matchId}`)) `` — best-effort, does not gate the close ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md), amending [ADR 0006](../../docs/adr/0006-finished-match-handoff.md)). No day tag is purged ([ADR 0003](../../docs/adr/0003-no-day-cache-tag-on-home-and-calendar.md)). Also push one final tile to the DayDO with `status: FINISHED` and the terminal score, so the day scoreboard shows the final result for the rest of the match day ([ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)).
4. Iterate every hibernated WebSocket and call `ws.close(1000, 'finished')`.
5. Write the tombstone and delete the live state: `state.storage.put('__tombstone', { status: 'FINISHED', flushed_at_ms })`, then `state.storage.delete('__match_state')` and equivalent for the event log keys.

The ordering — commit, then close — is the property the README is making a promise about; the purge is best-effort and no longer part of the ordered handoff ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)). Inverting commit and close still creates an observable inconsistency window the rest of the platform is not designed to tolerate.

### Post-finish

- Any subsequent `applyUpdate` is rejected with `{ accepted: false }` because of the tombstone check.
- Any subsequent WebSocket upgrade is rejected with `410 Gone` because of the tombstone check.
- The DO is allowed to be evicted. If it is later re-instantiated by an `applyUpdate` or WS attempt, the tombstone is read from `state.storage` and the appropriate rejection is returned without re-loading the event log.
- The tombstone is retained until the retention cron in `@flash/ingestion` sweeps it (calendar window, ~14 days from `flushed_at_ms`).

### Mid-match eviction

Mid-match DO eviction by Cloudflare is fine: `state.storage` is durable, so when ingestion's next RPC re-instantiates the DO, the canonical state is intact. The "first event of lifetime" check correctly returns false because `state.storage` still contains `match_state`.

## DayDurableObject

The day scoreboard read-model. **One instance per match day**, addressed by `idFromName("day:<providerDate>")`, where `providerDate` is the provider's day bucket for the match (see *Match day* in [CONTEXT.md](../../CONTEXT.md) and [ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)).

It exists so Home and Calendar get live scores from **one** read instead of fanning out to every live `MatchDO` (or holding one WebSocket per tile). It is a read-model: it receives tiny writes and answers one read. **It holds no WebSockets, broadcasts nothing, and is not sharded** — viewer fan-out is absorbed by the edge cache in front of the poll, not by this DO.

### State

- `tiles` — a `matchId → MatchTile` map in `state.storage`, where `MatchTile` is `{ matchId, score, minute, status }` ([`@flash/schema`](../schema/README.md)). No event log, no team names (Home renders names from the Turso fixture row; the tile is the live overlay only).

### RPC Methods

```ts
class DayDurableObject {
  // MatchDO -> DayDO. Upsert one match's tile. Called on every accepted
  // applyUpdate and once more with status FINISHED on match end.
  updateTile(matchId: string, tile: MatchTile): Promise<void>;

  // Web -> DayDO. Read the whole day's scoreboard. Called by the
  // `/api/day/:date/scores` poll endpoint and by Home/Calendar SSR.
  getDay(): Promise<MatchTile[]>;
}
```

`getDay()` is served from behind the edge cache (short TTL ~2–3 s on the poll, and once per SSR render), so the DayDO sees roughly one read per Cloudflare PoP per TTL regardless of how many clients are watching. Writes are the total event rate across the day's live matches — comfortably within one instance at v1 scale. If write rate ever saturates one instance, shard by static buckets and fan each tile in to its bucket; **not built for v1** ([ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)).

### Retention

A DayDO for a date that has left the calendar window is swept alongside the rest of the window's retention; an old day's scoreboard should not linger.

## PurgeCoordinatorDurableObject

The cache-purge write-sink. **One singleton instance**, addressed by `idFromName("purge:global")`. It exists because Cloudflare's purge-by-tag API is rate-limited by an account-wide token bucket (Free: 5 requests/min, 100 tags/request); one direct purge per match event is non-viable on Free. The coordinator coalesces per-event `match:<id>` purges into batched, rate-respecting calls ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)).

It is domain-agnostic: it batches opaque cache **tags**, knows nothing about matches, holds no WebSockets, reads no Turso, and broadcasts nothing. Its only outbound call is the Cloudflare purge-by-tag API.

**Contract:** purge is best-effort acceleration over a TTL floor. The `/match/:id` route is short-TTL cached while `LIVE`; that TTL is the correctness backstop. A delayed or dropped purge costs at most one extra TTL of staleness. Purge is never required for correctness.

### Bindings

- `state.storage` — embedded SQLite holding `pending` and `bucket` (below).
- `CACHE_PURGE_TOKEN` — Cloudflare API token used to purge cache by tag. Owned here, not by MatchDO.

### State

- `pending` — an ordered `Set<string>` of dirty tags. Dedup is automatic; insertion order lets the oldest drop first. Capped at `PURGE_MAX_PENDING` (default 500); beyond the cap the oldest tags fall off and rely on their TTL.
- `bucket` — `{ tokens: number, lastRefillMs: number }`, a local model of Cloudflare's account-wide purge token bucket, used to self-throttle so the coordinator never receives a `429` under normal operation.

### RPC Methods

```ts
class PurgeCoordinatorDurableObject {
  // Caller -> Coordinator. Mark a cache tag dirty. Fire-and-forget (waitUntil).
  // Deduped: marking the same tag N times before a flush costs one purge.
  markDirty(tag: string): Promise<void>;
}
```

`markDirty(tag)` adds the tag to `pending` (enforcing the cap) and, if no flush alarm is currently scheduled, arms one at `now + PURGE_FLUSH_INTERVAL_MS`.

### Flush loop (`alarm()`)

1. **Refill:** `tokens = min(PURGE_BUCKET_MAX, tokens + (now - lastRefillMs) / 1000 * PURGE_REFILL_PER_SEC)`; set `lastRefillMs = now`. Fractional tokens accumulate; a flush needs `tokens >= 1`.
2. **Flush while able:** while `tokens >= 1` and `pending` is non-empty, pop up to `PURGE_TAGS_PER_REQUEST` (100) oldest tags and issue one purge-by-tag call, `tokens -= 1`. Tags leave `pending` only on success.
3. **Reschedule:** if `pending` is non-empty, set the next alarm; if empty, set none — the DO evicts and scales to zero until the next `markDirty`.

On `429`, set `tokens = 0` and re-queue the popped batch to the front of `pending`; the live rejection resynchronises the local model. On other `5xx`/network errors, drop the batch (`console.error`) and rely on the TTL.

### Configuration

All tunables are environment variables — a Free → paid-tier move is a config change, not code:

| Var | Free default | Meaning |
| --- | --- | --- |
| `PURGE_BUCKET_MAX` | 25 | local bucket ceiling |
| `PURGE_REFILL_PER_SEC` | 0.0833 (≈ 5/min) | token refill rate, tokens/second |
| `PURGE_FLUSH_INTERVAL_MS` | 1000 | alarm cadence |
| `PURGE_MAX_PENDING` | 500 | pending-set cap before oldest drops |
| `PURGE_TAGS_PER_REQUEST` | 100 | Cloudflare hard max; do not exceed |

### Retention

None. The coordinator is a singleton and always relevant; it self-evicts when `pending` is empty. No retention sweep is needed.

### Observability

Per flush, emit one structured log so Free-budget saturation is visible in Workers Logs:

```ts
console.log(JSON.stringify({
  event: "purge_flush", flushed, dropped_overflow, bucket_tokens, purge_429,
}));
```

## What This Package Does Not Do

- It does not query the provider. All inbound data comes from `@flash/ingestion` (MatchDO) or from a MatchDO (DayDO).
- It does not render HTML. The web app reads state via RPC and renders on its own.
- It does not authenticate clients. Public read access; clients are anonymous.
- A `MatchDurableObject` does not coordinate across matches — each is isolated to one `match_id`. Cross-match aggregation is the `DayDurableObject`'s sole job, and even then only as a passive scoreboard, never as a controller of match state.
- The `PurgeCoordinatorDurableObject` does not render, authenticate, read Turso, or hold WebSockets. It batches opaque cache tags and calls the Cloudflare purge API — nothing else.

## Integration Points

- **Inputs:**
  - *MatchDO:* RPC from `@flash/ingestion`'s edge ingress (`applyUpdate`, optional `initialize`); RPC from `@flash/web` (`getState`, the `/match/:matchId` SSR path only); WebSocket upgrades and HTTP polls from clients via `@flash/web`.
  - *DayDO:* `updateTile` RPC from MatchDOs; `getDay` RPC from `@flash/web` (the day poll endpoint and Home/Calendar SSR — [ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)).
  - *PurgeCoordinator:* `markDirty(tag)` RPC from MatchDOs (hot path and finish sequence — [ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)).
- **Outbound:**
  - *MatchDO:* `markDirty("match:<id>")` RPC to the `PurgeCoordinator` ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)); Drizzle/Turso writes via `@flash/db` (status flip + post-match flush); `updateTile` RPC to `DayDO`.
  - *DayDO:* none — it is a leaf read-model.
  - *PurgeCoordinator:* Cloudflare Cache API tag purges only.
  - Typed shapes via `@flash/schema` (`MatchState`, `MatchTile`).

## Open Questions

- **Dedup set bounds.** The `providerEventId` set has to be bounded in storage. A reasonable rule is "drop ids older than the oldest event still in the in-RAM tail," but this needs validation.
- **DO state size on marathon matches.** Long matches with many events grow the in-storage event log. Whether to compact older events into a denser representation before the post-match flush is open.
