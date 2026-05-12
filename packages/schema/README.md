# Package: @flash/schema

Protobuf `.proto` definitions and generated TypeScript bindings for everything that crosses an internal boundary.

After the ingestion Worker decodes the provider's JSON at the edge, **every byte that flows between services is Protobuf**: ingestion → DO RPC payloads, DO `state.storage` blobs, WebSocket frames, HTTP polling responses.

## Why Protobuf

- Compact wire format keeps fan-out cheap (millions of clients × small frames).
- Stable binary shape lets the DO store state as raw bytes — no re-encode on broadcast.
- Generated TypeScript types give end-to-end type safety from ingestion to UI.

## Schema (v1)

```proto
syntax = "proto3";

package flash.match.v1;

// Top-level state of one match. Stored in the DO, sent over WebSockets,
// returned by RPC, and decoded by the web client for rendering.
message MatchState {
  string match_id = 1;
  Status status = 2;
  Team home = 3;
  Team away = 4;
  Score score = 5;
  uint32 minute = 6;          // current match minute, 0 for not-started
  repeated MatchEvent events = 7;
  uint64 sequence_number = 8; // monotonic, stamped by the MatchDurableObject
  uint64 updated_at_ms = 9;   // server-side timestamp
}

enum Status {
  STATUS_UNSPECIFIED = 0;
  SCHEDULED = 1;
  LIVE = 2;
  FINISHED = 3;
  POSTPONED = 4;
  CANCELLED = 5;
}

message Team {
  string team_id = 1;
  string name = 2;
}

message Score {
  uint32 home = 1;
  uint32 away = 2;
}

message MatchEvent {
  string event_id = 1;
  EventKind kind = 2;
  Side side = 3;             // HOME / AWAY
  uint32 minute = 4;
  string player_name = 5;    // scorer / carded / subbed-in
  string player_off_name = 6; // for substitutions only
}

enum EventKind {
  EVENT_KIND_UNSPECIFIED = 0;
  GOAL = 1;
  YELLOW_CARD = 2;
  RED_CARD = 3;
  SUBSTITUTION = 4;
}

enum Side {
  SIDE_UNSPECIFIED = 0;
  HOME = 1;
  AWAY = 2;
}
```

Field numbers `1-15` (single-byte tags) are reserved for high-frequency fields. New fields added in future versions should start from `10+` to keep hot-path encoding compact.

**Sequence numbering.** Flashscore does not provide a per-match sequence number. `sequence_number` is assigned by the `MatchDurableObject` on every accepted state mutation. Clients use it to detect missed updates across WebSocket reconnects.

## Code Generation

- Tool: `buf generate` with `protobuf-es` (Workers-compatible, no Node built-ins).
- Output: `dist/gen/**` — TypeScript classes plus `encode` / `decode` helpers.
- The package exports:
  - Types: `MatchState`, `MatchEvent`, `Status`, `EventKind`, `Side`, `Team`, `Score`.
  - Helpers: `encodeMatchState(state): Uint8Array`, `decodeMatchState(bytes): MatchState`.
  - JSON validation helper (`validateProviderPayload(json)`) used by ingestion before mapping to Protobuf.

## Versioning

- The `package flash.match.v1` namespace pins v1. Breaking changes require `v2/` alongside `v1/`.
- Workers/DOs must be capable of reading **previous-version** payloads during a rolling deploy. Practical rule: never remove or renumber a field; deprecate instead.

## What This Package Does Not Do

- It does not perform network I/O. It only defines wire shapes and encode/decode functions.
- It does not validate domain logic (e.g. "score can only increase"). That belongs in the DO.

## Integration Points

- **Used by:** `@flash/ingestion` (encode from provider JSON), `@flash/durable-objects` (store + broadcast), `@flash/web` (decode for SSR and client cache).
