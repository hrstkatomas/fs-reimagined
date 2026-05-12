# Package: @flash/ingestion

A Cloudflare Worker that owns every byte that comes from the data provider. It is the only service in the platform that talks to Flashscore.

Three responsibilities:

1. **Fixture sync (cron)** — pull the calendar window (−7…+7 days) from Flashscore's per-day feeds and upsert leagues, teams, and matches into Turso.
2. **Live ingest (WebSocket)** — stay subscribed to Flashscore's live update WebSocket and dispatch updates to the relevant `MatchDurableObject` via Workers RPC.
3. **Retention purge (cron)** — drop `match_events` rows for matches that have left the −7-day window so Turso storage stays bounded.

## Data Provider: Flashscore

- **Per-day fixtures feed:** `https://2.flashscore.ninja/2/x/feed/f_1_{dayIndex}_2_en_1`
  - `dayIndex = 0` is today, `1` is tomorrow, `-1` is yesterday, etc.
  - The Worker walks `dayIndex` from `-7` to `+7` (15 calls) on each fixture-sync cron run.
- **Live updates:** Flashscore WebSocket (URL + auth handshake to be documented after a dedicated design pass). The Worker holds a single persistent WS subscription per long-running instance and demultiplexes updates by match id.

Both data paths use Flashscore's proprietary wire format. The mapping layer to Protobuf lives in this package.

## Bindings

- `MATCH_DO` — `DurableObjectNamespace` for `MatchDurableObject`. Used to call DO RPC methods.
- `DB` — `@flash/db` Drizzle client (Turso) for fixture/league/team upserts and event purges.
- `FLASHSCORE_AUTH` — secret(s) needed to authenticate against Flashscore's feeds and WebSocket (TBD pending vendor docs).

## Fixture Sync Flow (cron)

Configured in `wrangler.toml`:

```toml
[triggers]
crons = ["0 */6 * * *"]   # every 6 hours; tune as needed
```

On each scheduled invocation:

1. For `dayIndex` in `[-7 .. +7]`:
   - `GET https://2.flashscore.ninja/2/x/feed/f_1_{dayIndex}_2_en_1`
   - Parse the response, extract leagues, teams, and matches with their `start_time` and current status.
2. Upsert into Turso via `@flash/db`:
   - `leagues` (id, name, country)
   - `teams` (id, name, league_id)
   - `matches` (id, league_id, home_team_id, away_team_id, start_time, status, home_score, away_score, last_minute, updated_at)
3. The cron does not touch `match_events` for live matches; the DO owns that until match-end.

## Live Ingest Flow

The Worker runs a long-lived background context that:

1. Authenticates and opens the Flashscore live WebSocket.
2. For each incoming update:
   - Decodes the Flashscore frame.
   - Maps it to a Protobuf `MatchEvent` (for incidents) and/or partial `MatchState` (for score/minute/status) using `@flash/schema`.
   - Resolves the DO stub: `const stub = env.MATCH_DO.get(env.MATCH_DO.idFromName(matchId));`
   - Calls `await stub.applyUpdate(encodedBytes, providerEventId);`.
   - The `Uint8Array` payload is the Protobuf-encoded update. `providerEventId` is Flashscore's event id when available, used by the DO for idempotency.
3. Dispatches are awaited with `Promise.allSettled` so one bad match cannot block others; failures are logged with the `match_id`.

The Worker does **not** assign sequence numbers. The DO assigns its own monotonic `sequence_number` to every accepted state mutation. Ingestion is therefore stateless beyond the WS subscription itself.

> Note on long-lived WebSockets in Workers: a Worker isolate lifecycle is short. The WS subscription likely needs to live in a dedicated Durable Object (e.g. an `IngestionConnectorDO`) rather than a plain Worker, so the connection can survive isolate eviction. This is an open architectural question — see "Open Questions".

## Retention Purge Flow (cron)

A second cron (e.g. daily) deletes `match_events` rows belonging to matches whose `start_time` is older than `now − 7 days`. The parent `matches` rows are kept (they are small and useful for future history features).

## Idempotency, Ordering, Recovery

- **Dedup at the DO**, keyed by `providerEventId` when available, otherwise by a content hash. The DO drops repeats.
- **Ordering:** Flashscore's WebSocket is the source of order. The DO trusts arrival order and stamps its own `sequence_number`.
- **Gap recovery:** if the WS drops and reconnects, the cron's next fixture pass will reconcile scores and minute. A dedicated "snapshot" RPC from ingestion to DO on reconnect is an open improvement.

## What This Worker Does Not Do

- It does not hold any per-match domain state. The DO owns that.
- It does not talk to the web app or to clients.
- It does not own the WebSocket served to browsers — that is the DO.

## Integration Points

- **Inputs:** Flashscore HTTP feeds (`f_1_{dayIndex}_2_en_1`) and Flashscore live WebSocket. Scheduled cron triggers (fixture sync, retention purge).
- **Outbound:** RPC to `@flash/durable-objects`. Drizzle/Turso writes via `@flash/db`. Encoding via `@flash/schema`.

## Open Questions

- **Flashscore live WS protocol.** Auth handshake, frame format, heartbeat, and reconnect semantics need a separate document before implementation.
- **Where the WS subscription lives.** Plain Workers cannot reliably hold a persistent client WebSocket. Most likely an `IngestionConnectorDO` will be added to host the subscription. Decide before implementation.
- **Provider event id.** Whether Flashscore exposes a stable per-event id is unconfirmed. If not, ingestion must derive one (e.g. hash of `match_id + minute + kind + player`).
- **Cron cadence.** 6h fixture sync is a starting guess. Schedule changes and new fixtures may need more aggressive polling for the near window.
