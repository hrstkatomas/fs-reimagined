# Coalescing Purge Coordinator — Documentation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Specify the coalescing purge coordinator fully in the architecture documentation, matching the repo's current doc-first phase — no runtime code.

**Architecture:** A singleton `PurgeCoordinatorDurableObject` batches `match:<id>` cache-tag purges into rate-respecting Cloudflare purge-by-tag calls; purge is best-effort over the match route's short-TTL floor. This plan writes that decision into a new ADR 0009, records the finish-sequence relaxation on ADR 0006 via a status banner (the repo keeps ADR bodies as decision history — see the superseded-banner precedent in ADR 0004), and propagates the change to the `@flash/durable-objects` README, the root README, `CONTEXT.md`, and the `@flash/web` README.

**Tech Stack:** Markdown only. Source spec: `docs/superpowers/specs/2026-06-02-coalescing-purge-design.md`. ADR style follows `docs/adr/0006-finished-match-handoff.md`; the amendment style (status note + banner, body retained as history) follows `docs/adr/0004-home-ssr-reads-turso-only.md`.

**Branch:** `design/coalescing-purge` (already checked out; the spec commit lives here).

**Anchors are verified.** Every `old` string below was confirmed verbatim against the committed files on 2026-06-02 (the READMEs are committed — the floor is preserved). Exact-match edits: paste the `old` string exactly. If one fails to match, the file drifted after this plan was written — STOP and re-grep the quoted phrase rather than forcing the edit.

**Verification note:** "Tests" for a docs change are consistency checks — every ADR reference resolves, cross-links are bidirectional, terminology matches across files. Each task ends with a `grep` check and a commit. **Stage only the file(s) each task names; never `git add -A` or `git add .`** — the working tree carries the user's separate in-progress edits.

---

### Task 1: Create ADR 0009

**Files:**
- Create: `docs/adr/0009-coalescing-purge-coordinator.md`

- [ ] **Step 1: Write the ADR file**

Create `docs/adr/0009-coalescing-purge-coordinator.md` with exactly this content:

```markdown
# ADR 0009: Coalescing purge coordinator — cache purges are best-effort over a TTL floor

- **Status:** Accepted
- **Date:** 2026-06-02
- **Amends:** `docs/adr/0006-finished-match-handoff.md` (finish-sequence ordering relaxes from `commit → purge → close` to `commit → close`), `packages/durable-objects/README.md` (MatchDO `applyUpdate` hot path and finish sequence; adds the `PurgeCoordinatorDurableObject` section and the `PURGE_DO` binding), the top-level `README.md` (tech-stack table, system diagram, Live-state section, Key Architectural Patterns #5 and #6, package map), `CONTEXT.md` (new terms; the `Match Durable Object` entry).

## Context

`MatchDurableObject` purges the `match:<id>` cache tag on every accepted `applyUpdate`, issuing one Cloudflare purge-by-tag API call per event. Since 2025-04-01 purge-by-tag is available on all Cloudflare plans, but it is rate-limited by an **account-wide token bucket shared across all zones on the plan tier**:

| Plan | Bucket (burst) | Refill | Keys/request |
| --- | --- | --- | --- |
| Free | 25 | 5 / min | 100 |
| Pro | 25 | 5 / sec | 100 |
| Business | 50 | 10 / sec | 100 |
| Enterprise | 500 | 50 / sec | 100 |

We target the **Free** tier for now. One un-batched purge per event is non-viable at 5 requests/min: a handful of events drains the bucket, after which purges are rejected. The hot path needs to coalesce per-event purges into batched, rate-respecting API calls, while keeping higher tiers reachable through configuration alone.

## Decision

Introduce a singleton **`PurgeCoordinatorDurableObject`** in `@flash/durable-objects`, addressed `idFromName("purge:global")`. It is a domain-agnostic infrastructure write-sink: callers `markDirty(tag)` an opaque cache tag; the coordinator deduplicates tags into a pending set and flushes them in batches to the Cloudflare purge-by-tag API on a short alarm loop, throttled by a self-tracked model of the account purge bucket.

**Purge is best-effort acceleration over a TTL floor.** The `/match/:id` route is short-TTL cached (~2–3s) while a match is `LIVE`; that TTL is the correctness backstop. A purge that lands early refreshes the edge copy before its TTL would; a purge that is delayed or dropped costs at most one extra TTL of staleness. Purge is never required for correctness — which is precisely what makes a 5-requests-per-minute budget acceptable.

Mechanics (full detail in `packages/durable-objects/README.md`):

- State: an ordered `Set<string>` `pending` (deduped dirty tags, capped, oldest dropped on overflow → TTL backstops) and a `{ tokens, lastRefillMs }` local bucket model.
- `markDirty(tag)` adds to `pending` and arms a flush alarm if none is scheduled.
- The `alarm()` loop refills the bucket, flushes up to 100 oldest tags per available token as one purge call, and reschedules only while `pending` is non-empty — so an idle coordinator holds no alarm and scales to zero.
- On `429` it zeroes its local tokens and re-queues the batch (the live rejection resynchronises the model); on other errors it drops the batch (TTL backstops).
- All limits are environment variables (`PURGE_BUCKET_MAX`, `PURGE_REFILL_PER_SEC`, `PURGE_FLUSH_INTERVAL_MS`, `PURGE_MAX_PENDING`, `PURGE_TAGS_PER_REQUEST`), so a Free → Business move is two number changes, no code change.

Both the per-event live purge and the once-per-match `LIVE → FINISHED` purge route through the coordinator. Because the finish purge is now best-effort and no longer gates the WebSocket close, the ADR 0006 finish ordering relaxes from `commit → purge → close` to `commit → close`.

## Consequences

### Positive

- The Free purge budget becomes usable: many distinct matches collapse into one 100-tag purge call, and a re-dirtied match costs one purge regardless of event count.
- No 429s under normal operation — the coordinator self-throttles to its modeled bucket.
- Idle cost is zero: no pending tags means no alarm and the DO evicts.
- The paid-tier upgrade is configuration, not a rewrite.

### Negative

- A new singleton DO that every purge funnels through. At sparse v1 event rates its `markDirty` RPC load is trivial; if it ever saturates, shard by tag-hash (not built for v1).
- Cache freshness on `/match/:id` now leans on the short TTL rather than a guaranteed immediate purge — accepted explicitly by the best-effort contract.
- The coordinator's bucket is a *model* of Cloudflare's, so it can drift when other purges spend tokens; the `429` path is the resync mechanism.

### Trade-off summary

We trade "every score change purges immediately" for "every score change purges within one TTL, cheaply, on any plan." The cost is up to ~one TTL of extra edge staleness under budget pressure; the benefit is a purge path that works on Free and scales by config.

## Alternatives considered

### A. Singleton coordinator Durable Object (chosen)

Selected. The deduping `Set` *is* the coalescing; an alarm gives sub-TTL flush cadence; a local bucket avoids 429s. Consistent with the all-Durable-Object design; no new infrastructure primitive.

### B. Cloudflare Queues + batch consumer

Rejected. Queues guarantees delivery, so the consumer receives one message per event and must dedup anyway, and it must still track the purge bucket itself. It adds a primitive to do what a `Set` + alarm already do, and "guaranteed delivery" contradicts the best-effort contract.

### C. Cron-drained dirty list

Rejected. Workers cron granularity is one minute minimum — coarser than the ~2–3s TTL, so purge would lag the TTL instead of beating it.

### D. Status quo (per-event direct purge)

Rejected for Free. Viable only on Enterprise (50/s); on Free it is non-functional after the first 25 events.

## Follow-ups

- Implement `PurgeCoordinatorDurableObject` and its bindings when `@flash/durable-objects` is built; wire `MatchDO`'s purge call sites to `markDirty`. Design captured in `docs/superpowers/specs/2026-06-02-coalescing-purge-design.md`.
- Express the refill rate per-second in the implementation (`PURGE_REFILL_PER_SEC`, Free ≈ 0.0833) so sub-second paid-tier rates need no schema change.
- Revisit sharding only if the singleton's write rate saturates one instance.
```

- [ ] **Step 2: Verify the file and that both referenced files exist**

Run: `test -f docs/adr/0009-coalescing-purge-coordinator.md && test -f docs/adr/0006-finished-match-handoff.md && test -f docs/superpowers/specs/2026-06-02-coalescing-purge-design.md && grep -c "0006-finished-match-handoff.md\|2026-06-02-coalescing-purge-design.md" docs/adr/0009-coalescing-purge-coordinator.md`
Expected: a non-zero count prints (both references present, all three files exist).

- [ ] **Step 3: Commit**

```bash
git add docs/adr/0009-coalescing-purge-coordinator.md
git commit -m "Add ADR 0009: coalescing purge coordinator"
```

---

### Task 2: Record the ADR 0009 amendment on ADR 0006 (status banner; body retained as history)

**Files:**
- Modify: `docs/adr/0006-finished-match-handoff.md`

> **Why banner-not-rewrite.** The repo treats an ADR body as the decision *as it was made* — ADR 0004 was changed with only a status line + banner, body intact. ADR 0006 follows suit: update the **Status** line and the one **present-tense standing ruling** (the Decision sentence and its Ordering step), add a top banner explaining what ADR 0009 relaxed, and **leave the Consequences/Alternatives/Follow-ups as the historical record** — including the two retrospective `commit → purge → close` mentions in `### Positive` (line 78) and `## Follow-ups` (line 122), which describe the decision and its follow-up tasks *at May-2026 time* and must not be falsified. Task 7's sweep therefore excludes `docs/adr/`.

- [ ] **Step 1: Update the Status line**

Find (line 3):

```markdown
- **Status:** Accepted
```

Replace with:

```markdown
- **Status:** Accepted — finish-sequence ordering amended by [ADR 0009](./0009-coalescing-purge-coordinator.md)
```

- [ ] **Step 2: Insert the amendment banner immediately before `## Context`**

Find (lines 7–9 — the `## Context` heading and the first line of its body):

```markdown
## Context

The `LIVE → FINISHED` transition inside a `MatchDurableObject` is a sequence of four observable side effects, not a single atomic step:
```

Replace with:

```markdown
> **Amended by [ADR 0009](./0009-coalescing-purge-coordinator.md) (2026-06-02).** The purge step no longer gates the WebSocket close. The `match:<id>` purge is issued best-effort through the purge coordinator, so the finish ordering relaxes from **commit → purge → close** to **commit → close**. Correctness now rests on the `/match/:id` short-TTL self-heal (~3s), not on the purge landing before the close. Everything else here — the commit-before-close guarantee, the tombstone, and the `410 Gone` upgrade rejection — still stands. The body below is retained as the original decision record.

## Context

The `LIVE → FINISHED` transition inside a `MatchDurableObject` is a sequence of four observable side effects, not a single atomic step:
```

- [ ] **Step 3: Relax the present-tense Decision sentence**

Find (line 31):

```markdown
The `MatchDurableObject` finish sequence is ordered as **commit → purge → close**, a tombstone is retained for the retention window, and post-finish WebSocket upgrades are refused with `410 Gone`.
```

Replace with:

```markdown
The `MatchDurableObject` finish sequence is ordered as **commit → close**; the `match:<id>` cache purge is issued best-effort through the purge coordinator and no longer gates the close ([ADR 0009](./0009-coalescing-purge-coordinator.md)). A tombstone is retained for the retention window, and post-finish WebSocket upgrades are refused with `410 Gone`.
```

- [ ] **Step 4: Relax the Ordering step that gated on the purge**

Find (line 39):

```markdown
3. `ctx.waitUntil(purge(matchTag))` for the `match:<id>` cache tag.
```

Replace with:

```markdown
3. `` ctx.waitUntil(env.PURGE_DO.get(env.PURGE_DO.idFromName("purge:global")).markDirty(`match:${matchId}`)) `` — best-effort; does **not** block step 4 or 5 ([ADR 0009](./0009-coalescing-purge-coordinator.md)).
```

- [ ] **Step 5: Verify the banner, the relaxed ruling, and that history is preserved**

Run: `grep -n "Amended by \[ADR 0009\]\|ordered as \*\*commit → close\*\*\|markDirty" docs/adr/0006-finished-match-handoff.md`
Expected: the banner line, the relaxed Decision sentence, and the markDirty Ordering step print.
Run: `grep -cn "commit → purge → close" docs/adr/0006-finished-match-handoff.md`
Expected: `2` — the retained history in `### Positive` (line 78) and `## Follow-ups` (line 122). (If `0` or `1`, history was over-edited; restore those two lines.)

- [ ] **Step 6: Commit**

```bash
git add docs/adr/0006-finished-match-handoff.md
git commit -m "Record ADR 0009 amendment on ADR 0006 (finish ordering -> commit, close)"
```

---

### Task 3: Add PurgeCoordinator to the durable-objects README

**Files:**
- Modify: `packages/durable-objects/README.md`

- [ ] **Step 1: Add the third DO to the intro list**

Find (line 6):

```markdown
- **`DayDurableObject`** — the day scoreboard read-model. One instance per match day (`idFromName("day:<providerDate>")`); holds a compact tile per match and serves Home/Calendar ([ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)).
```

Replace with (append a third bullet):

```markdown
- **`DayDurableObject`** — the day scoreboard read-model. One instance per match day (`idFromName("day:<providerDate>")`); holds a compact tile per match and serves Home/Calendar ([ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)).
- **`PurgeCoordinatorDurableObject`** — the cache-purge write-sink. A singleton (`idFromName("purge:global")`) that batches `match:<id>` cache-tag purges into rate-respecting Cloudflare purge-by-tag calls. Best-effort over the match route's short-TTL floor ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)).
```

- [ ] **Step 2: Relax the MatchDO "publisher" identity bullet**

Find (line 18):

```markdown
- the **publisher** that purges Cloudflare edge cache when state changes,
```

Replace with:

```markdown
- the **publisher** that marks the match's cache tag dirty on the purge coordinator when state changes ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)),
```

- [ ] **Step 3: Move the purge token off MatchDO bindings**

Find (line 25):

```markdown
- `CACHE_PURGE_TOKEN` — Cloudflare API token used to purge cache by tag.
```

Replace with:

```markdown
- `PURGE_DO` — `DurableObjectNamespace` for `PurgeCoordinatorDurableObject`. MatchDO calls `markDirty("match:<id>")` instead of purging the Cloudflare API directly; the coordinator owns the API token and the rate budget ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)).
```

- [ ] **Step 4: Replace the `applyUpdate` hot-path purge step (step 7)**

Find (line 67):

```markdown
7. Fire off a Cloudflare cache-tag purge for `match:<matchId>`. No `day:<YYYY-MM-DD>` purge — Home and Calendar are TTL-cached only ([ADR 0003](../../docs/adr/0003-no-day-cache-tag-on-home-and-calendar.md)).
```

Replace with:

```markdown
7. Mark the match's cache tag dirty via the purge coordinator: `` env.PURGE_DO.get(env.PURGE_DO.idFromName("purge:global")).markDirty(`match:${matchId}`) ``. Best-effort and batched — the coordinator coalesces repeat events for the same match into one purge and respects the account purge-rate budget ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)). No `day:<YYYY-MM-DD>` purge — Home and Calendar are TTL-cached only ([ADR 0003](../../docs/adr/0003-no-day-cache-tag-on-home-and-calendar.md)).
```

- [ ] **Step 5: Update the `waitUntil` summary sentence**

Find (line 71, the first sentence only):

```markdown
The cache purge, the DayDO tile push, and the lifetime-first status flip on Turso (when applicable) are all issued via `ctx.waitUntil(...)` so none slows the hot path.
```

Replace that sentence with:

```markdown
The coordinator `markDirty` call, the DayDO tile push, and the lifetime-first status flip on Turso (when applicable) are all issued via `ctx.waitUntil(...)` so none slows the hot path.
```

(Leave the rest of the paragraph — the idempotent-flip and self-healing-tile sentences — unchanged.)

- [ ] **Step 6: Replace the finish-sequence purge step (step 3)**

Find (line 112):

```markdown
3. `ctx.waitUntil(purge('match:<matchId>'))`. No day tag is purged ([ADR 0003](../../docs/adr/0003-no-day-cache-tag-on-home-and-calendar.md)). Also push one final tile to the DayDO with `status: FINISHED` and the terminal score, so the day scoreboard shows the final result for the rest of the match day ([ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)).
```

Replace with:

```markdown
3. `` ctx.waitUntil(env.PURGE_DO.get(env.PURGE_DO.idFromName("purge:global")).markDirty(`match:${matchId}`)) `` — best-effort, does not gate the close ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md), amending [ADR 0006](../../docs/adr/0006-finished-match-handoff.md)). No day tag is purged ([ADR 0003](../../docs/adr/0003-no-day-cache-tag-on-home-and-calendar.md)). Also push one final tile to the DayDO with `status: FINISHED` and the terminal score, so the day scoreboard shows the final result for the rest of the match day ([ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)).
```

- [ ] **Step 7: Relax the finish-ordering promise sentence**

Find (line 116):

```markdown
The ordering — commit, then purge, then close — is the property the README is making a promise about. Inverting any of these creates an observable inconsistency window the rest of the platform is not designed to tolerate.
```

Replace with:

```markdown
The ordering — commit, then close — is the property the README is making a promise about; the purge is best-effort and no longer part of the ordered handoff ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)). Inverting commit and close still creates an observable inconsistency window the rest of the platform is not designed to tolerate.
```

- [ ] **Step 8: Add the `PurgeCoordinatorDurableObject` section before "What This Package Does Not Do"**

Find (line 159):

```markdown
## What This Package Does Not Do
```

Replace with (the whole new section, then the heading):

```markdown
## PurgeCoordinatorDurableObject

The cache-purge write-sink. **One singleton instance**, addressed `idFromName("purge:global")`. It exists because Cloudflare's purge-by-tag API is rate-limited by an account-wide token bucket (Free: 5 requests/min, 100 tags/request); one direct purge per match event is non-viable on Free. The coordinator coalesces per-event `match:<id>` purges into batched, rate-respecting calls ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)).

It is domain-agnostic: it batches opaque cache **tags**, knows nothing about matches, holds no WebSockets, reads no Turso, and broadcasts nothing. Its only outbound call is the Cloudflare purge-by-tag API.

**Contract:** purge is best-effort acceleration over a TTL floor. The `/match/:id` route is short-TTL cached while `LIVE`; that TTL is the correctness backstop. A delayed or dropped purge costs at most one extra TTL of staleness. Purge is never required for correctness.

### Bindings

- `state.storage` — embedded SQLite holding `pending` and `bucket` (below).
- `CACHE_PURGE_TOKEN` — Cloudflare API token used to purge cache by tag. Owned here, not by MatchDO.

### State

- `pending` — an ordered `Set<string>` of dirty tags. Dedup is automatic; insertion order lets the oldest drop first. Capped at `PURGE_MAX_PENDING` (default 500); beyond the cap the oldest tags fall off and rely on their TTL.
- `bucket` — `{ tokens: number, lastRefillMs: number }`, a local model of Cloudflare's account-wide purge token bucket, used to self-throttle so the coordinator never receives a `429` under normal operation.

### RPC Methods

```ts
class PurgeCoordinatorDurableObject {
  // Caller -> Coordinator. Mark a cache tag dirty. Fire-and-forget (waitUntil).
  // Deduped: marking the same tag N times before a flush costs one purge.
  markDirty(tag: string): Promise<void>;
}
```

`markDirty(tag)` adds the tag to `pending` (enforcing the cap) and, if no flush alarm is currently scheduled, arms one at `now + PURGE_FLUSH_INTERVAL_MS`.

### Flush loop (`alarm()`)

1. **Refill:** `tokens = min(PURGE_BUCKET_MAX, tokens + (now - lastRefillMs) / 1000 * PURGE_REFILL_PER_SEC)`; set `lastRefillMs = now`. Fractional tokens accumulate; a flush needs `tokens >= 1`.
2. **Flush while able:** while `tokens >= 1` and `pending` is non-empty, pop up to `PURGE_TAGS_PER_REQUEST` (100) oldest tags and issue one purge-by-tag call, `tokens -= 1`. Tags leave `pending` only on success.
3. **Reschedule:** if `pending` is non-empty, set the next alarm; if empty, set none — the DO evicts and scales to zero until the next `markDirty`.

On `429`, set `tokens = 0` and re-queue the popped batch to the front of `pending`; the live rejection resynchronises the local model. On other `5xx`/network errors, drop the batch (`console.error`) and rely on the TTL.

### Configuration

All tunables are environment variables — a Free → paid-tier move is a config change, not code:

| Var | Free default | Meaning |
| --- | --- | --- |
| `PURGE_BUCKET_MAX` | 25 | local bucket ceiling |
| `PURGE_REFILL_PER_SEC` | 0.0833 (≈ 5/min) | token refill rate, tokens/second |
| `PURGE_FLUSH_INTERVAL_MS` | 1000 | alarm cadence |
| `PURGE_MAX_PENDING` | 500 | pending-set cap before oldest drops |
| `PURGE_TAGS_PER_REQUEST` | 100 | Cloudflare hard max; do not exceed |

### Retention

None. The coordinator is a singleton and always relevant; it self-evicts when `pending` is empty. No retention sweep is needed.

### Observability

Per flush, emit one structured log so Free-budget saturation is visible in Workers Logs:

```ts
console.log(JSON.stringify({
  event: "purge_flush", flushed, dropped_overflow, bucket_tokens, purge_429,
}));
```

## What This Package Does Not Do
```

- [ ] **Step 9: Append the coordinator caveat to "What This Package Does Not Do"**

Find (line 164 — the last bullet of that section):

```markdown
- A `MatchDurableObject` does not coordinate across matches — each is isolated to one `match_id`. Cross-match aggregation is the `DayDurableObject`'s sole job, and even then only as a passive scoreboard, never as a controller of match state.
```

Replace with:

```markdown
- A `MatchDurableObject` does not coordinate across matches — each is isolated to one `match_id`. Cross-match aggregation is the `DayDurableObject`'s sole job, and even then only as a passive scoreboard, never as a controller of match state.
- The `PurgeCoordinatorDurableObject` does not render, authenticate, read Turso, or hold WebSockets. It batches opaque cache tags and calls the Cloudflare purge API — nothing else.
```

- [ ] **Step 10: Update Integration Points (MatchDO outbound + add coordinator)**

Find (lines 168–173 — the Inputs/Outbound blocks):

```markdown
- **Inputs:**
  - *MatchDO:* RPC from `@flash/ingestion`'s edge ingress (`applyUpdate`, optional `initialize`); RPC from `@flash/web` (`getState`, the `/match/:matchId` SSR path only); WebSocket upgrades and HTTP polls from clients via `@flash/web`.
  - *DayDO:* `updateTile` RPC from MatchDOs; `getDay` RPC from `@flash/web` (the day poll endpoint and Home/Calendar SSR — [ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)).
- **Outbound:**
  - *MatchDO:* Cloudflare Cache API tag purges (`match:<id>` only); Drizzle/Turso writes via `@flash/db` (status flip + post-match flush); `updateTile` RPC to `DayDO`.
  - *DayDO:* none — it is a leaf read-model.
  - Typed shapes via `@flash/schema` (`MatchState`, `MatchTile`).
```

Replace with:

```markdown
- **Inputs:**
  - *MatchDO:* RPC from `@flash/ingestion`'s edge ingress (`applyUpdate`, optional `initialize`); RPC from `@flash/web` (`getState`, the `/match/:matchId` SSR path only); WebSocket upgrades and HTTP polls from clients via `@flash/web`.
  - *DayDO:* `updateTile` RPC from MatchDOs; `getDay` RPC from `@flash/web` (the day poll endpoint and Home/Calendar SSR — [ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)).
  - *PurgeCoordinator:* `markDirty(tag)` RPC from MatchDOs (hot path and finish sequence — [ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)).
- **Outbound:**
  - *MatchDO:* `markDirty(match:<id>)` RPC to the `PurgeCoordinator` ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)); Drizzle/Turso writes via `@flash/db` (status flip + post-match flush); `updateTile` RPC to `DayDO`.
  - *DayDO:* none — it is a leaf read-model.
  - *PurgeCoordinator:* Cloudflare Cache API tag purges only.
  - Typed shapes via `@flash/schema` (`MatchState`, `MatchTile`).
```

- [ ] **Step 11: Verify references and that direct-purge wording is gone**

Run: `grep -n "PurgeCoordinatorDurableObject\|markDirty\|PURGE_DO" packages/durable-objects/README.md | head -20`
Expected: the new section heading, multiple `markDirty`/`PURGE_DO` call sites.
Run: `grep -n "purge('match\|cache-tag purge for\|purges Cloudflare edge cache\|commit, then purge, then close\|Cache API tag purges (\`match" packages/durable-objects/README.md`
Expected: no matches (exit status 1) — all direct-purge and old-ordering wording is gone.
Run: `grep -c "CACHE_PURGE_TOKEN" packages/durable-objects/README.md`
Expected: `1` (only inside the PurgeCoordinator `### Bindings` block).

- [ ] **Step 12: Commit**

```bash
git add packages/durable-objects/README.md
git commit -m "Document PurgeCoordinatorDurableObject in durable-objects README"
```

---

### Task 4: Update the root README

**Files:**
- Modify: `README.md`

- [ ] **Step 1: Update the Live-engine tech-stack row**

Find (line 25):

```markdown
| Live engine   | Durable Objects (DO)      | `MatchDO`: one per live match — canonical state, browser WebSockets, cache purges. `DayDO`: one per day — compact scoreboard read-model for Home/Calendar ([ADR 0008](./docs/adr/0008-day-do-read-model-and-cached-poll.md)). |
```

Replace with:

```markdown
| Live engine   | Durable Objects (DO)      | `MatchDO`: one per live match — canonical state, browser WebSockets, dirty-tag marking. `DayDO`: one per day — compact scoreboard read-model for Home/Calendar ([ADR 0008](./docs/adr/0008-day-do-read-model-and-cached-poll.md)). `PurgeCoordinator`: singleton — batches cache-tag purges within the account rate budget ([ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md)). |
```

- [ ] **Step 2: Update the Edge-cache tech-stack row**

Find (line 31):

```markdown
| Edge cache    | Cloudflare Cache API + tags | SSR HTML cached at the edge, purged by the DO on score/incident events.                  |
```

Replace with:

```markdown
| Edge cache    | Cloudflare Cache API + tags | SSR HTML cached at the edge. `/match/:id` invalidated by best-effort `match:<id>` tag purges, coalesced through the purge coordinator ([ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md)); Home/Calendar TTL-only. |
```

- [ ] **Step 3: Update the system-diagram purge annotation**

Find (line 61 — exact, including the leading spaces and box bars):

```
        │ MatchDurableObject  │──── cache-tag purge ──────────┤
```

Replace with (width preserved — the closing `┤` stays column-aligned; the 14-char label `markDirty(tag)` plus one extra trailing dash matches the old 15-char `cache-tag purge`):

```
        │ MatchDurableObject  │──── markDirty(tag) ───────────┤
```

Then find the diagram's closing fence followed by the first sub-section heading (lines 91–93):

````markdown
```

### 1. Ingestion (the pulse)
````

Replace with:

````markdown
```

> Cache purges are not issued directly by MatchDO. Each MatchDO calls `PurgeCoordinator.markDirty("match:<id>")`; the singleton coordinator coalesces and rate-limits the actual Cloudflare purge-by-tag calls ([ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md)).

### 1. Ingestion (the pulse)
````

- [ ] **Step 4: Update the "Every accepted `applyUpdate`" Live-state bullet**

Find (line 103):

```markdown
- Every accepted `applyUpdate`: persists the new snapshot to `state.storage`, broadcasts the new `MatchState` over all attached WebSockets (JSON text frame), purges `match:<id>` from the Cloudflare cache (no `day:<YYYY-MM-DD>` purge — [ADR 0003](./docs/adr/0003-no-day-cache-tag-on-home-and-calendar.md)), and pushes a compact tile to the day's `DayDurableObject` ([ADR 0008](./docs/adr/0008-day-do-read-model-and-cached-poll.md)). The purge and tile push run under `ctx.waitUntil`, off the hot path.
```

Replace with:

```markdown
- Every accepted `applyUpdate`: persists the new snapshot to `state.storage`, broadcasts the new `MatchState` over all attached WebSockets (JSON text frame), marks `match:<id>` dirty on the purge coordinator (best-effort, coalesced — [ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md); no `day:<YYYY-MM-DD>` purge — [ADR 0003](./docs/adr/0003-no-day-cache-tag-on-home-and-calendar.md)), and pushes a compact tile to the day's `DayDurableObject` ([ADR 0008](./docs/adr/0008-day-do-read-model-and-cached-poll.md)). The dirty-mark and tile push run under `ctx.waitUntil`, off the hot path.
```

- [ ] **Step 5: Relax the finish-handoff lifecycle bullet**

Find (line 106):

```markdown
- The finish handoff is strictly ordered **commit → purge → close**, after which the DO writes a tombstone and drops the live state. Subsequent WebSocket upgrades for that `match_id` return `410 Gone` ([ADR 0006](./docs/adr/0006-finished-match-handoff.md)). The tombstone is swept by the retention cron after the calendar window.
```

Replace with:

```markdown
- The finish handoff is ordered **commit → close** (the `match:<id>` purge is best-effort via the coordinator and no longer gates the close — [ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md)), after which the DO writes a tombstone and drops the live state. Subsequent WebSocket upgrades for that `match_id` return `410 Gone` ([ADR 0006](./docs/adr/0006-finished-match-handoff.md)). The tombstone is swept by the retention cron after the calendar window.
```

- [ ] **Step 6: Update Key Architectural Pattern #5**

Find (line 134):

```markdown
5. **MatchDO owns every live-match write.** All Turso writes during a match's live lifetime (the `SCHEDULED → LIVE` flip and the post-match flush) and all cache purges (`match:<id>` only) happen inside the `MatchDurableObject`. Edge ingress is a thin verify-and-forward Worker. The finish sequence is strictly ordered **commit → purge → close**, followed by a tombstone that causes subsequent WebSocket upgrades to return `410 Gone` ([ADR 0002](./docs/adr/0002-matchdo-owns-status-transitions.md), [ADR 0006](./docs/adr/0006-finished-match-handoff.md)).
```

Replace with:

```markdown
5. **MatchDO owns every live-match write.** All Turso writes during a match's live lifetime (the `SCHEDULED → LIVE` flip and the post-match flush) and all cache-tag dirty-marking (`match:<id>` only) happen inside the `MatchDurableObject`; the actual purge is issued by the singleton `PurgeCoordinator` ([ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md)). Edge ingress is a thin verify-and-forward Worker. The finish sequence is ordered **commit → close** (purge best-effort via the coordinator), followed by a tombstone that causes subsequent WebSocket upgrades to return `410 Gone` ([ADR 0002](./docs/adr/0002-matchdo-owns-status-transitions.md), [ADR 0006](./docs/adr/0006-finished-match-handoff.md), [ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md)).
```

- [ ] **Step 7: Update Key Architectural Pattern #6**

Find (line 135):

```markdown
6. **Edge cache: tagged for the page that needs precise invalidation, TTL-only everywhere else.** `/match/:matchId` uses `match:<id>` tags. Home, Calendar, and the day-scores poll use a short TTL (~2–3s) with no `Cache-Tag` — live freshness on day-scoped pages comes from the cached poll, not from purging shared tags ([ADR 0003](./docs/adr/0003-no-day-cache-tag-on-home-and-calendar.md)).
```

Replace with:

```markdown
6. **Edge cache: tagged for the page that needs precise invalidation, TTL-only everywhere else; purges coalesced.** `/match/:matchId` uses `match:<id>` tags, invalidated by best-effort purges that MatchDO routes through a singleton `PurgeCoordinator` to stay within the account purge-rate budget ([ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md)). Home, Calendar, and the day-scores poll use a short TTL (~2–3s) with no `Cache-Tag` — live freshness on day-scoped pages comes from the cached poll, not from purging shared tags ([ADR 0003](./docs/adr/0003-no-day-cache-tag-on-home-and-calendar.md)). Live freshness never depends on a purge landing — the TTL is the floor.
```

- [ ] **Step 8: Update the Package-Map durable-objects row**

Find (line 122):

```markdown
| `@flash/durable-objects` | `packages/durable-objects`  | `MatchDurableObject`: live state, WebSockets, cache purge, Turso flush. `DayDurableObject`: per-day scoreboard read-model for Home/Calendar. |
```

Replace with:

```markdown
| `@flash/durable-objects` | `packages/durable-objects`  | `MatchDurableObject`: live state, WebSockets, dirty-tag marking, Turso flush. `DayDurableObject`: per-day scoreboard read-model for Home/Calendar. `PurgeCoordinatorDurableObject`: singleton cache-tag purge coalescer. |
```

- [ ] **Step 9: Add ADR 0009 to the ADR list**

Find (line 162):

```markdown
- [ADR 0008](./docs/adr/0008-day-do-read-model-and-cached-poll.md) — Day Durable Object read-model + cached poll for Home/Calendar; retire per-tile WebSocket fan-out
```

Replace with (append the 0009 entry):

```markdown
- [ADR 0008](./docs/adr/0008-day-do-read-model-and-cached-poll.md) — Day Durable Object read-model + cached poll for Home/Calendar; retire per-tile WebSocket fan-out
- [ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md) — Coalescing purge coordinator; cache purges are best-effort over a TTL floor
```

- [ ] **Step 10: Verify**

Run: `grep -n "0009-coalescing-purge-coordinator.md\|PurgeCoord\|markDirty(tag)" README.md`
Expected: ADR 0009 links in the two tech-stack rows, the diagram note, Live-state bullet, patterns 5 & 6, package map, ADR list; the diagram annotation.
Run: `grep -n "cache-tag purge ─\|purges \`match:<id>\` from the Cloudflare cache\|strictly ordered \*\*commit → purge → close\*\*\|, cache purges\.\|cache purge, Turso flush" README.md`
Expected: no matches (exit status 1) — all direct-purge / old-ordering wording is gone.

- [ ] **Step 11: Commit**

```bash
git add README.md
git commit -m "Wire PurgeCoordinator into root README architecture"
```

---

### Task 5: Add terminology to CONTEXT.md

**Files:**
- Modify: `CONTEXT.md`

- [ ] **Step 1: Update the MatchDO term**

Find (line 21):

```markdown
The per-match Durable Object that owns the canonical state of a live match, fans state out to browser WebSockets, purges edge cache on state change, and flushes the final snapshot to Turso on transition to `FINISHED`. One instance per `match_id`.
```

Replace with:

```markdown
The per-match Durable Object that owns the canonical state of a live match, fans state out to browser WebSockets, marks the match's edge-cache tag dirty on the purge coordinator on state change, and flushes the final snapshot to Turso on transition to `FINISHED`. One instance per `match_id`.
```

- [ ] **Step 2: Add three new terms after the last term (`### Resync`)**

Find (lines 39–41 — the last term in the file):

```markdown
### Resync

A full-snapshot push from the Connector to a `MatchDurableObject` after the Connector reconnects to the provider stream. Carried as a normal `applyUpdate` envelope; treated by the MatchDO as authoritative, overwriting any state held since the last frame from the live stream.
```

Replace with:

```markdown
### Resync

A full-snapshot push from the Connector to a `MatchDurableObject` after the Connector reconnects to the provider stream. Carried as a normal `applyUpdate` envelope; treated by the MatchDO as authoritative, overwriting any state held since the last frame from the live stream.

### Purge coordinator

The singleton Durable Object (`PurgeCoordinatorDurableObject`, `idFromName("purge:global")`) that batches `match:<id>` cache-tag purges into rate-respecting Cloudflare purge-by-tag calls. Domain-agnostic: it batches opaque cache tags, holds no match state and no WebSockets. Fed by `markDirty` calls from each MatchDO. One instance for the whole platform ([ADR 0009](./docs/adr/0009-coalescing-purge-coordinator.md)).

### Dirty tag

A cache tag (e.g. `match:<id>`) whose underlying edge content has changed and should be purged. MatchDO marks a tag dirty via the purge coordinator rather than purging directly; the coordinator deduplicates and batches dirty tags before calling the Cloudflare purge API.

### Best-effort purge

The platform's cache-purge guarantee: a purge accelerates edge freshness when the account purge-rate budget allows, but is never required for correctness. The short TTL on cached routes is the floor — a delayed or dropped purge costs at most one extra TTL of staleness. The basis for running on Cloudflare's Free purge budget.
```

- [ ] **Step 3: Verify**

Run: `grep -n "### Purge coordinator\|### Dirty tag\|### Best-effort purge\|marks the match's edge-cache tag dirty" CONTEXT.md`
Expected: the three new headings and the updated MatchDO clause print.

- [ ] **Step 4: Commit**

```bash
git add CONTEXT.md
git commit -m "Add purge-coordinator terminology to CONTEXT.md"
```

---

### Task 6: Update the @flash/web README purge references

**Files:**
- Modify: `apps/flashscore/README.md`

- [ ] **Step 1: Extend the Caching bullet**

Find (line 16):

```markdown
- **Caching:** Cloudflare Cache API. The `match:<id>` tag is used on the match-detail route only; Home, Calendar, and the day-scores poll are cached with a short TTL (~2–3 s) and no `Cache-Tag` header (see [ADR 0003](../../docs/adr/0003-no-day-cache-tag-on-home-and-calendar.md)). The short TTL on the poll is the edge-cache shield that decouples DayDO read load from viewer count ([ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)).
```

Replace with (append one sentence):

```markdown
- **Caching:** Cloudflare Cache API. The `match:<id>` tag is used on the match-detail route only; Home, Calendar, and the day-scores poll are cached with a short TTL (~2–3 s) and no `Cache-Tag` header (see [ADR 0003](../../docs/adr/0003-no-day-cache-tag-on-home-and-calendar.md)). The short TTL on the poll is the edge-cache shield that decouples DayDO read load from viewer count ([ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)). The `match:<id>` tag is purged best-effort and coalesced through the `PurgeCoordinator` DO, not by MatchDO directly ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)); the route's short TTL is the freshness floor regardless of whether a purge has landed.
```

- [ ] **Step 2: Replace the SSR-flow cache-invalidation step**

Find (line 35):

```markdown
6. Subsequent requests are served from the edge cache until a tag is purged by the DO (match-detail) or the TTL elapses (Home, Calendar).
```

Replace with:

```markdown
6. Subsequent requests are served from the edge cache until the TTL elapses, or — on `/match/:matchId` — until the best-effort, coalesced `match:<id>` purge lands ([ADR 0009](../../docs/adr/0009-coalescing-purge-coordinator.md)). Because the purge is best-effort, the TTL is always the freshness floor.
```

- [ ] **Step 3: Verify**

Run: `grep -n "0009-coalescing-purge-coordinator.md\|PurgeCoordinator" apps/flashscore/README.md`
Expected: both edits print with resolving ADR 0009 links.

- [ ] **Step 4: Commit**

```bash
git add apps/flashscore/README.md
git commit -m "Note best-effort coalesced purge in @flash/web README"
```

---

### Task 7: Final consistency sweep

**Files:** none modified (verification only)

- [ ] **Step 1: Every ADR 0009 reference resolves**

Run: `grep -rln "0009-coalescing-purge-coordinator.md" README.md CONTEXT.md packages/ apps/flashscore/README.md docs/adr/ && test -f docs/adr/0009-coalescing-purge-coordinator.md && echo TARGET_OK`
Expected: the files that cite 0009 list, then `TARGET_OK`.

- [ ] **Step 2: No stale `commit → purge → close` in LIVING docs (ADR history excluded)**

Run: `grep -rn "commit → purge → close\|commit, then purge, then close" README.md packages/durable-objects/README.md apps/flashscore/README.md CONTEXT.md`
Expected: no matches (exit status 1). `docs/adr/` is intentionally NOT swept — ADR 0006's `### Positive` and `## Follow-ups` retain the original ordering as decision history under its amendment banner (Task 2 leaves exactly two occurrences there).

- [ ] **Step 3: No direct-purge wording where it should now be `markDirty`**

Run: `grep -rn "purge('match\|cache-tag purge for\|purges \`match:<id>\` from the Cloudflare cache\|purged by the DO\|purges Cloudflare edge cache" packages/durable-objects/README.md README.md apps/flashscore/README.md`
Expected: no matches (exit status 1).

- [ ] **Step 4: `CACHE_PURGE_TOKEN` lives only on the coordinator**

Run: `grep -rn "CACHE_PURGE_TOKEN" packages/durable-objects/README.md`
Expected: exactly one match, in the PurgeCoordinator `### Bindings` block.

- [ ] **Step 5: Confirm the branch history**

Run: `git log --oneline -8`
Expected: the spec commit plus the six doc commits from Tasks 1–6, newest first.

---

## Notes for the implementer

- This plan changes **documentation only**. No package builds, no tests, no `pnpm`/`turbo` commands.
- **Stage only the file(s) each task names.** The working tree carries the user's separate in-progress edits — never `git add -A` or `git add .`.
- Match the existing ADR voice: present tense; `Context / Decision / Consequences / Alternatives considered / Follow-ups`; relative-path links between docs. ADR bodies are decision history — amendments are recorded with a status note + banner and a relaxed *standing ruling* (ADR 0004 precedent), not by rewriting the retrospective Consequences/Follow-ups.
- Anchors were verified verbatim on 2026-06-02 against committed files. If one fails to match, the file drifted after this plan was written — re-grep the quoted phrase and adjust, don't force the edit.
