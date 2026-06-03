# ADR 0008: Day Durable Object read-model + cached poll for Home/Calendar; retire per-tile WebSocket fan-out

- **Status:** Accepted
- **Date:** 2026-06-01
- **Supersedes:** [ADR 0004](./0004-home-ssr-reads-turso-only.md) (Home/Calendar SSR no longer read Turso only; they read a live aggregate, and live-tile freshness is no longer delivered by per-tile WebSockets).
- **Amends:** the top-level README (tech-stack table, system diagram, "SSR + hydration" section, Key Architectural Patterns #6 and #7), `apps/flashscore/README.md` (client-state, bindings, per-route data-source table, SSR/hydration/polling flows), `packages/durable-objects/README.md` (adds `DayDurableObject`; `MatchDO` now feeds it), `packages/ingestion/README.md` (fixture sync resolves and stores the provider day), `packages/schema/README.md` (adds the tile shape), and `CONTEXT.md` (new terms; the `Live tile` entry).

## Context

Under ADR 0004, Home (`/`) and Calendar (`/calendar/:date`) rendered from Turso only, and **live-tile freshness was delivered after hydration by opening one WebSocket per live tile** to each match's `MatchDurableObject`. On a busy Saturday (~50 simultaneous live matches) that is ~50 WebSockets from every browser sitting on Home.

Grilling that fan-out surfaced the real hole:

- **Every popular `MatchDO` must hold a connection from every Home viewer on Earth**, on top of every match-page viewer. Home turns each `MatchDO` into a global fan-out concentrator. A single hot match (a Clásico) is already a single-threaded broadcast bottleneck; Home multiplies the connection count feeding it.
- **~50 parallel WebSocket handshakes per Home load** — connection setup cost paid 50× on the most-visited page.
- **No aggregate read exists for SSR**, so first paint stays stale — the very negative ADR 0004 accepted.

The no-free-lunch framing: either the client connects to N match sources (N connections, no aggregate) or the platform builds the aggregate once. ADR 0004 alternative C ("TodayDO") proposed the aggregate and rejected it as *premature and redundant* — redundant precisely because the per-tile WebSocket already delivered freshness. Removing that WebSocket removes the redundancy, so the aggregate now earns its place.

Product accepted a **~2–3 s grid freshness** (TTL-bounded) in exchange for dropping the persistent per-tile connections. That decision is what makes a **pulled** aggregate viable instead of a pushed one.

## Decision

Home and Calendar get live freshness from a **single short-TTL cached poll of a per-day aggregate**, not from per-tile WebSockets. Introduce a read-model Durable Object to serve that aggregate.

### `DayDurableObject` (DayDO) — a read-model, not a fan-out tier

- **One instance per provider-day**, addressed by `idFromName("day:<providerDate>")`.
- Holds a `matchId → MatchTile` map in `state.storage`, where a tile is the compact scoreboard cell — `{ matchId, homeScore, awayScore, minute, status }`. **No event log.**
- RPC surface:

  ```ts
  class DayDurableObject {
    updateTile(matchId: string, tile: MatchTile): Promise<void>; // from MatchDO
    getDay(): Promise<MatchTile[]>;                              // from web SSR + poll endpoint
  }
  ```

- **No WebSockets, no broadcast, no client connections, no sharding.** It receives tiny writes and answers one read. Reads sit behind the edge cache, so DayDO's read load is ≈ one `getDay()` per PoP per TTL **regardless of viewer count** — the CDN, not DayDO, absorbs viewer fan-out.

### Feed path — `MatchDO` owns the write

On each **accepted** `applyUpdate`, the `MatchDO` fires `ctx.waitUntil(env.DAY_DO.get(day).updateTile(matchId, tile))` after it has merged and persisted its own state. On `LIVE → FINISHED` it writes one final tile with `status: FINISHED` and the terminal score. This extends ADR 0002's "MatchDO is the sole live-match writer" to the aggregate: the `MatchDO` holds the authoritative post-merge tile; edge ingress (which sees only the raw update) does not. The feed is off the hot path (`waitUntil`) and the payload is a single tile, not the event log.

### Provider-day bucketing

A match's canonical day is the **provider's day bucket** — the `dayIndex` Flashscore's fixtures feed already assigns it. The fixture-sync cron resolves that to a date and stores it on the `matches` row; the `MatchDO` reads it to address the right DayDO. One canonical calendar, no per-user timezone logic, no midnight-rollover ambiguity to invent. A viewer in Tokyo sees the provider's day boundary — acceptable for fixtures published against the provider calendar.

### Read path

- **Poll:** the `@flash/web` Worker exposes `GET /api/day/:date/scores` → `DAY_DO.get(day).getDay()` → JSON array of live/terminal tiles. `Cache-Control` short TTL (~2–3 s), **no `Cache-Tag`** (ADR 0003 still holds — TTL-only, no day purge). The client polls it on Home/Calendar and merges tiles by `matchId` (including matches that went live after first paint).
- **SSR:** Home/Calendar read the fixture list from Turso (names, kickoff times, scheduled/finished status) **and** `DayDO.getDay()` (live score overlay), merged. First paint is now event-fresh, closing ADR 0004's stale-first-paint negative.

### `/match/:matchId` is unchanged

Match detail keeps its single per-match WebSocket and `getState()` RPC. This ADR only changes the **day-scoped** pages.

## Consequences

### Positive

- **Home holds zero persistent connections** — a periodic cached fetch replaces ~50 WebSockets per browser.
- **`MatchDO`s stop holding Home viewers' connections.** Each `MatchDO` now serves only its match-page WebSockets and ingestion. Home is no longer a fan-out multiplier on every `MatchDO`.
- **The edge cache is the scaling shield.** A million Home viewers polling a 2–3 s-TTL endpoint is a million *cached* responses served at the edge; DayDO barely moves. Viewer growth does not touch the DO tier.
- **Fresh first paint** on day-scoped pages (SSR reads DayDO), fixing ADR 0004's accepted staleness.
- **DayDO needs no sharding for v1.** Because it holds no connections and broadcasts nothing, the only load it takes is the cheap write fan-in and the cache-shielded reads.

### Negative

- **A new component and a new write path.** Each accepted event costs one extra tiny RPC (`MatchDO → DayDO`). Write-amplified, but the payload is a single tile (no event log) and it runs under `waitUntil`, off the hot path.
- **Grid freshness is TTL-bounded (~2–3 s), not sub-second.** A goal lands on the match page (WebSocket) up to a few seconds before its Home tile (poll). Product accepted this.
- **DayDO is a per-day write fan-in point.** At v1 scale (total events across ~50 live matches) a single instance is comfortable. If write rate ever saturates one DO, shard by static buckets and fan each tile in to its bucket — **deferred, deliberately not built for v1.**
- **Provider-day boundary, not per-user.** "Today" follows the provider calendar globally. Accepted for v1; per-user localization is a v2 concern that would multiply cache keys.
- **ADR 0004's "SSR reads Turso only" is no longer true** and is superseded.

### Trade-off summary

We trade sub-second grid freshness and "no new component" for: zero persistent connections on the most-visited page, removal of Home as a per-`MatchDO` fan-out multiplier, the edge cache as the scaling shield, and a fresh first paint — at the cost of one tiny write per event and ~2–3 s grid lag. The pushed-WebSocket variant (sub-second grid) remains an **additive** upgrade if ever justified.

## Alternatives considered

### A. Keep per-tile WebSocket fan-out (the ADR 0004 hydration model)

Rejected — this is the hole the ADR closes. 50 connections per Home load and every `MatchDO` holding every Home viewer globally.

### B. Pushed DayDO over WebSocket (sub-second grid)

Considered and chosen against for v1. The client would hold one WebSocket to DayDO and DayDO would broadcast coalesced diffs. It buys sub-second grid freshness but re-introduces a **stateful, connection-holding, eventually-sharded, always-on** fan-out tier (a busy day's DayDO is never idle, so hibernation savings evaporate exactly at peak), and it forfeits the edge cache as the scaling shield. Product judged ~2–3 s grid lag acceptable, so the pushed tier is not worth its operational weight in v1. The DayDO read-model is designed so a broadcast path can be **added** later without a rewrite.

### C. Fan-out-on-miss (no DayDO; poll assembles the scoreboard from live MatchDOs)

Rejected. Avoids a new component but every cache miss (≈1 per PoP per TTL) wakes **all** live `MatchDO`s to read state — thousands of DO wakes/sec that defeat hibernation exactly while matches are live, add tail latency to the poll, and leave SSR stale (or force SSR to fan out too).

### D. Stage live tiles into Turso on a low cadence

Rejected for the same reason ADR 0004 alt B was: re-introduces the per-event-ish Turso writes ADR 0002 exists to avoid.

## Follow-ups

- **`matches` schema:** add the resolved provider-day column; the fixture-sync cron populates it. Confirm the feed exposes a stable enough day assignment.
- **DayDO retention/eviction:** sweep finished days with the existing calendar-window retention; a DayDO for an old date should not linger.
- **`getDay()` semantics for finished matches:** keep the terminal tile for the rest of the provider-day (so the grid shows final scores) vs. drop it. Leaning: keep until the day rolls out of the window.
- **Newly-live match mid-session:** the client poll must add tiles for matches that were `SCHEDULED` at first paint and went `LIVE` later (merge by `matchId`); the SSR fixture list already carries the row, the poll supplies the live overlay.
- **Pushed-WebSocket upgrade (alt B):** reconsider only if analytics show grid lag measurably costs engagement.
