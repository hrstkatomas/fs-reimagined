# ADR 0002: MatchDO owns all live-match Turso transitions and cache purges

- **Status:** Accepted
- **Date:** 2026-05-15
- **Supersedes (partially):** the rule in the top-level README that "live matches are not written to Turso"

## Context

The original README forbade any Turso writes while a match is live: the `MatchDurableObject` (MatchDO) was the only authoritative store, Turso received the match only on the post-match flush. This avoided per-event Turso writes, which would have been an unbounded write multiplier and an obvious cost trap.

Grilling the SSR path exposed a hole. The fixture cron writes `matches.status = SCHEDULED` ahead of kickoff and runs at most every six hours. There is no other path that flips a row to `LIVE`. Result: between kickoff and the next cron pass, Home and Calendar SSR — both of which read `matches` from Turso — see `SCHEDULED, 0–0` for a match that is already in progress, and there is no signal in the SSR path that the corresponding MatchDO is now hot. Up to six hours of "scheduled" rendering for a match that has been live for most of that window. This is unacceptable for v1.

Two reasonable owners for the `SCHEDULED → LIVE` transition exist:

1. **The edge ingress** writes Turso first, then RPCs the MatchDO, then the MatchDO purges cache tags. The edge ingress becomes the sequencing point.
2. **The MatchDO** writes Turso (status flip) as part of `applyUpdate` on the first event of its lifetime, and also purges cache as it does for every event today.

Option 1 spreads write authority across two callers and introduces a write-then-purge race: the cache purge can land before the Turso commit, causing the next cache miss to re-render `SCHEDULED` and re-cache the stale HTML for the duration of the next purge gap.

Option 2 keeps a single owner. The MatchDO already has the `DB` binding (for the post-match flush) and already issues cache purges on every `applyUpdate`. Both writes (status flip on the first event, full flush on `FINISHED`) and both purges (per-event during the match, trailing purge after the flush) live in the same object.

## Decision

The `MatchDurableObject` is the **sole owner** of every Turso write and every cache purge that happens during a match's live lifetime, end to end:

- **`SCHEDULED → LIVE`** transition: written by MatchDO on the first `applyUpdate` of its lifetime, detected by "no prior `MatchState` exists in `state.storage`."
- **Per-event mid-match Turso writes:** still forbidden. The MatchDO holds events in its own storage and broadcasts to WebSockets only.
- **`LIVE → FINISHED`** transition + full event log flush: written by MatchDO as today.
- **Cache-tag purges** (per match) on every `applyUpdate`: issued by MatchDO as today.

The edge ingress reverts to a thin forwarder: HMAC verify, decode envelope, call `MATCH_DO.get(matchId).applyUpdate(bytes, providerEventId)`. It performs no Turso writes and no cache purges of its own.

The rule from the top-level README is restated as: **"No per-event mid-match Turso writes."** Bounded once-per-match status transitions are explicitly allowed.

## Consequences

### Positive

- **Single owner of live-match write authority.** All "things that change Turso for a match in progress" live in one class. Easier to reason about, easier to test, easier to instrument.
- **No write-vs-purge race.** Because the same object issues both the Turso write and the cache purge, ordering is locally controlled — Turso commit happens before `ctx.waitUntil(purge)` is queued.
- **Edge ingress stays trivially auditable.** A public internet endpoint with a single responsibility (verify and forward) is much easier to harden than one that also speaks to Turso.
- **No new bindings.** MatchDO already has both `DB` and `CACHE_PURGE_TOKEN`.

### Negative

- **The top-level README's blanket rule is now an oversimplification.** Anyone reading "no live writes to Turso" without reading this ADR will be surprised. The README must reference this ADR or be amended.
- **"First event of MatchDO lifetime" needs a precise definition.** If a MatchDO is evicted and re-instantiated mid-match (which the design explicitly tolerates), `state.storage` still contains a `MatchState` — so the "first event" check still returns false correctly. But this depends on `state.storage` being checked, not a transient in-memory flag.
- **The status flip is best-effort with respect to retries.** If the Turso `UPDATE` fails, the MatchDO must not block `applyUpdate` on it. A failed flip retries on the next event automatically because the idempotent `WHERE status='SCHEDULED'` clause leaves the door open until success.

### Trade-off summary

We are trading absolute purity ("MatchDO touches no Turso row until the match ends") for centralized authority and ordering correctness. The relaxation is bounded — one extra write per match lifetime — and is paid for in clearer ownership semantics.

## Alternatives considered

### A. Edge ingress writes Turso, MatchDO purges cache

Rejected. Splits write authority and creates a write-then-purge race that can re-cache stale `SCHEDULED` HTML for a full cache window.

### B. SSR distrusts Turso status for any match near kickoff, always probes MatchDO

Rejected as primary mechanism (cost). Reasonable as defense-in-depth for a narrow `[start_time − 15min, start_time + 5min]` window. May be added later without conflicting with this ADR.

### C. Run the fixture cron every 1–5 minutes

Rejected. Multiplies Flashscore polling load by an order of magnitude, still leaves a multi-minute window of staleness, and is the worst-of-both-worlds answer — neither push-fresh nor cheap.

## Follow-ups

- Update the top-level README to reference this ADR alongside the "no live writes to Turso" line.
- Specify the idempotent SQL form for the status flip in the MatchDO implementation pass.
- Decide whether `[start_time − 15min, start_time + 5min]` SSR defense-in-depth is worth adding before launch or deferred.
