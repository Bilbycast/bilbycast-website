---
title: API Reference
description: REST endpoints exposed by bilbycast-relay for health, stats, and tunnel inspection.
sidebar:
  order: 4
---

bilbycast-relay exposes a small REST API on port 4480 (default) for health checks, Prometheus scraping, and tunnel introspection. It's read-mostly: the introspection endpoints are read-only, and normal operational changes (`authorize_tunnel`, `revoke_tunnel`, `disconnect_edge`) flow through the manager's WebSocket protocol rather than REST. The only mutating REST routes are two **fail-closed administrative teardown** endpoints — `DELETE /api/v1/tunnels/{id}` and `DELETE /api/v1/udp-sessions/{id}` — escape hatches for tearing down an orphaned tunnel or native-UDP session when the manager (the normal cleanup path) is unavailable. Both refuse with `403` unless `api_token` is configured and presented.

## Authentication

Set `api_token` in `relay.json` to require Bearer auth. The token must be 32–128 characters:

```json
{
  "quic_addr": "0.0.0.0:4433",
  "api_addr": "0.0.0.0:4480",
  "api_token": "<32-128 chars>"
}
```

When `api_token` is configured, every endpoint **except `/health`** requires:

```
Authorization: Bearer <token>
```

from any caller, the relay's own host included (`401` without it). `install-relay.sh` generates one, 64 random hex characters, unless `--api-token` gives one.

When it is unset:

- A caller **on the relay's host** — a loopback peer (`127.0.0.0/8`, `::1`) whose request carries none of `Forwarded`, `X-Forwarded-For` or `X-Real-IP` — reads every `GET`.
- **Any other caller** gets only what names no tunnel and no edge: `/health`, `GET /api/v1/stats`, and `GET /metrics` without its per-tunnel series. `GET /api/v1/tunnels`, `/api/v1/udp-sessions` and `/api/v1/edges` refuse it with `403`, because a tunnel id is what a bind or a native-UDP `Register` names and an edge's address is where its media goes. Up to v0.21.0 they answered anyone who reached the port.
- The two `DELETE` teardown routes refuse (`403`) wherever the caller is.

A reverse proxy on the relay's host connects from loopback for every caller it serves: one that sets a forwarding header is not taken for a local caller, but one that sets none makes everyone it serves local, so put an `api_token` on a relay behind one. A relay with no `api_token` whose API listens beyond loopback (the default `0.0.0.0:4480` / `[::]:4480`) says so at startup in a warning and a Warning `relay_api_token_unset` event; one whose API listens on loopback alone logs a warning and raises no event. The manager reads none of these routes — it gets the same data over its own link — so a managed relay loses nothing by having a token.

The relay does constant-time comparison so an invalid token can't be discovered by timing the `401` response.

## Endpoints

### `GET /health` (public)

Always reachable, even when `api_token` is set. Used by load balancers, the manager's reachability probe, and your own monitoring.

```bash
curl http://relay-host:4480/health
```

```json
{
  "status": "ok",
  "version": "0.x.y",
  "uptime_secs": 12345,
  "connected_edges": 4,
  "total_tunnels": 7,
  "active_tunnels": 5,
  "udp_sessions_total": 3,
  "udp_sessions_active": 2,
  "manager": {
    "connected": true,
    "disconnected_secs": 0,
    "reconnecting": false
  }
}
```

A tunnel is **active** when both legs (ingress + egress) are bound. **Total** counts include tunnels in a half-bound `waiting_ingress` / `waiting_egress` status. The two `udp_sessions_*` counts cover the native plain-UDP plane, not QUIC tunnels. The `manager` object is **omitted entirely** when no manager is configured, so a monitoring probe must treat it as optional — it is the same object the [Stats reference](/relay/stats-reference/) documents for `/api/v1/stats`.

### `GET /metrics`

Prometheus exposition format. Auth-gated when `api_token` is set. Without one it answers anyone, and leaves the per-tunnel series (`bilbycast_relay_tunnel_*`, labelled `tunnel_id`) out for a caller off the relay's host.

```bash
curl -H "Authorization: Bearer <token>" \
  http://relay-host:4480/metrics
```

Useful series:

- `bilbycast_relay_uptime_seconds`
- `bilbycast_relay_edges_connected`
- `bilbycast_relay_tunnels_active` / `bilbycast_relay_tunnels_total`
- `bilbycast_relay_bytes_ingress_total` / `bilbycast_relay_bytes_egress_total`
- `bilbycast_relay_bytes_forwarded_total`
- `bilbycast_relay_peak_tunnels` / `bilbycast_relay_peak_edges`

The byte counters are the QUIC tunnels' alone, totals since the relay started (up to and including v0.20.0 they fell when a tunnel went); native plain-UDP sessions have `bilbycast_relay_udp_bytes_forwarded_total` and `bilbycast_relay_udp_datagrams_forwarded_total`. There is no throughput gauge on `/metrics`: take `rate(bilbycast_relay_bytes_forwarded_total[1m])`, or read `total_bandwidth_bps` from `GET /api/v1/stats`. Note that the metric names and the JSON field names are deliberately different spellings of the same quantities (`bilbycast_relay_edges_connected` vs `connected_edges`), so the two are not interchangeable.

Pair with the [Stats reference](/relay/stats-reference/) for the full series catalogue.

### `GET /api/v1/stats`

Aggregate relay-wide stats. Auth-gated.

```bash
curl -H "Authorization: Bearer <token>" \
  http://relay-host:4480/api/v1/stats
```

```json
{
  "uptime_secs": 12345,
  "connected_edges": 4,
  "total_tunnels": 7,
  "active_tunnels": 5,
  "total_bytes_ingress": 1234567890,
  "total_bytes_egress": 1234567890,
  "total_bytes_forwarded": 2469135780,
  "total_bandwidth_bps": 50000000,
  "total_tcp_streams": 14,
  "active_tcp_streams": 6,
  "total_udp_datagrams": 9876543,
  "peak_tunnels": 12,
  "peak_edges": 9,
  "connections_total": 87
}
```

`total_bytes_ingress`, `total_bytes_egress`, `total_bytes_forwarded`, `total_tcp_streams` and `total_udp_datagrams` count the QUIC tunnels since the relay started, the ones that have gone included; up to and including v0.20.0 they were sums over the tunnels held, and fell when one went. `total_bandwidth_bps` is the growth of `total_bytes_forwarded` since it was last taken, so it is the QUIC tunnels' live throughput, not a lifetime average, and native plain-UDP traffic is in none of these figures. See [Stats reference](/relay/stats-reference/#totals).

### `GET /api/v1/tunnels`

Per-tunnel state, with each edge's post-NAT address. Auth-gated; with no `api_token`, answered only on the relay's host (`403` elsewhere).

```bash
curl -H "Authorization: Bearer <token>" \
  http://relay-host:4480/api/v1/tunnels
```

```json
{
  "tunnels": [
    {
      "tunnel_id": "550e8400-e29b-41d4-a716-446655440000",
      "protocol": "udp",
      "status": "active",
      "ingress_edge_id": "edge-syd-1",
      "egress_edge_id": "edge-perth-1",
      "ingress_remote_addr": "203.0.113.10:53219",
      "egress_remote_addr": "198.51.100.7:41888",
      "stats": {
        "bytes_ingress": 1234567,
        "bytes_egress": 1234567,
        "tcp_streams_total": 4,
        "tcp_streams_active": 2,
        "udp_datagrams_total": 5678,
        "uptime_secs": 321
      }
    }
  ]
}
```

The counters are nested under `stats`, not flat on the tunnel object. `protocol` is the **tunnelled payload** protocol — `tcp` or `udp` — not the carrier, which is always QUIC. `ingress_remote_addr` / `egress_remote_addr` are the post-NAT `host:port` each edge dialed in from, `null` until that side binds.

`status` is one of `active` (both legs bound), `waiting_ingress` or `waiting_egress` (only the named leg is missing), or `empty` (neither leg bound yet).

### `GET /api/v1/edges`

Connected edge nodes and their addresses. Auth-gated; with no `api_token`, answered only on the relay's host (`403` elsewhere).

```bash
curl -H "Authorization: Bearer <token>" \
  http://relay-host:4480/api/v1/edges
```

```json
{
  "edges": [
    {
      "edge_id": "edge-syd-1",
      "remote_addr": "203.0.113.10:53219"
    }
  ]
}
```

`edge_id` is whatever the edge sent in its optional `Identify { edge_id }` message — typically the manager `node_id` so the manager can correlate topology. If the edge never sent `Identify`, the relay synthesises a `connection_id` from the remote address plus a counter.

### `GET /api/v1/udp-sessions`

Per-session state for the **native plain-UDP data plane** (native SRT/RIST over relay and individual bond legs carried on the `:4434` carrier), with each edge's post-NAT address. Auth-gated; with no `api_token`, answered only on the relay's host (`403` elsewhere).

```bash
curl -H "Authorization: Bearer <token>" \
  http://relay-host:4480/api/v1/udp-sessions
```

```json
{
  "sessions": [
    {
      "tunnel_id": "550e8400-e29b-41d4-a716-446655440000",
      "transport": "udp",
      "status": "active",
      "ingress_addr": "203.0.113.10:53219",
      "egress_addr": "198.51.100.7:41888",
      "bytes_ingress": 1234567,
      "bytes_egress": 1234567,
      "datagrams": 5678,
      "uptime_secs": 321
    }
  ]
}
```

`status` is `active` once both edges' post-NAT source addresses have been latched by source-address rendezvous, `waiting_ingress` or `waiting_egress` when only the other side has latched, and `empty` when neither has. There is no bare `waiting` value — a monitor filtering on it matches nothing. `ingress_addr` / `egress_addr` are `null` until each side latches.

### `DELETE /api/v1/tunnels/{id}` (admin, fail-closed)

Force-tears-down a QUIC tunnel: removes the live tunnel entry and notifies its edges with `TunnelDown`. With `require_bind_auth: true` it revokes the tunnel's bind authorisation first. This is an administrative escape hatch for orphaned tunnels — the normal teardown path is the manager's `close_tunnel` WebSocket command.

An edge that still has the tunnel configured binds it again about a second later (edges after v0.117.0), and the tunnel is listed again. With `require_bind_auth: true` that bind is refused until the manager authorises the tunnel again, which it does when the relay reconnects to it. Without, the authorisation stays, and goes on refusing every bind that does not show its token. Delete the tunnel on the edge, or in the manager, to be rid of it.

Up to relay v0.20.0 the authorisation was always revoked. With `require_bind_auth: false` any client may then take a side of the tunnel that its edges have bound again, until the relay next connects to the manager or the tunnel is edited.

**Fail-closed:** this route returns `403` unless `api_token` is configured, regardless of whether a token is presented (a destructive route must never be reachable unauthenticated). Invalid UUID → `400`; unknown tunnel → `404`.

```bash
curl -X DELETE -H "Authorization: Bearer <token>" \
  http://relay-host:4480/api/v1/tunnels/550e8400-e29b-41d4-a716-446655440000
```

### `DELETE /api/v1/udp-sessions/{id}` (admin, fail-closed)

The native-UDP counterpart to the tunnel DELETE — removes an orphaned plain-UDP session by tunnel UUID. Same fail-closed semantics: `403` without a configured `api_token`, `400` on an invalid UUID, `404` on an unknown session.

```bash
curl -X DELETE -H "Authorization: Bearer <token>" \
  http://relay-host:4480/api/v1/udp-sessions/550e8400-e29b-41d4-a716-446655440000
```

## Tunnel authorisation (manager-driven)

Per-tunnel HMAC-SHA256 bind authentication is managed by **bilbycast-manager** through its WebSocket protocol — not via REST. The manager pre-registers expected ingress + egress bind tokens on the relay using `authorize_tunnel`, and revokes them with `revoke_tunnel`. When `relay.json` sets `require_bind_auth: true`, every `TunnelBind` from an edge must include a matching `bind_token` or the relay rejects the bind with `TunnelDown { reason: "bind authentication failed" }`.

This is the mechanism the manager uses to ensure that only the two edges it pairs end up sharing a tunnel. The relay holds no operator-supplied state for this — it just maintains a `DashMap` of pre-registered tokens that the manager refreshes.

For the operator-visible side of this — how the manager authors tunnels and which UI surfaces the per-tunnel auth state — see [IP tunneling](/manager/ip-tunneling/).

## Limits

- Bearer tokens: 32–128 characters.
- QUIC control messages: max 1 MB per message.
- Per-connection: 1024 bidirectional QUIC streams, 256 unidirectional, 5 s keep-alive.
- UDP datagram buffers: 2 MB send + 2 MB receive (sized for SRT at 10 Mbps in flight).

## Where to read next

- [Install the relay](/relay/getting-started/) — download, configure, and run.
- [Architecture](/relay/architecture/) — internal design and stateless forwarding.
- [Security & authentication](/relay/security/) — bind tokens, ChaCha20-Poly1305 end-to-end encryption.
- [Stats reference](/relay/stats-reference/) — Prometheus metrics catalogue.
- [Events & alarms](/relay/events-and-alarms/) — operational events the relay emits to the manager.
