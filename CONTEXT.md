# Context: fs-reimagined

Glossary of canonical terms used across this repo. No implementation detail belongs here.

## Terms

### Provider stream

The live WebSocket firehose published by the data provider (Flashscore). The single inbound source of in-progress match updates. Distinct from the provider's per-day fixtures HTTP feed.

### Connector

The off-platform service (small VM / container, runs Node) that holds exactly one subscription to the provider stream, decodes the provider's proprietary wire frames, re-encodes each update into the platform's canonical shape, and pushes the result to the edge. Not part of the Cloudflare estate. Single instance.

### Edge ingress

A public Cloudflare Worker route, part of `@flash/ingestion`, that receives HMAC-signed POSTs from the connector and forwards each update to the relevant `MatchDurableObject` via RPC. The only inbound entry point from the connector into Cloudflare.

### Match Durable Object (MatchDO)

The per-match Durable Object that owns the canonical state of a live match, fans state out to browser WebSockets, marks the match's edge-cache tag dirty on the purge coordinator on state change, and flushes the final snapshot to Turso on transition to `FINISHED`. One instance per `match_id`.

### Day Durable Object (DayDO)

The per-day aggregate that holds the current scoreboard for every match active on a given day — one compact tile (score, minute, status) per match, no event log. Read by Home and Calendar; written by each MatchDO as its match changes. One instance per match day. Distinct from the MatchDO, which owns full per-match state and the browser WebSockets.

### Match day

The day a match belongs to, as assigned by the data provider's per-day fixtures feed. The platform's single canonical calendar bucket: it decides which DayDO a match feeds and which day the match appears under. Not localised per viewer.

### Calendar window

The −7 days to +7 days range relative to today. Fixture rows outside this window are not displayed; event-level detail (`match_events`) is not retained outside this window.

### Live tile

A small card rendered on Home (`/`) and Calendar (`/calendar/:date`) that summarises one match: teams, current score, current minute, status. The SSR HTML carries the Turso fixture row merged with the DayDO live overlay; after hydration, the client keeps live tiles fresh by polling the day scoreboard, not by holding a per-match connection. (The dedicated per-match WebSocket lives on the match-detail page only.)

### Resync

A full-snapshot push from the Connector to a `MatchDurableObject` after the Connector reconnects to the provider stream. Carried as a normal `applyUpdate` envelope; treated by the MatchDO as authoritative, overwriting any state held since the last frame from the live stream.

### Purge coordinator

The singleton Durable Object (`PurgeCoordinatorDurableObject`, `idFromName("purge:global")`) that batches `match:<id>` cache-tag purges into rate-respecting Cloudflare purge-by-tag calls. Domain-agnostic: it batches opaque cache tags, holds no match state and no WebSockets. Fed by `markDirty` calls from each MatchDO. One instance for the whole platform ([ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md)).

### Dirty tag

A cache tag (e.g. `match:<id>`) whose underlying edge content has changed and should be purged. MatchDO marks a tag dirty via the purge coordinator rather than purging directly; the coordinator deduplicates and batches dirty tags before calling the Cloudflare purge API.

### Best-effort purge

The platform's cache-purge guarantee: a purge accelerates edge freshness when the account purge-rate budget allows, but is never required for correctness. The short TTL on cached routes is the floor — a delayed or dropped purge costs at most one extra TTL of staleness. The basis for running on Cloudflare's Free purge budget.
