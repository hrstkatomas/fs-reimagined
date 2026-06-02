# FS-Reimagined: High-Performance Sports Platform

A real-time, global soccer livescores platform built on Cloudflare's edge stack.
Goal: serve millions of fans worldwide with sub-100ms live updates, fast SEO-friendly first paint, and near-zero idle cost.

## Product Scope (v1)

- **Sport:** Soccer only.
- **Audience:** Anonymous browsing only. No accounts, no personalization.
- **Data provider:** Flashscore (`2.flashscore.ninja` feeds + WebSocket for live updates). See `@flash/ingestion` for the exact endpoints.
- **Calendar window:** −7 days to +7 days from today. Anything outside the window is not displayed and is not retained as event-level detail in Turso.
- **Pages:**
  - **Home / Today** — list of today's matches (live, scheduled, finished). Live tiles update in real time (score and minute).
  - **Calendar** — selectable day within −7…+7. Finished and scheduled matches for that day.
  - **Match Detail** — competing teams, current score, match minute, and a chronological list of incidents (goal with scorer, yellow card, red card, substitution).

Anything outside this scope (accounts, push notifications, multi-sport, lineups, stats, commentary, i18n) is explicitly deferred.

## Tech Stack

| Layer         | Technology                | Why                                                                                       |
| ------------- | ------------------------- | ----------------------------------------------------------------------------------------- |
| Framework     | TanStack Start            | SSR + client hydration with the same React component tree. SEO-ready first paint.         |
| Compute       | Cloudflare Workers        | Globally-distributed execution. Scale-to-zero billing. Native bindings to DOs and Turso.  |
| Live engine   | Durable Objects (DO)      | `MatchDO`: one per live match — canonical state, browser WebSockets, dirty-tag marking. `DayDO`: one per day — compact scoreboard read-model for Home/Calendar ([ADR 0008](./docs/adr/0008-day-do-read-model-and-cached-poll.md)). `PurgeCoordinator`: singleton — batches cache-tag purges within the account purge-rate budget ([ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md)). |
| Wire format   | JSON + native objects     | JSON only at the wire boundaries (Connector POST, browser WS/poll). RPC + DO storage pass native objects via structured clone — no explicit codec ([ADR 0007](./docs/adr/0007-drop-protobuf-for-json-and-native-rpc.md)). |
| Service comm. | Workers RPC               | Typed method calls between Workers and DOs. Plain JS objects ride the wire via structured clone. No HTTP serialization on the hot path. |
| Boundary types| Zod                       | Single source of truth: schema → inferred TS type → runtime validator at inbound boundaries ([ADR 0007](./docs/adr/0007-drop-protobuf-for-json-and-native-rpc.md)). |
| Transport     | WebSocket (match detail) + cached poll (Home/Calendar) | `/match/:id` holds one hibernatable WebSocket to its MatchDO (DO sleeps while idle). Home/Calendar hold no connection — they poll a short-TTL day endpoint, edge-cached ([ADR 0008](./docs/adr/0008-day-do-read-model-and-cached-poll.md)). |
| Fallback      | DO HTTP polling           | If the match-detail WebSocket fails, the client polls the MatchDO's `fetch()` endpoint for the same JSON state. |
| Edge cache    | Cloudflare Cache API + tags | SSR HTML cached at the edge. `/match/:id` invalidated by best-effort `match:<id>` tag purges, coalesced through the purge coordinator ([ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md)); Home/Calendar TTL-only. |
| Cold storage  | Turso (libSQL)            | Multi-region replicated SQLite for fixtures, leagues, teams, and finished match history. |

## System Interconnection

```
        ┌─────────────────────┐
        │ Flashscore provider │
        │   (live WebSocket)  │
        └──────────┬──────────┘
                   │ proprietary frames
                   ▼
        ┌─────────────────────┐
        │     Connector       │  off-platform Node service, single instance.
        │  (off-platform VM)  │  Decodes Flashscore frames, re-encodes as JSON,
        └──────────┬──────────┘  HMAC-signs HTTPS POSTs. See ADR 0001 / ADR 0007.
                   │ HMAC-signed POST (JSON body)
                   ▼
        ┌─────────────────────┐    fixture cron    ┌─────────────────────┐
        │  @flash/ingestion   │───────────────────▶│        Turso        │
        │ (Cloudflare Worker) │   (−7…+7 days)     │ (matches, leagues,  │
        │  - edge ingress     │                    │  teams, events)     │
        │  - fixture cron     │                    └──────────▲──────────┘
        │  - retention cron   │                               │
        └──────────┬──────────┘                               │ status flip
                   │ Workers RPC                              │ on first event;
                   │ applyUpdate(update,                      │ final flush on
                   │             providerEventId)             │ LIVE → FINISHED.
                   ▼                                          │ See ADR 0002.
        ┌─────────────────────┐                               │
        │ MatchDurableObject  │──── markDirty(tag) ───────────┤
        │   (1 per match_id)  │     (`match:<id>` only;       │
        │ ┌─────────────────┐ │      no day tag — ADR 0003)   │
        │ │ MatchState      │ │                               │
        │ │ (objects in     │ │   updateTile(tile) per        │
        │ │  storage+RAM)   │ │   accepted event (ADR 0008)   │
        │ └─────────────────┘ │             │                 │
        └───┬─────────┬───────┘             ▼                 │
            │ WS      │ poll      ┌─────────────────────┐      │
            │ (match) │ f/b       │ DayDurableObject    │      │
            │         │           │  (1 per match day)  │      │
            │         │           │  scoreboard tiles   │      │
            │         │           └──────────┬──────────┘      │
            │         │             getDay() │                 │
            ▼         ▼                      ▼                 │
        ┌─────────────────────┐                               │
        │     @flash/web      │── SSR (/match/:matchId) ── MatchDO RPC (live),
        │ (TanStack Start on  │                            Turso (finished).
        │  Cloudflare Workers)│── SSR (Home/Calendar): Turso fixtures
        │                     │   + DayDO overlay (ADR 0008) ─┤
        │                     │── poll /api/day/:date/scores → DayDO (edge-cached)
        └──────────┬──────────┘
                   │ SSR HTML
                   ▼
        ┌─────────────────────┐
        │  Cloudflare Edge    │  /match: tagged + TTL. Home/Calendar: TTL only.
        │       Cache         │
        └──────────┬──────────┘
                   ▼
                 Browser
```

> Cache purges are not issued directly by MatchDO. Each MatchDO calls `PurgeCoordinator.markDirty("match:<id>")`; the singleton coordinator coalesces and rate-limits the actual Cloudflare purge-by-tag calls ([ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md)).

### 1. Ingestion (the pulse)

- The live subscription to Flashscore lives off-platform in the **Connector** (single Node service on a small VM / container). The Connector decodes Flashscore's proprietary live wire format, re-encodes each update as JSON, and HMAC-signs an HTTPS POST to `@flash/ingestion`'s edge ingress route ([ADR 0001](./docs/adr/0001-off-platform-connector.md), [ADR 0007](./docs/adr/0007-drop-protobuf-for-json-and-native-rpc.md)).
- `@flash/ingestion` runs on Cloudflare Workers with three responsibilities: the edge ingress route (HMAC verify + forward to DO via RPC), a fixture-sync cron over Flashscore's per-day feed (`f_1_{dayIndex}_2_en_1`, dayIndex −7…+7), and a retention purge cron for stale `match_events`.
- The DO's `applyUpdate` RPC returns `{ accepted: boolean }`. There is no monotonic sequence counter on the wire — every `MatchState` frame is a full snapshot ([ADR 0005](./docs/adr/0005-drop-sequence-number.md)). Idempotency is handled inside the DO via the Connector-supplied `providerEventId` (or a content hash when absent).

### 2. Live state (the brain)

- Each live match has exactly one `MatchDurableObject`, addressed by `idFromName(match_id)`.
- The DO holds the current `MatchState` as a structured object in its embedded SQLite (`state.storage`) and keeps the most recent events in RAM for fast catch-up.
- Every accepted `applyUpdate`: persists the new snapshot to `state.storage`, broadcasts the new `MatchState` over all attached WebSockets (JSON text frame), marks `match:<id>` dirty on the purge coordinator (best-effort, coalesced — [ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md); no `day:<YYYY-MM-DD>` purge — [ADR 0003](./docs/adr/0003-no-day-cache-tag-on-home-and-calendar.md)), and pushes a compact tile to the day's `DayDurableObject` ([ADR 0008](./docs/adr/0008-day-do-read-model-and-cached-poll.md)). The dirty-mark and tile push run under `ctx.waitUntil`, off the hot path.
- A second DO type, the **`DayDurableObject`**, holds one compact tile (`{ score, minute, status }`) per match for a given match day. It is a passive read-model: fed by MatchDOs, read by Home/Calendar, holding no WebSockets and broadcasting nothing. Viewer fan-out on day pages is absorbed by the edge cache in front of the poll, not by this DO ([ADR 0008](./docs/adr/0008-day-do-read-model-and-cached-poll.md)).
- **No per-event mid-match Turso writes.** Two bounded once-per-match transitions are written by the DO ([ADR 0002](./docs/adr/0002-matchdo-owns-status-transitions.md)): the `SCHEDULED → LIVE` flip on the first event of the DO's lifetime, and the final snapshot + event log on `LIVE → FINISHED`.
- The finish handoff is ordered **commit → close** (the `match:<id>` purge is best-effort via the coordinator and no longer gates the close — [ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md)), after which the DO writes a tombstone and drops the live state. Subsequent WebSocket upgrades for that `match_id` return `410 Gone` ([ADR 0006](./docs/adr/0006-finished-match-handoff.md)). The tombstone is swept by the retention cron after the calendar window.

### 3. SSR + hydration (the handoff)

- **Home (`/`)** and **Calendar (`/calendar/:date`)** SSR read the day's fixture list from Turso (teams, kickoff times, status) and merge a live overlay from a single `DayDurableObject.getDay()` RPC. First paint is event-fresh; there is **no fan-out to individual MatchDOs** ([ADR 0008](./docs/adr/0008-day-do-read-model-and-cached-poll.md), superseding [ADR 0004](./docs/adr/0004-home-ssr-reads-turso-only.md)). A past Calendar day is finished data and reads Turso only.
- **`/match/:matchId`** SSR calls the relevant `MatchDurableObject` once via RPC when the match is live; reads Turso when finished.
- The response is stored in the Cloudflare edge cache. `/match/:matchId` is tagged with `match:<id>` (short TTL live, long TTL finished). Home, Calendar, and the `GET /api/day/:date/scores` poll use **TTL only** (~2–3 s on live days), no `Cache-Tag` ([ADR 0003](./docs/adr/0003-no-day-cache-tag-on-home-and-calendar.md)).
- On hydration the live path forks by page. **`/match/:matchId`** opens one WebSocket to its MatchDO and receives the current `MatchState` as the first frame plus every change. **Home/Calendar** open no WebSocket: they poll `/api/day/:date/scores` every ~2–3 s and merge the returned `MatchTile[]` by `matchId`. The day poll is edge-cached, so viewer count is decoupled from DayDO load ([ADR 0008](./docs/adr/0008-day-do-read-model-and-cached-poll.md)).
- If the match-detail WebSocket fails, that client falls back to polling the MatchDO's HTTP `fetch()` endpoint; a `410 Gone` means the match has finished and the client stops reconnecting. Home/Calendar have no WebSocket to lose — the edge-cached day poll is their primary live path and degrades to one-interval-staler on a missed poll.

## Package Map

| Package                  | Path                        | Description                                                              |
| ------------------------ | --------------------------- | ------------------------------------------------------------------------ |
| `@flash/web`             | `apps/web`                  | TanStack Start app on Cloudflare Workers. SSR + hydrated client.         |
| `@flash/ingestion`       | `packages/ingestion`        | Worker for provider webhooks, scheduled fixture sync, and RPC-to-DO.     |
| `@flash/durable-objects` | `packages/durable-objects`  | `MatchDurableObject`: live state, WebSockets, dirty-tag marking, Turso flush. `DayDurableObject`: per-day scoreboard read-model for Home/Calendar. `PurgeCoordinatorDurableObject`: singleton cache-tag purge coalescer. |
| `@flash/db`              | `packages/db`               | Drizzle ORM schema + Turso client. Fixtures, leagues, teams, history.    |
| `@flash/schema`          | `packages/schema`           | Zod schemas for boundary shapes; TS types inferred, validators for inbound boundaries. |

The monorepo is managed with Turborepo. Service-to-service wiring uses Cloudflare **service bindings** (no shared secrets, no public URLs between internal services).

## Key Architectural Patterns

1. **Off-platform Connector for the upstream WebSocket.** A single long-lived Node process holds the Flashscore live subscription off-platform and pushes updates into Cloudflare via HMAC-signed HTTPS POSTs. Cloudflare Workers and Durable Objects are not used to hold a client-side WebSocket to a third party ([ADR 0001](./docs/adr/0001-off-platform-connector.md)).
2. **WebSocket Hibernation for clients.** The DO uses the Hibernation API for **inbound** browser WebSockets: connections persist while the DO is evicted from memory. Billable CPU time accrues only when an event wakes the DO.
3. **RPC-first internal communication.** All Worker-to-Worker and Worker-to-DO calls use Workers RPC with typed stubs. Plain JS objects ride along via structured clone — no explicit codec. No internal `fetch()` on the hot path.
4. **JSON at the wire boundaries, native objects everywhere else.** Provider frames are decoded once at the Connector and re-encoded as JSON for the edge-ingress POST. Inside the platform, RPC payloads and DO `state.storage` are native objects (structured clone). Browser WebSocket frames and poll responses are JSON. `@flash/schema`'s Zod schemas are the single source of truth for boundary shapes, with TS types inferred and runtime validation at inbound boundaries only. Each `MatchState` frame is a complete snapshot, with no per-frame ordering metadata ([ADR 0005](./docs/adr/0005-drop-sequence-number.md), [ADR 0007](./docs/adr/0007-drop-protobuf-for-json-and-native-rpc.md)).
5. **MatchDO owns every live-match write.** All Turso writes during a match's live lifetime (the `SCHEDULED → LIVE` flip and the post-match flush) and all cache-tag dirty-marking (`match:<id>` only) happen inside the `MatchDurableObject`; the actual purge is issued by the singleton `PurgeCoordinator` ([ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md)). Edge ingress is a thin verify-and-forward Worker. The finish sequence is ordered **commit → close** (purge best-effort via the coordinator), followed by a tombstone that causes subsequent WebSocket upgrades to return `410 Gone` ([ADR 0002](./docs/adr/0002-matchdo-owns-status-transitions.md), [ADR 0006](./docs/adr/0006-finished-match-handoff.md), [ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md)).
6. **Edge cache: tagged for the page that needs precise invalidation, TTL-only everywhere else; purges coalesced.** `/match/:matchId` uses `match:<id>` tags, invalidated by best-effort purges that MatchDO routes through a singleton `PurgeCoordinator` to stay within the account purge-rate budget ([ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md)). Home, Calendar, and the day-scores poll use a short TTL (~2–3s) with no `Cache-Tag` — live freshness on day-scoped pages comes from the cached poll, not from purging shared tags ([ADR 0003](./docs/adr/0003-no-day-cache-tag-on-home-and-calendar.md)). Live freshness never depends on a purge landing — the TTL is the floor.
7. **Day-scoped pages read a per-day aggregate, not a fan-out.** Home and Calendar SSR merge the Turso fixture list with a single `DayDurableObject.getDay()` read, and after hydration a short-TTL cached poll keeps the grid fresh — no per-tile WebSocket, no SSR fan-out to individual MatchDOs. The DayDO is a read-model (no connections, no broadcast), so the edge cache absorbs viewer fan-out and no sharding is needed for v1. `/match/:matchId` keeps its single per-match WebSocket ([ADR 0008](./docs/adr/0008-day-do-read-model-and-cached-poll.md), superseding [ADR 0004](./docs/adr/0004-home-ssr-reads-turso-only.md)).

## Observability

The only observability requirement for v1 is "see how the code ran in Cloudflare Workers." We use Cloudflare's built-in tooling — no external APM.

- **Workers Logs.** Each Worker and Durable Object enables the `observability` block in its `wrangler.toml`. `console.log` / `console.error` calls are retained for ~3 days and are browsable, filterable, and searchable from the Cloudflare dashboard.
- **`wrangler tail`.** Live-stream a deployed Worker or DO's logs locally during development and incident response.

Code-side conventions:

- Use `console.log(JSON.stringify({...}))` for any structured event so the dashboard's filters work.
- Always include the `match_id` in DO and ingestion logs so a single match can be followed end-to-end.
- Log at error level on every caught exception. Do not swallow.

## Architecture Decision Records

Cross-cutting architectural decisions live in [docs/adr/](./docs/adr). Each ADR records the context, decision, alternatives considered, and trade-offs. Currently accepted:

- [ADR 0001](./docs/adr/0001-off-platform-connector.md) — Provider live WebSocket lives off-platform in the Connector
- [ADR 0002](./docs/adr/0002-matchdo-owns-status-transitions.md) — MatchDO owns all live-match Turso transitions and cache purges
- [ADR 0003](./docs/adr/0003-no-day-cache-tag-on-home-and-calendar.md) — Drop the `day:<YYYY-MM-DD>` cache tag on Home and Calendar
- [ADR 0004](./docs/adr/0004-home-ssr-reads-turso-only.md) — Home and Calendar SSR read only Turso *(superseded by ADR 0008)*
- [ADR 0005](./docs/adr/0005-drop-sequence-number.md) — Drop `sequence_number` from `MatchState`
- [ADR 0006](./docs/adr/0006-finished-match-handoff.md) — Finished-match handoff ordering, tombstone, and `410 Gone`
- [ADR 0007](./docs/adr/0007-drop-protobuf-for-json-and-native-rpc.md) — Drop Protobuf: native objects over RPC/storage, JSON at the wire boundaries, Zod for shapes
- [ADR 0008](./docs/adr/0008-day-do-read-model-and-cached-poll.md) — Day Durable Object read-model + cached poll for Home/Calendar; retire per-tile WebSocket fan-out
- [ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md) — Coalescing purge coordinator; cache purges are best-effort over a TTL floor

Canonical terminology used across the repo (Connector, Edge ingress, MatchDO, Live tile, Resync, etc.) is defined in [CONTEXT.md](./CONTEXT.md).

## Open Questions / TBD

- **Flashscore wire format (live).** The Connector decodes Flashscore's proprietary live WS frames. The exact parsing layer and the auth handshake will be pinned when the Connector implementation begins.
- **Provider event identifier.** Whether Flashscore exposes a stable per-event id usable for dedup, or whether the Connector must derive one (e.g. content hash), is not yet confirmed.
- **Schema versioning.** Strategy for evolving the shared `@flash/schema` shapes without breaking already-deployed Workers/DOs is documented at a high level only.
- **Connector security hardening.** HMAC replay window, key rotation, and IP allowlisting on the edge ingress route are not pinned in detail.
- **Observability surface.** No external APM in v1 (Cloudflare Workers Logs only). A counter pair for `dedup_hits_total` and `accepted_total` is wanted; the metric exporter is undecided.
