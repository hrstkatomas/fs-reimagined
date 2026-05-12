# App: @flash/web

User-facing web application. SEO-friendly SSR followed by real-time hydration.

## Stack

- **Framework:** TanStack Start (React-based, full-stack).
- **Host:** Cloudflare Workers (native), not Pages. The same Worker handles SSR and asset serving.
- **Client state:** TanStack Query. The cached `MatchState` is updated in place as binary messages arrive over the WebSocket.
- **Service bindings:**
  - `MATCH_DO` — `DurableObjectNamespace` for `MatchDurableObject` (RPC stub + WebSocket origin).
  - `DB` — `@flash/db` Drizzle client connected to Turso for fixture/history reads.
- **Caching:** Cloudflare Cache API with tag-based purges (`match:<id>`, `day:<YYYY-MM-DD>`).

## Pages

| Route                     | Purpose                                                                                  | Data source                                   | Cache strategy                                                                 |
| ------------------------- | ---------------------------------------------------------------------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------ |
| `/` (Home / Today)        | Today's matches: live, scheduled, finished. Live tiles update with score + minute.       | Turso (fixture list) + DO RPC (live tiles)    | Short TTL + tags `day:<today>`, `match:<id>` per live match on the page.       |
| `/calendar/:date`         | A specific day's matches within the **−7…+7** window (recent past or near future).       | Turso                                         | Long TTL for past days, short TTL + `day:<date>` tag for today/future.         |
| `/match/:matchId`         | Single match: teams, score, minute, chronological incidents (goal, yellow, red, sub).    | DO RPC (live) **or** Turso (finished)         | Live: short TTL + `match:<id>` tag. Finished: long TTL (hours/days).           |

The "live vs finished" branch is decided by the match's status field, sourced from Turso during the request.

## SSR Flow

1. Request reaches the Worker. The Worker resolves the route and the relevant match/day.
2. For each match in scope:
   - If status is `live`, call `MATCH_DO.get(id).getStateProto()` via RPC. Decode with `@flash/schema`.
   - If status is `scheduled` or `finished`, read from Turso via `@flash/db`.
3. Render HTML.
4. Write the response into the Cloudflare cache via `caches.default.put()`, setting `Cache-Tag` and `Cache-Control` headers appropriate for the route (see table above).
5. Subsequent requests are served from the edge cache until a tag is purged by the DO.

## Hydration Flow

1. Client receives SSR HTML and hydrates the React tree.
2. For each live match on the page, the client opens a WebSocket to `wss://.../match/:matchId/ws` (routed by the Worker to `MATCH_DO.get(id).fetch(...)` with the `Upgrade` header).
3. The DO sends the current binary `MatchState` as the first message. The client decodes it and writes to the TanStack Query cache, replacing any SSR-bootstrapped state. The client records the message's `sequence_number`.
4. Subsequent binary frames are decoded and merged into the cache. React re-renders affected tiles.
5. On WebSocket reconnect, the client compares the first incoming `sequence_number` to the last one it saw. If there is a gap, the client treats the new `MatchState` as authoritative (it is a full snapshot, not a delta) — no separate re-fetch is needed.

## Polling Fallback

If the WebSocket fails to open within 5 seconds, or disconnects and fails to reopen within a backoff window, the client falls back to polling the DO over HTTP:

- `GET /match/:matchId/state` → Worker forwards to `MATCH_DO.get(id).fetch(req)`, which returns the current `MatchState` as a binary response.
- Poll interval: 10 seconds for live matches; stop polling once status is `finished`.

The polling path hits the same DO RAM/storage that the WebSocket path uses, so polled and pushed clients are eventually consistent within one tick.

## What This App Does Not Do

- No authentication, no user accounts, no favorites — the site is fully anonymous.
- No service-worker offline mode or push notifications in v1.
- No i18n.
- No analytics integration is defined yet (deferred).

## Integration Points

- **Inputs:** Browser HTTP requests, WebSocket upgrades, HTTP polls.
- **Outbound (server-side):** RPC to `@flash/durable-objects`, reads from `@flash/db`, decode via `@flash/schema`. The web app never talks to Flashscore directly — `@flash/ingestion` is the only service that does.
