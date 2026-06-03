# ADR 0004: Home and Calendar SSR read only Turso; live tile freshness is delivered by WebSocket

- **Status:** Superseded by [ADR 0008](./0008-day-do-read-model-and-cached-poll.md)
- **Date:** 2026-05-15

> **Superseded (2026-06-01).** This ADR removed SSR-side per-match fan-out and pushed live-tile freshness onto a per-tile WebSocket. ADR 0008 removes that per-tile WebSocket too, introducing the `DayDurableObject` read-model: Home/Calendar SSR now merge Turso fixtures with one `DayDO.getDay()` read, and live freshness comes from a short-TTL cached poll. The reasoning below is retained as history — its core conclusion ("don't fan out from SSR") survives; its mechanism (per-tile WebSocket) does not.
- **Amends:** the per-route data-source table in the top-level README and `apps/flashscore/README.md`, which state that Home reads from "Turso (fixture list) + DO RPC (live tiles)."

## Context

The original design called for Home (`/`) and Calendar (`/calendar/:date`) SSR to read the fixture list from Turso and then fan out a Workers RPC to every live match's `MatchDurableObject` to populate the live tiles in the SSR HTML.

At v1 peak load (roughly 50 simultaneous live matches on a busy Saturday afternoon), a single cache miss on Home triggers ~50 parallel `getStateProto()` RPC calls from the SSR Worker. With ADR 0003 in place, the Home cache miss rate is bounded by TTL (target ~10 seconds per Cloudflare PoP), but with ~300 PoPs globally each independently caching, the steady-state fan-out across the fleet still sits in the low thousands of MatchDO RPCs per second. Each call wakes a hibernated DO, runs an SSR-only read, and lets the DO drop back. The cost is real and the benefit it buys is "first-paint scores are event-fresh."

The cost-vs-benefit shifts when the client side is examined. After hydration, the browser opens one WebSocket per live tile, attaches to each match's MatchDO, and receives the current `MatchState` as the first frame plus every subsequent change. This happens within roughly one second of TTFB. The SSR snapshot therefore controls the user experience for only one second of every page view — and only for users with JavaScript enabled.

In short: SSR-side DO fan-out exists to win one second of first-paint freshness for hydrated clients, while paying the cost of the fan-out at every cache miss across every PoP.

## Decision

Home and Calendar SSR read **only Turso** for all matches, including live ones. The SSR Worker does not call any MatchDO when rendering these pages.

- The Turso `matches` row carries the most recent score and minute known to Turso. For live matches this is whatever the fixture cron last wrote (up to six hours stale) plus the `SCHEDULED → LIVE` status flip written by the MatchDO at kickoff.
- After hydration, the client opens one WebSocket per live tile to the relevant MatchDO. The first frame received from the DO is the current authoritative `MatchState`. The tile reconciles its visible state to that frame within a tick.
- The `/match/:matchId` page is unaffected by this ADR. Live match detail continues to call the relevant MatchDO once per request (one RPC, not fifty), and finished match detail continues to read from Turso.

The `@flash/web` SSR layer therefore has zero outbound RPC dependency on `@flash/durable-objects` for day-scoped pages.

## Consequences

### Positive

- **SSR fan-out on day-scoped pages collapses from N to zero.** Home and Calendar render with a single Turso read.
- **MatchDO hibernation is fully effective.** A live MatchDO is woken by ingestion events and by client WebSocket attachments. It is not woken by anonymous SSR requests for Home.
- **Tail latency on day-scoped pages is bounded by Turso alone.** A single slow MatchDO can no longer drag Home's P99.
- **The "thundering DO wake" failure mode on a goal-heavy weekend is removed.** SSR pressure on MatchDOs no longer scales with the number of live matches.
- **Implementation is simpler.** The SSR Worker's data layer is one Drizzle query per page. No parallel RPC orchestration, no partial-failure handling for a slow tile, no per-tile error fallback in the renderer.

### Negative

- **First-paint live-tile scores are stale by up to one fixture-cron tick (six hours).** Hydrated clients see truth within one second. Non-JavaScript clients (notably search-engine crawlers, feed scrapers, and the rare reader who disables JS) see only the cron snapshot.
- **The README's per-route data-source tables become misleading** and must be amended.
- **SEO crawlers do not see live scores in the SSR HTML.** This is acceptable for the platform's product surface — crawlers index page structure, team names, kickoff times, and link graphs to match-detail pages, none of which are affected. Crawlers do not refresh scoreboards faster than humans do.

### Trade-off summary

We are trading "first-paint live-tile freshness for hydrated clients" (a one-second window before WebSocket overrides anything) for "predictable, cheap, fan-out-free Home rendering." The user-visible loss is invisible to JavaScript clients (the WebSocket subsumes the SSR snapshot before they perceive it) and acceptable for non-JavaScript clients (crawlers and similar do not need real-time scores).

## Alternatives considered

### A. Keep the SSR-side DO fan-out

Rejected. The fan-out exists to deliver freshness that the WebSocket already delivers more accurately and more cheaply for the only audience that perceives it.

### B. Stage live-tile values into Turso on a low cadence (e.g. every 30 seconds per MatchDO)

Rejected. Re-introduces per-event-ish Turso writes that ADR 0002 explicitly avoids. Multiplies Turso write traffic by the number of live matches. Adds a new write path with its own consistency considerations. Does not improve over the WebSocket path for hydrated clients.

### C. Aggregator DO ("TodayDO") that holds a compact live-state index, written by every MatchDO and read once by Home

Rejected as premature. Adds a new component, a new write path on every MatchDO event, a singleton-ish DO with thundering writes during goal-heavy windows, and a single point of failure for Home rendering. Reconsiderable if a future product surface needs server-rendered live aggregates (e.g. a "top scorers across all leagues today" widget).

### D. Refresh a snapshot blob in KV / R2 on a cron and have Home read that

Rejected. Adds eventual consistency lag worse than TTL, requires a new writer, and gains nothing over reading Turso directly.

## Follow-ups

- Amend the per-route data-source tables in the top-level README and `apps/flashscore/README.md` to reflect this ADR.
- Confirm the Turso `matches` schema includes all fields a live tile needs (teams, score, minute, status). Today's schema covers this.
- If a future product surface needs server-rendered live aggregates, revisit alternative (C).
