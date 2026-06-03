# ADR 0007: Drop Protobuf — native objects over RPC/storage, JSON at the wire boundaries

- **Status:** Accepted
- **Date:** 2026-06-01
- **Amends:** the top-level README (tech-stack `Wire format` row, the system diagram, the "Ingestion" and "Live state" sections, and Key Architectural Pattern #4 "Protobuf everywhere internally"), `packages/schema/README.md` (the entire proto-definition and code-generation sections), `packages/durable-objects/README.md` (the `MatchState` storage blob, the `applyUpdate` / `getStateProto` RPC signatures, and the binary WebSocket frame description), `apps/flashscore/README.md` (binary WebSocket / decode-via-schema language), `packages/ingestion/README.md` (the "re-encodes each update as Protobuf" language and the `Uint8Array` RPC body), and ADR 0001 (the Connector "re-encodes each update as a Protobuf" line). Relates to ADR 0005 (the proto `reserved 8;` field).

## Context

The original design used Protobuf for **every** internal boundary: ingestion → DO RPC payloads, DO `state.storage` blobs, browser WebSocket frames, and HTTP polling responses (`packages/schema/README.md`). The stated wins were (a) compact frames at fan-out scale, (b) "store as raw bytes, no re-encode on broadcast," and (c) end-to-end generated TypeScript types.

Grilling this against the actual runtime surfaced that **two of the four boundaries do not cross a process the platform does not already serialize for**:

1. **Workers RPC** (ingestion → DO, web → DO) serializes arguments via **structured clone** natively. Hand-encoding a `Uint8Array` before handing it to an RPC stub is serialization *inside* an already-serializing channel — pure overhead.
2. **Durable Object `state.storage`** persists structured-cloneable values directly. Storing a Protobuf `Uint8Array` blob buys nothing over storing the object except an encode on every write and a decode on every read.

Only two boundaries genuinely carry bytes across infrastructure the platform does not control and therefore need an explicit, agreed wire format:

- **Connector → edge ingress** — an HTTPS POST body from an off-platform Node process (ADR 0001).
- **DO → browser** — WebSocket frames and the HTTP polling response, consumed by untrusted JS clients.

The Protobuf toolchain (`buf`, `protobuf-es`, codegen, binary blobs that no one can `console.log`) was being paid across all four boundaries to win compactness on essentially one of them (the browser fan-out), while the other three needed no serialization at all.

## Decision

Remove Protobuf from v1. Replace it boundary-by-boundary:

- **Ingestion → DO RPC and Web → DO RPC:** pass and return **plain JS objects** (`MatchState`, the update payload, `MatchMeta`). No explicit encode/decode; Workers RPC handles the wire. The DO RPC surface becomes:

  ```ts
  applyUpdate(update: MatchStateUpdate, providerEventId: string | null): Promise<{ accepted: boolean }>;
  initialize(matchMeta: MatchMeta): Promise<void>;
  getState(): Promise<MatchState>;   // was getStateProto(): Promise<Uint8Array>
  ```

- **DO `state.storage`:** store the `MatchState` and the event log as **structured objects**, not a `Uint8Array` blob. The first-event-of-lifetime check (ADR 0002) and the tombstone handoff (ADR 0006) are unchanged in behaviour — they key off the presence of the stored object, not its encoding.

- **DO → browser:** WebSocket frames are **JSON text frames** (`JSON.stringify(matchState)`); the polling endpoint returns `application/json`. The client `JSON.parse`s and overwrites its cached `MatchState` (ADR 0005 full-snapshot semantics unchanged).

- **Connector → edge ingress:** the POST body is **JSON** (`Content-Type: application/json`). Edge ingress validates the body shape before forwarding to `applyUpdate` (see below). HMAC continues to authenticate the *sender*; validation covers the *shape*.

### `@flash/schema` is repurposed, not deleted

The package stops shipping `.proto` files and generated bindings. It becomes the home of **Zod schemas as the single source of truth** for every shape that crosses a boundary, with the TypeScript types **inferred** from them (`type MatchState = z.infer<typeof MatchStateSchema>`). One declaration yields both the compile-time type and the runtime validator, so the two cannot drift.

Runtime validation runs only at the **inbound** boundaries — the edge-ingress POST body and the provider fixtures feed (the existing `validateProviderPayload`). Outbound browser frames are produced by our own code and are not validated on the way out; the client trusts them. Internal RPC args are produced by platform code and carried by structured clone, so they rely on the TS types, not a runtime parse.

## Consequences

### Positive

- **No build-time codegen.** `buf` and `protobuf-es` leave the dependency tree. Editing a shape is editing a Zod schema, nothing to regenerate.
- **Fewer serialization call sites.** Three of four boundaries do zero explicit encode/decode. Only the Connector POST and the browser frames touch a codec, and that codec is the runtime's built-in `JSON`.
- **Debuggable wire.** WebSocket frames, poll responses, and ingress bodies are human-readable in browser devtools and `wrangler tail`.
- **One source of truth for shapes.** Zod schema → inferred type → boundary validator. No `.proto` ↔ `.ts` drift, no "is this field load-bearing" archaeology.
- **Boundary validation is now explicit.** The edge-ingress body is parsed against a schema before it can reach a DO, closing a class of malformed-input bugs that binary decoding silently tolerated.

### Negative

- **Larger browser egress.** A full-snapshot frame late in an event-heavy match is ~2–3 KB as JSON vs ~1 KB as Protobuf, because JSON repeats field names per event-array element. At "millions of clients" this is real bandwidth and latency on slow mobile. **Accepted for v1 in the name of simplicity.** First lever if measured to hurt: WebSocket `permessage-deflate` compression — gzipped JSON's repeated keys typically compress to at or below raw Protobuf size. *Unverified:* whether Cloudflare's hibernatable WebSocket path supports `permessage-deflate` without breaking the hibernation serialization needs confirmation against Cloudflare docs before relying on it. Reintroducing a binary codec is the heavier fallback.
- **No cross-language schema artifact.** Protobuf would have given a language-neutral contract for the off-platform Connector. The Connector is Node and can import the same Zod package, so this costs nothing today; it would matter only if the Connector were ever rewritten in another language.
- **The documentation that called Protobuf a Key Architectural Pattern is now wrong** and must be amended (see *Amends*).

### Trade-off summary

We trade compact binary frames on the one boundary that fans out (and a language-neutral contract we do not currently need) for a zero-codegen toolchain, fewer serialization call sites, a debuggable wire, and a single drift-free source of truth for shapes. The only real cost is browser egress size, which is bounded, measurable, and has a documented escape hatch.

## Alternatives considered

### A. Swap Protobuf → JSON one-for-one on all four boundaries

Rejected. Keeps a redundant encode/decode on the RPC and storage boundaries that Workers RPC and DO storage already handle via structured clone. Cheaper than Protobuf, but still doing serialization work the platform does for free.

### B. Keep Protobuf only on the browser boundary, native objects elsewhere

Considered. It preserves the compact-fan-out win where it actually applies. Rejected for v1 because it keeps the entire `buf`/`protobuf-es` toolchain and codegen step alive to serve a single boundary whose size cost we have decided to accept — paying the toolchain tax for a benefit we have explicitly deferred. Reconsiderable as the targeted optimization if browser egress is measured to hurt and `permessage-deflate` proves unavailable.

### C. Keep Protobuf everywhere (status quo)

Rejected. Pays the toolchain and binary-debugging cost across three boundaries that need no serialization at all, for a compactness benefit that lands on one.

## Follow-ups

- Sweep the documents listed under *Amends* to remove Protobuf language and reflect the JSON / native-RPC / Zod model.
- Define `getState()` behaviour when a tombstone exists (ADR 0006 specified `applyUpdate` and WS-upgrade rejection but not the SSR read path) — return the finished/tombstoned status rather than a stale live snapshot. Tracked separately from this ADR.
- Confirm the `permessage-deflate`-on-hibernation question against Cloudflare docs before it is needed as the egress fallback.
- Note in `@flash/schema` that field-number discipline from ADR 0005 (`reserved 8;`) no longer applies — Zod has no wire field numbers — but the *intent* (don't silently repurpose a removed field's meaning) carries over to schema edits.
