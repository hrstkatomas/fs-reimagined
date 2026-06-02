# Package: @flash/schema

Shared shapes for everything that crosses a boundary, defined as **Zod schemas with the TypeScript types inferred from them**. One declaration is the compile-time type *and* the runtime validator, so the two cannot drift ([ADR 0007](../../docs/adr/0007-drop-protobuf-for-json-and-native-rpc.md)).

The platform does **not** use Protobuf. Most internal boundaries carry no explicit wire format at all:

- **Workers RPC** (ingestion → DO, web → DO) serializes arguments via structured clone — plain JS objects ride the wire directly.
- **DO `state.storage`** persists structured-cloneable values directly — the `MatchState` and event log are stored as objects, not encoded blobs.

Only two boundaries cross infrastructure the platform does not control and therefore carry an explicit format — **JSON**:

- **Connector → edge ingress** — the HTTPS POST body (`application/json`).
- **DO → browser** — WebSocket text frames and the HTTP polling response (`application/json`).

## Why JSON + native objects (not Protobuf)

- No codegen step. `buf` / `protobuf-es` are not dependencies. Editing a shape is editing a Zod schema.
- Three of four boundaries do zero explicit encode/decode — Workers RPC and DO storage handle them.
- The wire is human-readable in browser devtools and `wrangler tail`.
- Browser egress is larger than Protobuf would be; accepted for v1 (see ADR 0007 for the trade-off and the `permessage-deflate` escape hatch).

## Schema (v1)

Zod is the source of truth; types are inferred. Illustrative shape:

```ts
import { z } from "zod";

export const Status = z.enum([
  "SCHEDULED",
  "LIVE",
  "FINISHED",
  "POSTPONED",
  "CANCELLED",
]);

export const Side = z.enum(["HOME", "AWAY"]);

export const EventKind = z.enum([
  "GOAL",
  "YELLOW_CARD",
  "RED_CARD",
  "SUBSTITUTION",
]);

export const TeamSchema = z.object({
  teamId: z.string(),
  name: z.string(),
});

export const ScoreSchema = z.object({
  home: z.number().int().nonnegative(),
  away: z.number().int().nonnegative(),
});

export const MatchEventSchema = z.object({
  eventId: z.string(),
  kind: EventKind,
  side: Side,
  minute: z.number().int().nonnegative(),
  playerName: z.string(),
  playerOffName: z.string().optional(), // substitutions only
});

export const MatchStateSchema = z.object({
  matchId: z.string(),
  status: Status,
  home: TeamSchema,
  away: TeamSchema,
  score: ScoreSchema,
  minute: z.number().int().nonnegative(), // current match minute, 0 for not-started
  events: z.array(MatchEventSchema),
  updatedAtMs: z.number().int().nonnegative(), // server-side timestamp
});

export type MatchState = z.infer<typeof MatchStateSchema>;
export type MatchEvent = z.infer<typeof MatchEventSchema>;
```

The **tile** is the compact scoreboard cell the Day aggregate carries — score, minute, status, no event log. The Day scoreboard read by Home/Calendar is a `MatchTile[]` ([ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)):

```ts
export const MatchTileSchema = z.object({
  matchId: z.string(),
  status: Status,
  score: ScoreSchema,
  minute: z.number().int().nonnegative(),
});

export type MatchTile = z.infer<typeof MatchTileSchema>;
```

A tile carries no team names: Home/Calendar SSR renders names from the Turso fixture row and the poll only refreshes the live overlay. The DayDO stores tiles as native objects (`state.storage`); the poll and SSR cross the DO→browser boundary as JSON (`MatchTile[]`).

Each `MatchState` is a complete snapshot — there is no per-frame ordering metadata. A reconnecting client treats the first frame after reconnect as authoritative and overwrites its cached state ([ADR 0005](../../docs/adr/0005-drop-sequence-number.md)). The DO deduplicates inbound updates using the Connector's `providerEventId` (or a content hash when absent).

> The soccer match-state model (stoppage time, half-time / extra-time / penalties period) is under review separately from this package's format. ADR 0005's Protobuf field-number discipline (`reserved 8;`) no longer applies — Zod has no wire field numbers — but its *intent* carries over: do not silently repurpose the meaning of a removed field when editing a schema.

## Exports

- **Schemas (source of truth):** `MatchStateSchema`, `MatchEventSchema`, `MatchTileSchema`, `TeamSchema`, `ScoreSchema`, `Status`, `EventKind`, `Side`, plus the provider-payload schema.
- **Inferred types:** `MatchState`, `MatchEvent`, `MatchTile`, `Team`, `Score`, and the enums.
- **Boundary validators:** `validateProviderPayload(json)` for the fixtures feed, and a parse for the edge-ingress POST body. Both run at **inbound** boundaries only.

Outbound browser frames are produced by platform code and are **not** validated on the way out — the client trusts them and `JSON.parse`s. Internal RPC args are produced by platform code and carried by structured clone — they rely on the inferred TS types, not a runtime parse.

## Versioning

- Breaking changes ship a parallel schema set; Workers/DOs must read previous-version payloads during a rolling deploy.
- Practical rule: add fields as optional; do not change the meaning of an existing field.

## What This Package Does Not Do

- It does not perform network I/O. It defines shapes and validators only.
- It does not validate domain logic (e.g. "score can only increase"). That belongs in the DO.

## Integration Points

- **Used by:** `@flash/ingestion` (validate provider JSON + ingress body), `@flash/durable-objects` (typed `MatchState` in MatchDO, `MatchTile` in DayDO; store + broadcast), `@flash/web` (typed SSR + client cache; `MatchTile[]` for the day scoreboard).
