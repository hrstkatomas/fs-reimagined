# App: @flash/web

User-facing web application. SEO-friendly SSR followed by real-time hydration.

## Stack

- **Framework:** TanStack Start (React-based, full-stack).
- **Host:** Cloudflare Workers (native), not Pages. The same Worker handles SSR and asset serving.
- **Client state:** TanStack Query.
  - On `/match/:matchId`, the cached `MatchState` is updated in place as JSON frames arrive over the per-match WebSocket.
  - On Home/Calendar, the cached day scoreboard (`MatchTile[]`) is refreshed by a short-interval poll of the day endpoint and merged by `matchId` — no per-tile WebSocket ([ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)).
- **Service bindings:**
  - `MATCH_DO` — `DurableObjectNamespace` for `MatchDurableObject` (RPC stub + WebSocket origin for `/match/:matchId`).
  - `DAY_DO` — `DurableObjectNamespace` for `DayDurableObject` (RPC stub for the day scoreboard; SSR + poll reads — [ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)).
  - `DB` — `@flash/db` Drizzle client connected to Turso for fixture/history reads.
- **Caching:** Cloudflare Cache API. The `match:<id>` tag is used on the match-detail route only; Home, Calendar, and the day-scores poll are cached with a short TTL (~2–3 s) and no `Cache-Tag` header (see [ADR 0003](../../docs/adr/0003-no-day-cache-tag-on-home-and-calendar.md)). The short TTL on the poll is the edge-cache shield that decouples DayDO read load from viewer count ([ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)). The `match:<id>` tag is purged best-effort and coalesced through the `PurgeCoordinator` DO, not by MatchDO directly ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)); the route's short TTL is the freshness floor regardless of whether a purge has landed.

## Pages

| Route                     | Purpose                                                                                  | Data source                       | Cache strategy                                                       |
| ------------------------- | ---------------------------------------------------------------------------------------- | --------------------------------- | -------------------------------------------------------------------- |
| `/` (Home / Today)        | Today's matches: live, scheduled, finished. Live tiles update with score + minute.       | Turso (fixtures) **+** DayDO (live overlay) | Short TTL (~2–3s). No `Cache-Tag`.                            |
| `/calendar/:date`         | A specific day's matches within the **−7…+7** window (recent past or near future).       | Turso (fixtures); **+** DayDO if the day has live matches | Long TTL for past days; short TTL (~2–3s) for today/days with live matches. No `Cache-Tag`. |
| `/match/:matchId`         | Single match: teams, score, minute, chronological incidents (goal, yellow, red, sub).    | DO RPC (live) **or** Turso (finished) | Live: short TTL + `match:<id>` tag. Finished: long TTL (hours/days). |

Home and Calendar SSR call the **DayDurableObject** once (`getDay()`) for the live overlay and merge it onto the Turso fixture list — no fan-out to individual `MatchDurableObject`s, and no per-tile WebSocket after hydration ([ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md), superseding [ADR 0004](../../docs/adr/0004-home-ssr-reads-turso-only.md)). A past Calendar day is finished data, so it reads Turso only and skips the DayDO. The "live vs finished" branch on `/match/:matchId` is decided by the match's status field, sourced from Turso during the request.

## SSR Flow

1. Request reaches the Worker. The Worker resolves the route and the relevant match/day.
2. For Home (`/`) and Calendar (`/calendar/:date`): read the day's fixture list from Turso via `@flash/db` (teams, kickoff times, status), and — when the day has live matches — read the live overlay from the DayDO in one RPC, `DAY_DO.get(idFromName("day:" + providerDate)).getDay()`. Merge the `MatchTile[]` onto the fixture rows by `matchId`. First paint is event-fresh; there is no fan-out to individual MatchDOs ([ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)). A past Calendar day is finished data and skips the DayDO.
3. For `/match/:matchId`: if status is `LIVE`, call `MATCH_DO.get(id).getState()` via RPC (returns a typed `MatchState` object — no decode step). If status is `SCHEDULED` or `FINISHED`, read from Turso via `@flash/db`.
4. Render HTML.
5. Write the response into the Cloudflare cache via `caches.default.put()`, setting `Cache-Control` (and, on `/match/:matchId` only, `Cache-Tag`) headers appropriate for the route (see table above).
6. Subsequent requests are served from the edge cache until the TTL elapses, or — on `/match/:matchId` — until the best-effort, coalesced `match:<id>` purge lands ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)). Because the purge is best-effort, the TTL is always the freshness floor.

## Hydration Flow

1. Client receives SSR HTML and hydrates the React tree. What happens next depends on the page.

### `/match/:matchId` — per-match WebSocket

2. The client opens a WebSocket to `wss://.../match/:matchId/ws` (routed by the Worker to `MATCH_DO.get(id).fetch(...)` with the `Upgrade` header).
3. The DO sends the current `MatchState` as the first JSON message. The client parses it and writes to the TanStack Query cache, replacing any SSR-bootstrapped state.
4. Subsequent JSON frames are parsed and merged into the cache. React re-renders affected components.
5. On WebSocket reconnect, the client treats the first incoming `MatchState` as authoritative and overwrites its cached state — every frame is a full snapshot, so no gap-detection logic is needed ([ADR 0005](../../docs/adr/0005-drop-sequence-number.md)).
6. If the DO refuses the upgrade with `410 Gone`, the match has finished ([ADR 0006](../../docs/adr/0006-finished-match-handoff.md)). The client stops reconnect attempts for that `match_id` and renders the terminal state; finished-match detail reads from Turso.

### Home / Calendar — day scoreboard poll

7. The client opens **no** WebSocket. For a day with live matches it polls `GET /api/day/:date/scores` every ~2–3 s and merges the returned `MatchTile[]` into the cached scoreboard by `matchId` ([ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)).
8. A tile present in the poll that was `SCHEDULED` at first paint has just gone live — the client flips it. A tile with `status: FINISHED` renders its terminal score. When no match remains live for the day, the client stops polling.
9. The poll is edge-cached (~2–3 s TTL), so most polls are served from the nearest PoP and never reach the DayDO — viewer count is decoupled from DayDO load.

## Real-time Paths and Fallbacks

Two independent live paths, one per page kind:

- **`/match/:matchId`** is push (WebSocket). If it fails to open within 5 seconds, or disconnects and fails to reopen within a backoff window, the client falls back to polling the DO over HTTP:
  - `GET /match/:matchId/state` → Worker forwards to `MATCH_DO.get(id).fetch(req)`, returning the current `MatchState` as JSON.
  - Poll interval: 10 seconds for live matches; stop once status is `FINISHED` or the DO responds `410 Gone` ([ADR 0006](../../docs/adr/0006-finished-match-handoff.md)).
  - This path hits the same DO RAM/storage the WebSocket uses, so polled and pushed clients are eventually consistent within one tick.
- **Home / Calendar** is already pull (the day-scores poll). It has no WebSocket to fall back from; the edge-cached poll is its primary and only live path, and it degrades gracefully — a missed poll just means the grid is one interval staler.

## What This App Does Not Do

- No authentication, no user accounts, no favorites — the site is fully anonymous.
- No service-worker offline mode or push notifications in v1.
- No i18n.
- No analytics integration is defined yet (deferred).

## Integration Points

- **Inputs:** Browser HTTP requests, the `/api/day/:date/scores` poll, WebSocket upgrades (match detail only), HTTP polls (match-detail fallback).
- **Outbound (server-side):** RPC to `@flash/durable-objects` — `MATCH_DO.getState()` for live match detail, `DAY_DO.getDay()` for Home/Calendar SSR and the day poll; reads from `@flash/db`; typed shapes via `@flash/schema` (`MatchState`, `MatchTile`). The web app never talks to Flashscore directly — `@flash/ingestion` is the only service that does.
