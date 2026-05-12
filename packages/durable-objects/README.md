# Package: @flash/durable-objects

Defines `MatchDurableObject`, the live engine of the platform. Exactly **one DO instance per live match**, addressed by `idFromName(matchId)`.

The DO is:

- the **single source of truth** for the current state of a live match,
- the **WebSocket origin** for every client watching that match,
- the **publisher** that purges Cloudflare edge cache when state changes,
- the **eventual writer** of the finished-match snapshot to Turso.

## Bindings

- `state.storage` — embedded SQLite for the DO. Holds the canonical `MatchState` and the event log.
- `DB` — `@flash/db` Drizzle/Turso client for the post-match flush.
- `CACHE_PURGE_TOKEN` — Cloudflare API token used to purge cache by tag.

## State Model

The DO holds:

- `match_state` — a single Protobuf `MatchState` (teams, score, minute, status, last sequence number).
- `events` — append-only log of `MatchEvent` rows (kind, minute, player, etc.) in `state.storage`. The most recent N (e.g. 20) are also kept in RAM for instant catch-up.

Both are stored as Protobuf-encoded `Uint8Array` blobs to keep storage and transport identical.

## RPC Methods (called by other Workers)

```ts
class MatchDurableObject {
  // Ingestion -> DO. Apply a state update or event from the provider.
  // `providerEventId` is Flashscore's event id when available, used for dedup.
  applyUpdate(encoded: Uint8Array, providerEventId: string | null): Promise<{ sequenceNumber: number }>;

  // Optional: pre-warm a DO before the first event arrives.
  initialize(matchMeta: Uint8Array): Promise<void>;

  // Web SSR -> DO. Read the current state for server rendering.
  getStateProto(): Promise<Uint8Array>;
}
```

`applyUpdate` is the hot path. On each call it:

1. **Dedup.** If `providerEventId` was already processed (tracked in a bounded set in `state.storage`), drop the update and return the current `sequenceNumber`.
2. Decode the payload and merge it into `match_state`. Append to the event log.
3. **Assign the next monotonic `sequence_number`** (this DO owns the sequence — Flashscore does not provide one). Stamp it into the outgoing `MatchState`.
4. Persist the new snapshot and any new events to `state.storage`.
5. Broadcast the new `MatchState` as a binary frame to every attached WebSocket.
6. Fire off a Cloudflare cache-tag purge for `match:<matchId>` (and `day:<YYYY-MM-DD>` if the day-summary cache should also be invalidated).

Step 6 is a fire-and-forget `ctx.waitUntil(...)` call so cache purges do not slow down the hot path.

## WebSocket Flow (Hibernation API)

The DO uses the hibernation API so it does not accrue billable CPU while connections are idle.

1. Client connects via the Worker → `MATCH_DO.get(id).fetch(req)` with the `Upgrade: websocket` header.
2. The DO calls `state.acceptWebSocket(server)` — the connection is now hibernation-eligible.
3. As the first frame, the DO sends the current `MatchState` binary so the client is immediately in sync.
4. On `webSocketMessage` — currently a no-op aside from `ping`. Clients send no data.
5. On `webSocketClose` / `webSocketError` — clean up local references; no further action.

Between events, the DO is evicted from memory. Sockets stay open. The DO wakes on `applyUpdate` or on the persistence alarm.

## HTTP Polling Endpoint

`fetch(req)` also handles:

- `GET /state` → returns the current `MatchState` as `application/x-protobuf`.
- Anything else → `404`.

This is the fallback path for clients that cannot use WebSockets.

## Persistence to Turso

**Live matches are not written to Turso.** While `status == LIVE`, the DO is the only authoritative store. Turso writes during a live match are a cost we explicitly avoid.

On status transition to `FINISHED` the DO performs a single, durable flush:

1. Upsert the final snapshot into `matches` (id, score, status, last_minute, updated_at).
2. Insert the full event log into `match_events`.
3. Set a confirmation flag in `state.storage` once the flush is acknowledged by Turso.
4. Issue a trailing cache-tag purge for `match:<id>` and the day tag.

If the flush fails, an alarm retries with exponential backoff (e.g. 5s, 30s, 5m, 30m). The DO does not drain until the flush is acknowledged — this is what guarantees no visual bugs ("match is finished but Turso has no snapshot yet" cannot happen).

After the flush is confirmed:

- The DO closes all attached WebSockets so reconnecting clients are routed to the "finished" SSR path served from Turso.
- The DO is allowed to be evicted. If it is later re-instantiated (e.g. a late client tries to connect), `getStateProto()` returns the already-flushed final state from `state.storage`; the DO does not need to re-talk to Turso.

Mid-match DO eviction by Cloudflare is fine: `state.storage` is durable, so when ingestion's next RPC re-instantiates the DO, the canonical state is intact.

## What This Package Does Not Do

- It does not query the provider. All inbound data comes from `@flash/ingestion`.
- It does not render HTML. The web app reads its state via RPC and renders on its own.
- It does not authenticate clients. Public read access; clients are anonymous.
- It does not coordinate across matches. Each DO is isolated to one `match_id`.

## Integration Points

- **Inputs:** RPC from `@flash/ingestion` (`applyUpdate`, optional `initialize`). RPC from `@flash/web` (`getStateProto`). WebSocket upgrades and HTTP polls from clients via `@flash/web`.
- **Outbound:** Cloudflare Cache API tag purges. Drizzle/Turso writes via `@flash/db`. Encoding via `@flash/schema`.

## Open Questions

- **Dedup set bounds.** The `providerEventId` set has to be bounded in storage. A reasonable rule is "drop ids older than the oldest event still in the in-RAM tail," but this needs validation.
- **Resync on WS reconnect.** When ingestion's WS to Flashscore reconnects after a drop, the DO may be missing updates. Whether ingestion calls a `resync()` RPC, or the next fixture cron tick reconciles, is open.
- **Cache purge throughput.** Goal-heavy live windows produce many purge calls per second across many DOs. Whether to debounce per-DO (e.g. coalesce purges within a 500ms window) is open.
