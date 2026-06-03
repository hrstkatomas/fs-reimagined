# ADR 0001: Host the provider stream subscription off-platform

- **Status:** Accepted
- **Date:** 2026-05-15

## Context

The platform's live data path starts at exactly one upstream WebSocket: Flashscore's live update stream. Everything that flows into a `MatchDurableObject` originates from this single connection. The original draft placed that subscription inside the Cloudflare estate — initially inside `@flash/ingestion` as a plain Worker, then provisionally inside a dedicated Durable Object (an "IngestionConnectorDO").

While grilling that design, two facts dominated:

1. **Workers cannot reliably hold a persistent outbound WebSocket.** A Worker isolate is short-lived and is evicted between requests. There is no way to keep a single client WebSocket alive across isolate lifetimes from a plain Worker.
2. **WebSocket Hibernation does not apply to outbound client sockets.** The Cloudflare Hibernation API only relieves duration billing for *inbound* WebSockets accepted by a Durable Object via `ctx.acceptWebSocket()`. A DO that opens an *outbound* client WebSocket and holds it open is billed for the full wall-clock duration of the connection plus the DO's 128 MB memory allocation, continuously. This is the opposite of what hibernation gives the per-match fan-out DOs.

A 24/7 live firehose held inside a single connector DO is therefore an always-on, always-billed object. The shape of the workload (one long-lived client connection, single instance, no sharded state to coordinate) is not what Durable Objects are good at.

## Decision

The provider stream subscription is **owned by an off-platform service** ("the Connector"). The Connector:

- Runs as a small long-lived process outside Cloudflare (VM, container, Fly machine, Hetzner box — exact host deferred, ops-grade requirement is just "stays up").
- Holds exactly one persistent WebSocket to Flashscore.
- Decodes the provider's proprietary wire frames and re-encodes each update as a Protobuf `MatchState` / `MatchEvent` defined by `@flash/schema`.
- Pushes each update to Cloudflare via a signed HTTP POST to the **edge ingress** — a public Worker route inside `@flash/ingestion` — which forwards to `MATCH_DO.get(matchId).applyUpdate()` over Workers RPC.

Pushes are per-update, not batched, and authenticated with an HMAC over the request body.

The remaining responsibilities of `@flash/ingestion` (fixture cron, retention cron) stay inside Cloudflare unchanged.

## Consequences

### Positive

- **No 24/7 billed DO.** The "always-on, always-billed" object disappears from the design.
- **Long-lived client WS is now hosted on infrastructure that is purpose-built for it.** Full Node, mature `ws` libraries, normal process supervision, easy local reproduction of the production setup.
- **Reverse-engineering the Flashscore proprietary protocol is much easier in a regular Node process** than inside the Workers runtime.
- **Local development is trivial:** the connector binary can run on a developer laptop against the same edge ingress endpoint.
- **Single instance is now an honest single instance.** Hosting it in a DO would have looked like resilience but actually delivered none — there is no sharded state to coordinate, no second instance to fail over to.

### Negative

- **New operational surface.** One non-Cloudflare component to deploy, monitor, restart, and patch. Until now, the entire production estate was inside Cloudflare and observable from the dashboard.
- **Observability is split.** Connector stdout is not in Workers Logs. Mitigation is to forward connector logs into a sink reachable by the team (e.g. a logdrain or a small Worker log endpoint).
- **Secrets live in two places.** The Flashscore credentials live on the connector host; the HMAC secret for the edge ingress lives in both the connector and the ingress Worker. Rotation procedure must cover both.
- **Public ingress endpoint.** The edge ingress is reachable from the public internet (it cannot be a service binding because the caller is outside Cloudflare). HMAC + a strict request shape are the defense; this must not be skipped.

### Trade-off summary

We are trading "everything in one platform with one observability story" for "one always-on workload sits on infrastructure that is honestly suited to it." For a workload that is fundamentally one long-lived client TCP connection with no horizontal scaling, that trade is straightforwardly correct.

## Alternatives considered

### A. Plain Cloudflare Worker holds the provider WebSocket

Rejected. A Worker isolate is short-lived; the connection would drop on every eviction. Cron-restarted Workers that hold the WS for ~30 seconds at a time effectively turn the live stream into low-frequency polling and miss bursts in the gaps.

### B. Dedicated `IngestionConnectorDO`

Rejected for cost. Holding the outbound WS inside a DO does survive eviction (the DO has durable identity), but the connection itself is still a regular outbound `WebSocket` — not a hibernation-eligible socket — and incurs full duration billing for as long as it is open. A single always-connected DO is therefore an always-billed DO, plus its 128 MB memory allocation. Repays no architectural benefit for a single-instance, no-shared-state workload.

### C. Workers Queue / pub-sub bus between provider and DOs

Rejected as premature. Adds a second component without removing the original problem (something still has to hold the upstream WebSocket). Reconsiderable later if the connector ever fans out to multiple internal consumers.

## Follow-ups

- Host selection for the connector (Fly machine vs. a tiny VM vs. existing infra) is deferred.
- Reconnect / backoff semantics for both the upstream WS and the downstream HTTP push are deferred to a dedicated design pass when the Flashscore wire format is documented.
- Observability sink for the connector logs is open. A separate ADR may be warranted once a choice is made.
