# ADR 0003: Drop the `day:<YYYY-MM-DD>` cache tag on Home and Calendar

- **Status:** Accepted
- **Date:** 2026-05-15
- **Amends:** the cache-tag strategy described in the top-level README and `apps/flashscore/README.md`.

## Context

The original cache plan tagged SSR HTML with two kinds of tag:

- `match:<id>` — invalidated when one match's state changes.
- `day:<YYYY-MM-DD>` — invalidated when *any* match on that day changes state.

The `day:<today>` tag is shared by every live match on the current day. The MatchDO purges both tags on every `applyUpdate`. With many concurrent live matches on a busy weekend (~50 in a peak afternoon, with an event roughly every two minutes per match), this produces ~25 purges of `day:<today>` per minute, globally.

The consequence is that the Home page's effective cache TTL collapses to a few seconds — *regardless* of the `Cache-Control` header. Every effective miss re-renders Home, which fans out a parallel RPC to every live match's MatchDO to read current state for the tiles. The result:

- The tag designed to keep Home "fresh" actually thrashes its cache.
- MatchDO hibernation savings on the WebSocket fan-out path are partially negated, because the same DOs are being woken continuously by SSR pressure instead.
- The work the `day:<today>` tag protects against (a goal scored in a parallel match showing as stale on Home) is **already corrected** by the live tile WebSocket on the client side within milliseconds of the event.

In short: the `day:` tag is doing the same job as the WebSocket fan-out, but more expensively, and the two paths fight.

## Decision

Drop the `day:<YYYY-MM-DD>` cache tag entirely from Home (`/`) and Calendar (`/calendar/:date`) cached responses.

- **Home and Calendar** are cached with a short TTL only (target: ~10 seconds for today, longer for past/future days where staleness is bounded by other rules). No `Cache-Tag` header.
- **Match-detail pages** (`/match/:matchId`) continue to use the `match:<id>` tag. The incident list and current score on this page need precise invalidation that a TTL alone cannot provide acceptably.
- **Live tile updates** on Home and Calendar are the WebSocket's responsibility, not the cache's. After hydration, the client opens one WebSocket per live tile and receives state updates directly from the relevant MatchDO. The SSR HTML carries a coherent snapshot at request time and the WebSocket takes over within a beat of hydration.

The MatchDO continues to purge `match:<id>` on every state change but no longer purges any `day:` tag.

## Consequences

### Positive

- **Home cache actually caches.** A 10-second TTL is now a real 10-second TTL, not 2 seconds of cross-match contention. PoP-level cache hit rate goes up substantially.
- **MatchDO hibernation pays off.** A live match's MatchDO is woken by ingestion events and by client WebSocket attachments. It is no longer woken every few seconds by anonymous SSR cache misses for Home.
- **Bounded SSR cost on cache miss.** A Home cache miss still fans out RPC to every live match on the day to populate tiles, but this now happens at most once per ~10 seconds per Cloudflare PoP, not on every event.
- **No cross-match cache coupling.** A goal in match A no longer invalidates the cached representation of match B's tile.
- **Removes the README's "cache purge throughput" open question** as a v1 concern.

### Negative

- **First-paint freshness window is bounded by TTL, not by event arrival.** A user who lands on Home in the seconds after a goal but before the TTL expires sees the pre-goal score in the SSR HTML. The WebSocket corrects this within ~1 second of hydration. For users without JavaScript, the visible delay is up to one TTL.
- **TTL becomes a tuning knob.** A future product decision ("Home must reflect goals in under 5 seconds on first paint without JS") would force this ADR to be revisited.
- **The README's per-page cache table is wrong as written** and must be amended to reflect this ADR.

### Trade-off summary

We are trading hard, event-driven freshness on Home and Calendar (which we were paying for twice — once via cache purge, once via WebSocket fan-out) for cheap, predictable, TTL-bounded freshness on the SSR layer and full event-driven freshness on the client layer. The user-visible result is better in the common case (cached page loads fast, WebSocket updates instantly) and only worse in a narrow degenerate case (no-JS user in the seconds after a goal).

## Alternatives considered

### A. Per-DO purge coalescing within a window

A 500ms coalesce on `applyUpdate` would reduce the number of purges from a single match firing rapid events. It does not help here: contention on `day:<today>` is *between* MatchDOs, not within one. Each MatchDO can independently fire one purge in the same coalesce window.

### B. Per-league day tag (`day-league:<date>:<league_id>`)

Narrows the blast radius — a goal in the Premier League only invalidates Premier League day pages. Useful for a future "single-league today" view. Does not help Home, which spans all leagues by definition. Filed for later.

### C. Drop the edge cache entirely on day-scoped pages

Worst answer for cost and latency. Defeats the purpose of having an edge cache and pushes the load entirely onto MatchDO and Turso reads.

## Follow-ups

- Amend the top-level README's per-route cache table and the equivalent table in `apps/flashscore/README.md`.
- Confirm the chosen TTL value once we have traffic-shape data. The 10-second figure is a deliberate guess, not a measurement.
- Revisit if the no-JS first-paint freshness ever becomes a product requirement.
