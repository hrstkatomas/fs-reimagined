# Package: @flash/ingestion

A Cloudflare Worker that owns every byte the platform receives from the data provider. The subscription to Flashscore's live WebSocket itself lives **off-platform**, in a small Node service called the **Connector** (see [ADR 0001](../../docs/adr/0001-off-platform-connector.md)). The Connector decodes Flashscore's proprietary wire format, re-encodes each update as JSON, and HMAC-signs an HTTPS POST to this Worker ([ADR 0007](../../docs/adr/0007-drop-protobuf-for-json-and-native-rpc.md)).

Three responsibilities:

1. **Fixture sync (cron)** — pull the calendar window (−7…+7 days) from Flashscore's per-day feeds and upsert leagues, teams, and matches into Turso.
2. **Edge ingress (HTTP)** — public route that receives HMAC-signed POSTs from the Connector and forwards each update to the relevant `MatchDurableObject` via Workers RPC.
3. **Retention purge (cron)** — drop `match_events` rows for matches that have left the −7-day window so Turso storage stays bounded.

## Data Provider: Flashscore

- **Per-day fixtures feed:** `https://2.flashscore.ninja/2/x/feed/f_1_{dayIndex}_2_en_1`
  - `dayIndex = 0` is today, `1` is tomorrow, `-1` is yesterday, etc.
  - The Worker walks `dayIndex` from `-7` to `+7` (15 calls) on each fixture-sync cron run.
- **Live updates:** consumed off-platform by the Connector (single long-lived Node process). This Worker never opens a client WebSocket to Flashscore.

The fixtures feed uses Flashscore's proprietary wire format and is parsed here. The live update wire format is parsed in the Connector, not this Worker.

## Bindings

- `MATCH_DO` — `DurableObjectNamespace` for `MatchDurableObject`. Used to call DO RPC methods.
- `DB` — `@flash/db` Drizzle client (Turso) for fixture/league/team upserts and event purges. Used by the fixture and retention crons only; the edge ingress route never touches Turso ([ADR 0002](../../docs/adr/0002-matchdo-owns-status-transitions.md)).
- `FLASHSCORE_AUTH` — secret(s) needed to authenticate against Flashscore's fixtures feed (TBD pending vendor docs).
- `CONNECTOR_HMAC_KEY` — shared secret used to verify HMAC signatures on inbound POSTs from the Connector.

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
   - `matches` (id, league_id, home_team_id, away_team_id, start_time, status, home_score, away_score, last_minute, `provider_day`, updated_at)
   - `provider_day` is the resolved date for the feed's `dayIndex` — the match's canonical day bucket. The MatchDO reads it to address the right `DayDurableObject` ([ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)).
3. The cron does not touch `match_events` for live matches; the DO owns that until match-end.

## Edge Ingress Flow

The Worker exposes a single authenticated POST route (e.g. `POST /ingest`) that accepts updates from the Connector.

1. **Verify HMAC.** The Connector sends a signed POST: the body is the JSON-encoded update; headers carry the signature, a monotonic timestamp, and the `match_id`. The Worker rejects any request whose signature does not verify against `CONNECTOR_HMAC_KEY`, or whose timestamp is outside a tight replay window.
2. **Validate shape.** Parse the JSON body against the `@flash/schema` Zod schema before forwarding. HMAC authenticates the sender; this validates the shape. A body that fails the schema is rejected `4xx` ([ADR 0007](../../docs/adr/0007-drop-protobuf-for-json-and-native-rpc.md)).
3. **Forward to MatchDO.** On a verified, valid request:
   - `const stub = env.MATCH_DO.get(env.MATCH_DO.idFromName(matchId));`
   - `const { accepted } = await stub.applyUpdate(update, providerEventId);`
   - `update` is the parsed object, passed over RPC via structured clone — no codec. `providerEventId` is the Connector's idempotency key (Flashscore's event id when present, otherwise a content hash).
4. **Respond.** Return `204` on `accepted: true`, `200` with a small JSON body on `accepted: false` (dedup hit), `4xx` on signature or schema failure, `5xx` on RPC failure. The Connector treats `5xx` as retryable.

The edge ingress route is the **only** writer into a live `MatchDurableObject`. It performs no Turso writes and no cache purges of its own; both are owned by the DO ([ADR 0002](../../docs/adr/0002-matchdo-owns-status-transitions.md)).

Ingestion is stateless beyond fixture/retention cron state and the HMAC verification step; no sequence numbers are assigned ([ADR 0005](../../docs/adr/0005-drop-sequence-number.md)).

### Resync after Connector reconnect

When the Connector's upstream WebSocket drops and reconnects, the Connector sends a full `MatchState` snapshot per live match to this route via the same `applyUpdate` envelope. The DO treats it as authoritative and overwrites in-memory state. No separate RPC path is needed ([ADR 0001](../../docs/adr/0001-off-platform-connector.md)).

## Retention Purge Flow (cron)

A second cron (e.g. daily) deletes `match_events` rows belonging to matches whose `start_time` is older than `now − 7 days`. The parent `matches` rows are kept (they are small and useful for future history features).

## Idempotency, Ordering, Recovery

- **Dedup at the DO**, keyed by `providerEventId` when available, otherwise by a content hash supplied by the Connector. The DO drops repeats and returns `{ accepted: false }`.
- **Ordering:** the Connector's upstream WebSocket is the source of order. HTTP POSTs to the edge ingress preserve that order in practice because the Connector serializes per-match dispatch. The wire format does not carry a monotonic counter ([ADR 0005](../../docs/adr/0005-drop-sequence-number.md)).
- **Gap recovery:** handled by the Connector sending a full snapshot per live match on reconnect (see "Resync" above). The fixture cron is the longer-tail recovery if the Connector itself is offline for an extended period.

## What This Worker Does Not Do

- It does not hold any per-match domain state. The DO owns that.
- It does not subscribe to Flashscore's live WebSocket; the off-platform Connector does ([ADR 0001](../../docs/adr/0001-off-platform-connector.md)).
- It does not write Turso during a live match. The MatchDO owns the `SCHEDULED → LIVE` flip and the post-match flush ([ADR 0002](../../docs/adr/0002-matchdo-owns-status-transitions.md)).
- It does not talk to the web app or to clients.
- It does not own the WebSocket served to browsers — that is the DO.
- It does not write the `DayDurableObject`. The day scoreboard is fed by each MatchDO from its merged state, not by edge ingress (which sees only the raw update) — [ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md).

## Integration Points

- **Inputs:** Flashscore fixtures HTTP feed (`f_1_{dayIndex}_2_en_1`); HMAC-signed POSTs from the off-platform Connector on the edge ingress route; scheduled cron triggers (fixture sync, retention purge).
- **Outbound:** RPC to `@flash/durable-objects`. Drizzle/Turso writes via `@flash/db` (cron paths only). Shape validation + typed shapes via `@flash/schema`.

## Open Questions

- **Flashscore live WS protocol.** Auth handshake, frame format, heartbeat, and reconnect semantics are owned by the Connector, but the Connector implementation is still pending a dedicated design pass.
- **Provider event id.** Whether Flashscore exposes a stable per-event id is unconfirmed. If not, the Connector derives one (e.g. hash of `match_id + minute + kind + player`) and forwards it as `providerEventId`.
- **Cron cadence.** 6h fixture sync is a starting guess. Schedule changes and new fixtures may need more aggressive polling for the near window.
- **HMAC replay window.** The exact tolerance for clock skew on the timestamp header is not pinned. To be decided alongside the Connector implementation.
