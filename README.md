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
| Live engine   | Durable Objects (DO)      | One DO per live match. Holds canonical state, owns WebSockets, triggers cache purges.     |
| Wire format   | Protobuf                  | Compact binary payloads between ingestion → DO → client. Small DO storage footprint.      |
| Service comm. | Workers RPC               | Typed method calls between Workers and DOs. No HTTP serialization overhead on the hot path. |
| Transport     | Hibernatable WebSockets   | Persistent client connection. DO sleeps while idle; no billable time without traffic.     |
| Fallback      | DO HTTP polling           | If the WebSocket fails, clients poll the DO's `fetch()` endpoint for the same binary state. |
| Edge cache    | Cloudflare Cache API + tags | SSR HTML cached at the edge, purged by the DO on score/incident events.                  |
| Cold storage  | Turso (libSQL)            | Multi-region replicated SQLite for fixtures, leagues, teams, and finished match history. |

## System Interconnection

```
        ┌────────────────────┐
        │  Data Provider     │
        │  (e.g. webhook)    │
        └─────────┬──────────┘
                  │ JSON + signature
                  ▼
        ┌────────────────────┐         cron        ┌─────────────────────┐
        │  @flash/ingestion  │────────────────────▶│       Turso         │
        │ (Cloudflare Worker)│   fixture seeding   │ (matches, leagues)  │
        └─────────┬──────────┘                     └──────────▲──────────┘
                  │ Workers RPC                                │ flush every N min
                  │ + Protobuf payload                         │ + match-end
                  ▼                                            │
        ┌────────────────────┐                                 │
        │ MatchDurableObject │─────── cache-tag purge ─────────┤
        │  (1 per match_id)  │                                 │
        │ ┌────────────────┐ │                                 │
        │ │ MatchState     │ │                                 │
        │ │ (Protobuf in   │ │                                 │
        │ │  storage+RAM)  │ │                                 │
        │ └────────────────┘ │                                 │
        └────┬──────────┬────┘                                 │
             │ RPC      │ WS (hibernation)                     │
             │          │ + HTTP poll fallback                 │
             ▼          ▼                                      │
        ┌────────────────────┐                                 │
        │     @flash/web     │─── SSR read ────────────────────┘
        │ (TanStack Start on │   (finished matches, fixtures)
        │  Cloudflare Workers)
        └─────────┬──────────┘
                  │ SSR HTML
                  ▼
        ┌────────────────────┐
        │ Cloudflare Edge    │  cached with per-match + per-day tags
        │      Cache         │  short TTL for live, long TTL for finished
        └─────────┬──────────┘
                  ▼
                Browser
```

### 1. Ingestion (the pulse)

- `@flash/ingestion` pulls Flashscore's per-day feed (`f_1_{dayIndex}_2_en_1`) on a cron for the full −7…+7 window, and subscribes to Flashscore's WebSocket for live updates.
- Ingestion parses the proprietary Flashscore wire format, maps each update to a Protobuf `MatchState`/`MatchEvent` from `@flash/schema`, and calls the target `MatchDurableObject` via **Workers RPC**, passing the encoded `Uint8Array`.
- Flashscore does **not** provide a monotonic sequence number per match. Ingestion forwards the provider's event identifier (when present) for dedup; the DO assigns its own monotonic `sequence_number` to each accepted state mutation so clients can detect gaps after a reconnect.

### 2. Live state (the brain)

- Each live match has exactly one `MatchDurableObject`, addressed by `idFromName(match_id)`.
- The DO holds the current `MatchState` in its embedded SQLite (`state.storage`) and keeps the most recent events in RAM for fast catch-up.
- Every state-changing RPC call: stamps the next `sequence_number`, updates storage, broadcasts the new `MatchState` over all attached WebSockets (binary), and purges the relevant Cloudflare cache tags so SSR HTML refreshes on next request.
- **Live matches are not written to Turso.** The DO is the only authoritative store while the match is in progress. On status transition to `FINISHED`, the DO performs a single flush of the final `MatchState` and the full event log to Turso (with retries via `state.storage.setAlarm()`), then drains.

### 3. SSR + hydration (the handoff)

- The Worker serving the web app handles a route, looks up the match, and calls the DO via RPC to get the canonical state. Renders HTML.
- The response is stored in the Cloudflare edge cache, keyed by URL, tagged with `match:<id>` and `day:<YYYY-MM-DD>`. Live matches use a short TTL (~5–10s) as a safety net; finished matches use long TTL (hours).
- On hydration, the client opens a WebSocket to the same DO. The DO immediately sends the current binary `MatchState` so the client is in sync without a separate delta fetch.
- If the WebSocket fails to open, the client falls back to polling the DO's HTTP `fetch()` endpoint.

## Package Map

| Package                  | Path                        | Description                                                              |
| ------------------------ | --------------------------- | ------------------------------------------------------------------------ |
| `@flash/web`             | `apps/web`                  | TanStack Start app on Cloudflare Workers. SSR + hydrated client.         |
| `@flash/ingestion`       | `packages/ingestion`        | Worker for provider webhooks, scheduled fixture sync, and RPC-to-DO.     |
| `@flash/durable-objects` | `packages/durable-objects`  | `MatchDurableObject`: live state, WebSockets, cache purge, Turso flush.  |
| `@flash/db`              | `packages/db`               | Drizzle ORM schema + Turso client. Fixtures, leagues, teams, history.    |
| `@flash/schema`          | `packages/schema`           | Protobuf `.proto` files and generated TypeScript bindings.               |

The monorepo is managed with Turborepo. Service-to-service wiring uses Cloudflare **service bindings** (no shared secrets, no public URLs between internal services).

## Key Architectural Patterns

1. **WebSocket Hibernation.** The DO uses the Hibernation API: WebSocket connections persist while the DO is evicted from memory. Billable CPU time accrues only when a message arrives or an ingestion event wakes the DO.
2. **RPC-first internal communication.** All Worker-to-Worker and Worker-to-DO calls use Workers RPC with typed stubs. Protobuf bytes ride along as `Uint8Array` arguments. No internal `fetch()` on the hot path.
3. **Protobuf everywhere internally.** JSON is decoded once at the ingestion boundary, then everything inside (DO state, WebSocket frames, RPC payloads) is Protobuf binary. The client decodes it once into typed objects for the UI.
4. **Edge cache with tag-based purge.** SSR HTML is cached at the Cloudflare edge. The DO purges `match:<id>` and `day:<date>` tags whenever the underlying state changes, so cached pages stay correct without polling-style revalidation.
5. **DO as single source of truth for live matches.** Live SSR and WebSocket clients both read from the same DO; there is never a divergent "cache vs. truth" path during a match. Turso holds fixtures and post-match history.

## Observability

The only observability requirement for v1 is "see how the code ran in Cloudflare Workers." We use Cloudflare's built-in tooling — no external APM.

- **Workers Logs.** Each Worker and Durable Object enables the `observability` block in its `wrangler.toml`. `console.log` / `console.error` calls are retained for ~3 days and are browsable, filterable, and searchable from the Cloudflare dashboard.
- **`wrangler tail`.** Live-stream a deployed Worker or DO's logs locally during development and incident response.

Code-side conventions:

- Use `console.log(JSON.stringify({...}))` for any structured event so the dashboard's filters work.
- Always include the `match_id` in DO and ingestion logs so a single match can be followed end-to-end.
- Log at error level on every caught exception. Do not swallow.

## Open Questions / TBD

- **Flashscore wire format.** Endpoints are known (`https://2.flashscore.ninja/2/x/feed/f_1_{dayIndex}_2_en_1` for fixtures; a WebSocket for live updates). The exact parsing layer and the live WS protocol will be designed when WebSocket work begins.
- **Provider event identifier.** Whether Flashscore exposes a stable per-event id usable for dedup, or whether ingestion must derive one (e.g. content hash) is not yet confirmed.
- **Schema versioning.** Strategy for evolving the Protobuf schema without breaking already-deployed Workers/DOs is documented at a high level only.
