# ADR 0006: Finished-match handoff — ordering, tombstone, and WebSocket upgrade rejection

- **Status:** Accepted — finish-sequence ordering amended by [ADR 0009](./0009-coalescing-purge-coordinator.md)
- **Date:** 2026-05-15
- **Amends:** `packages/durable-objects/README.md` (the "Match end" / flush section), the top-level README ("Live state" and "Match lifecycle" sections), `apps/flashscore/README.md` (the "Match detail" page section and the reconnect behaviour described in "Hydration Flow").

> **Amended by [ADR 0009](./0009-coalescing-purge-coordinator.md) (2026-06-02).** The purge step no longer gates the WebSocket close. The `match:<id>` purge is issued best-effort through the purge coordinator, so the finish ordering relaxes from **commit → purge → close** to **commit → close**. Correctness now rests on the `/match/:id` short-TTL self-heal (~3s), not on the purge landing before the close. Everything else here — the commit-before-close guarantee, the tombstone, and the `410 Gone` upgrade rejection — still stands. The body below is retained as the original decision record.

## Context

The `LIVE → FINISHED` transition inside a `MatchDurableObject` is a sequence of four observable side effects, not a single atomic step:

1. The DO sets in-memory `status = FINISHED` on receipt of the final-whistle event.
2. The DO writes Turso — the status flip on `matches` and the bulk `INSERT` into `match_events`.
3. The DO purges the `match:<id>` cache tag.
4. The DO closes every attached WebSocket.

Any ordering of these steps creates an observable window in which some part of the system disagrees with another. The README as written did not specify the ordering, nor what the DO does for a client that reconnects after the match has finished, nor how long any post-finish state is retained.

The races and their consequences:

- **Turso commit lagging the in-memory flip.** SSR requests to `/match/:matchId` during this window read `LIVE` from Turso while the DO already holds `FINISHED`. If the client then opens a WebSocket, the DO immediately sends a `FINISHED` snapshot and the page corrects on hydration. A non-JavaScript client sees the stale `LIVE` until Turso commits and the cache miss re-renders. Bounded by Turso commit latency plus retry alarm budget.
- **Cache purge lagging the Turso commit.** Turso has `FINISHED` but edge HTML cached under `match:<id>` still says `LIVE`. The reader sees stale HTML until the purge propagates across PoPs. Inverting the order (purge first) is worse: the next cache miss renders Turso's still-`LIVE` row and re-caches stale HTML, locking in the stale state for a full TTL.
- **WebSocket close lagging the cache purge.** A client whose tab is reconnecting during the finish sequence could race the purge: it fetches the page, gets the cached `LIVE` HTML, attaches a WebSocket, and — depending on timing — either gets a `FINISHED` frame from a still-alive DO or no DO at all.
- **WebSocket attach after WSes have been closed.** A client reconnects after the DO has closed every socket. The DO may or may not still be in memory; if evicted, the next attach wakes it from `state.storage` where the full `MatchState` of a now-finished match is still sitting. Three options exist:
  - (a) Refuse the upgrade with `410 Gone`.
  - (b) Accept the upgrade, send the final `FINISHED` snapshot, close immediately.
  - (c) Accept and keep the socket hibernated indefinitely.
- **Post-eviction DO storage.** After the retention window (~14 days, matching the calendar window), `state.storage` is reclaimed. A reconnect attempt at this point hits a fresh DO with no `MatchState`. Without a tombstone, this is ambiguous: it looks like "match has not started yet" and an opportunistic `applyUpdate` from a misbehaving connector could be interpreted as a first-event-of-lifetime.

## Decision

The `MatchDurableObject` finish sequence is ordered as **commit → close**; the `match:<id>` cache purge is issued best-effort through the purge coordinator and no longer gates the close ([ADR 0009](./0009-coalescing-purge-coordinator.md)). A tombstone is retained for the retention window, and post-finish WebSocket upgrades are refused with `410 Gone`.

### Ordering

On receipt of an event with terminal status:

1. Set in-memory `status = FINISHED`.
2. `await` the Turso transaction (status flip + event log flush). If it fails, schedule a retry via `state.storage.setAlarm()` and **do not** proceed to steps 3–5 on this attempt.
3. `` ctx.waitUntil(env.PURGE_DO.get(env.PURGE_DO.idFromName("purge:global")).markDirty(`match:${matchId}`)) `` — best-effort; does **not** block step 4 or 5 ([ADR 0009](./0009-coalescing-purge-coordinator.md)).
4. Iterate every hibernated WebSocket and call `ws.close(1000, 'finished')`.
5. Drop the in-memory `MatchState` reference and write a tombstone to `state.storage`:

   ```ts
   await state.storage.put('__tombstone', { status: 'FINISHED', flushed_at_ms: Date.now() });
   await state.storage.delete('__match_state'); // event log etc.
   ```

The tombstone is retained for the retention window (calendar window: 14 days from `flushed_at_ms`). A retention sweep (existing `@flash/ingestion` purge cron) deletes tombstones whose `flushed_at_ms` falls outside the window.

### WebSocket upgrade handling

The DO's `fetch` handler, on an upgrade request:

```ts
if (await state.storage.get('__tombstone')) {
  return new Response('Match has finished', { status: 410 });
}
```

This is checked before any `acceptWebSocket()` call. Clients receiving `410 Gone` should stop reconnect attempts for that `match_id` and surface a "match is over" state. The match-detail page reads finished-match data from Turso (it already does today).

### `applyUpdate` after tombstone

An `applyUpdate` RPC that lands after the tombstone exists is rejected:

```ts
if (await state.storage.get('__tombstone')) {
  return { accepted: false };
}
```

This is defence in depth — the connector should not be sending events for a match it has marked finished — but it closes a class of replay and misordering bugs cheaply.

## Consequences

### Positive

- **Single ordering rule that everyone can reason about:** commit → purge → close. No subtle "did the cache see the new row" questions.
- **No write-then-purge inversion bug.** Stale HTML cannot be re-cached after the commit lands, because the commit always lands first.
- **Reconnecting clients get an honest answer.** A `410 Gone` is unambiguous: the match is over, stop trying. No quiet hibernation of dead sockets that will never deliver another frame.
- **Tombstone is bounded.** Retention-window TTL, swept by an existing cron. No new infrastructure.
- **Idempotency for late `applyUpdate`.** A connector glitch that resends a post-final-whistle event is harmlessly dropped.
- **In-memory state freed at finish.** A long match with hundreds of events no longer occupies memory after the whistle; only the small tombstone remains.

### Negative

- **Brief Turso-lag window (~seconds) where SSR sees `LIVE` while DO holds `FINISHED`** is still observable to non-JavaScript clients. We accept this; it is bounded by Turso commit latency and corrects on the next cache miss.
- **Brief purge-propagation window** where stale `LIVE` HTML survives at some PoPs is still observable. Bounded by Cloudflare's global tag-purge propagation (~seconds). Same correction story.
- **The tombstone is one more piece of DO storage shape** that future readers have to know about. Documented in the DO README and in this ADR.
- **The retention cron now has a tombstone-sweep responsibility** as well as its existing `match_events` retention work.

### Trade-off summary

We are trading "no observable inconsistency window at all" (which would require atomic cross-system commits we do not have) for a clearly defined, narrowly bounded, monotonically correcting handoff. The cost is two windows of seconds where stale `LIVE` may show; the benefit is a finish sequence with a single source of truth for ordering and a tombstone that closes off ambiguous post-finish behaviour.

## Alternatives considered

### A. Refuse upgrade with `410 Gone` after finish (chosen)

Selected. Honest wire signal. The client already received the `FINISHED` frame in the closing exchange of its prior socket; a reconnect after that is a stale client, not a starved one.

### B. Accept upgrade, send `FINISHED` snapshot, close immediately

Rejected. Costs a full WebSocket handshake plus DO wake to deliver information the client either already has or can read from the match-detail page. Encourages clients to keep retrying instead of giving up.

### C. Accept upgrade and hold the socket hibernated indefinitely

Rejected. Hibernated WebSockets are free in compute terms but not free in semantic terms — a socket attached to a finished match implies further frames are possible, which is false. Also leaks attachment slots for matches that will never produce another event.

### D. Inverse ordering (purge → commit → close)

Rejected. The next cache miss after the purge re-renders Turso's still-`LIVE` row and re-caches stale HTML, extending the stale window to a full TTL instead of bounded by Turso commit latency.

### E. No tombstone; rely on the absence of state to mean "never started or already gone"

Rejected. Ambiguous between "match hasn't begun yet" and "match is over." A misbehaving or replayed connector event would be treated as first-event-of-lifetime and reanimate a finished match.

## Follow-ups

- Specify the exact SQL form of the Turso transaction in the MatchDO implementation pass (status flip + event log insert as a single transaction so partial commit cannot occur).
- Extend the retention purge cron in `@flash/ingestion` to sweep tombstones whose `flushed_at_ms` falls outside the calendar window.
- Amend `packages/durable-objects/README.md` to document the tombstone, the `410 Gone` upgrade rejection, and the commit → purge → close ordering. Batch with the README sweep pending from ADRs 0002, 0003, 0004, 0005.
- Decide what UI affordance the web app surfaces when a tile receives `1000 finished` on its WebSocket (probably: render final score in a `FINISHED` style, stop reconnecting). Not in scope for this ADR.
