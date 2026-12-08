---
title: Architecture
description: Relay server architecture, connection lifecycle, and tunneling design.
sidebar:
  order: 2
---

## System Context Diagram

```
    +----------------+     +-------------------+     +----------------+
    |  Ingress Edge  |     |  bilbycast-relay  |     |  Egress Edge   |
    |  (NAT'd node)  +---->|                   |<----+  (NAT'd node)  |
    |                |QUIC |  QUIC :4433        |QUIC |                |
    |  e.g. camera   |TLS  |  REST :4480        |TLS  |  e.g. decoder  |
    +----------------+     +--------+----------+     +----------------+
                                    |  |
                              HTTP  |  | WebSocket
                            (REST)  |  | (stats/health/commands)
                                    v  v
                           +--------------------+
                           | bilbycast-manager   |
                           | (centralized mgmt)  |
                           | WS :8443            |
                           +--------------------+
```

The relay is a traffic forwarder that requires no configuration to run — edges connect, bind tunnels, and data flows. Optionally connects to bilbycast-manager via an outbound WebSocket for centralized monitoring. Supports optional security hardening: Bearer token auth for the REST API (`api_token`) and per-tunnel HMAC-SHA256 bind authentication (`authorize_tunnel`/`revoke_tunnel` commands from manager).

Multiple relays can run behind a load balancer. The only auth state is pre-authorized tunnel bind tokens (managed via WebSocket commands), stored in a lock-free DashMap.

## Internal Architecture

```
+===========================================================================+
|                          bilbycast-relay process                          |
|                                                                           |
|  tokio::select! { quic_server, udp_relay(:4434), rest_api, manager,       |
|                   SIGTERM/SIGINT }                                        |
|    — any ends it, after every edge is closed (§ Stopping, at most 2 s)    |
|                                                                           |
|  +----------------------------------+   +-----------------------------+  |
|  |        QUIC Server (:4433)       |   |     REST API (:4480)        |  |
|  |        server.rs                 |   |     api.rs (Axum)           |  |
|  |                                  |   |                             |  |
|  |  TLS 1.3 (rustls)               |   |  GET /health                |  |
|  |  ALPN: bilbycast-relay           |   |  GET /metrics (Prometheus)  |  |
|  |  Self-signed or user-provided    |   |  GET /api/v1/tunnels        |  |
|  |                                  |   |  GET /api/v1/edges          |  |
|  |                                  |   |  GET /api/v1/stats          |  |
|  |                                  |   |  GET /api/v1/udp-sessions   |  |
|  |                                  |   |  DELETE .../tunnels/{id}    |  |
|  |                                  |   |  DELETE .../udp-sessions/.. |  |
|  |  For each connection:            |   |  GETs public read-only;     |  |
|  |    tokio::spawn(session)         |   |  DELETEs fail-closed (auth) |  |
|  +----------------------------------+   +-----------------------------+  |
|                  |                                                        |
|                  v                                                        |
|  +===================================================================+   |
|  |                  Per-Session (session.rs)                          |   |
|  |                  tokio::select! { 3 concurrent loops }            |   |
|  |                                                                   |   |
|  |  +-------------------+ +-------------------+ +-----------------+  |   |
|  |  | Control Stream    | | Data Streams      | | Datagram Loop   |  |   |
|  |  | Loop              | | Loop              | | (UDP)           |  |   |
|  |  |                   | |                   | |                 |  |   |
|  |  | Hello/HelloAck    | | accept_bi()       | | read_datagram() |  |   |
|  |  | Identify (opt)    | | per-stream task:  | | 16-byte UUID    |  |   |
|  |  | TunnelBind/Unbind | |   StreamHeader    | | lookup peer     |  |   |
|  |  | Ping/Pong         | |   tokio::join!    | | send_datagram() |  |   |
|  |  | Unknown->ignore   | |   (bidir copy)   | | best-effort     |  |   |
|  |  | Edge sends Hello, | |   64KB buffers    | | 2MB buffers     |  |   |
|  |  | Identify, Bind.   | |                   | |                 |  |   |
|  |  +-------------------+ +-------------------+ +-----------------+  |   |
|  |                                                                   |   |
|  +===================================================================+   |
|                  |                          |                             |
|                  v                          v                             |
|  +-------------------------------+  +----------------------------+       |
|  |   TunnelRouter                |  |   SessionContext            |       |
|  |   tunnel_router.rs            |  |   (shared across sessions) |       |
|  |                               |  |                            |       |
|  |   DashMap<Uuid, TunnelState>  |  |   router: Arc<TunnelRouter>|       |
|  |   (lock-free)                 |  |   edge_connections:        |       |
|  |                               |  |     DashMap<String, Conn>  |       |
|  |   bind() -> Active|Waiting    |  |                            |       |
|  |   unbind() -> notify peer     |  |   No shared_secret.        |       |
|  |   route() -> peer or refused  |  |   Per-IP conn cap (64),    |       |
|  |   remove_edge() -> cleanup    |  |   per-conn tunnel cap (100)|       |
|  +-------------------------------+  +----------------------------+       |
|                  |                                                        |
|                  v                                                        |
|  +-------------------------------+                                       |
|  |   TunnelStats (stats.rs)      |                                       |
|  |   AtomicU64 counters          |                                       |
|  |                               |                                       |
|  |   bytes_ingress / egress      |                                       |
|  |   tcp_streams_total / active  |                                       |
|  |   udp_datagrams_total         |                                       |
|  +-------------------------------+                                       |
|                                                                          |
|  +-------------------------------+                                       |
|  |   Manager Client (optional)   |                                       |
|  |   manager/client.rs           |                                       |
|  |                               |                                       |
|  |   WebSocket -> manager :8443  |                                       |
|  |   Auth: reg_token / node creds|                                       |
|  |   Stats every 1s (tunnels,    |                                       |
|  |     edges, bandwidth)         |                                       |
|  |   Health every 15s            |                                       |
|  |   Commands: get_config,       |                                       |
|  |     disconnect_edge,          |                                       |
|  |     close_tunnel, list_*      |                                       |
|  +-------------------------------+                                       |
+===========================================================================+
```

## Connection Flow (Optional Bind Authentication)

```
  Edge Node                          Relay
  =========                          =====

  0. (Manager pre-authorizes) -----> authorize_tunnel { tunnel_id, ingress_token, egress_token }
                                     Store in authorized_tokens DashMap

  1. QUIC connect ------------------>
     (TLS 1.3 handshake)             Verify ALPN = "bilbycast-relay"
                                     Accept connection
                                     Assign connection_id (remote addr + counter)
                                     tokio::spawn(session)

  2. Open bi-stream (control) ------>
     Hello { protocol_version,       Respond with HelloAck { protocol_version,
       software_version } ---------->   software_version }
                          <---------   Log warning if versions differ
                                       (Old edges skip Hello — relay proceeds normally)

     [Optional] Identify { edge_id } ->  Store identity for topology correlation
     Send TunnelBind { id, dir,      Verify bind_token (if authorized):
       bind_token } --------------->   - If no auth registered: allow (backwards compat)
                                       - If auth registered: constant-time compare
                                       - If invalid/missing: reject with TunnelDown
                                     router.bind(tunnel_id, direction)
                                       if peer already bound:
                          <---------     TunnelReady to both edges
                                       else:
                          <---------     TunnelWaiting

  3a. TCP: Open bi-stream ---------->
      Send StreamHeader              Read header; reset if the sender
                                       holds no side of the tunnel
                                     Open bi-stream to peer
                                     Write StreamHeader to peer
                                     tokio::join!(
                                       ingress -> egress copy,
                                       egress -> ingress copy
                                     )

  3b. UDP: Send datagram ----------->
      [16B tunnel_id | payload]      Extract UUID; drop if the sender
                                       holds no side of the tunnel
                                     send_datagram() to peer
                                     (best-effort, drop on overflow)

  4. Disconnect -------------------->
                                     remove_edge() from router
                                     Notify peers: TunnelDown
                                     Cleanup all tunnel bindings
```

No Auth/AuthOk/AuthError exchange on the control stream. Tunnel bind authentication is inline via the `bind_token` field on `TunnelBind`. The manager pre-authorizes tunnels via WebSocket `authorize_tunnel` command before edges connect. If no authorization exists for a tunnel, unauthenticated bind is allowed (backwards compatible). The Hello/HelloAck exchange is optional — it provides version awareness but does not gate access. Unknown message types are gracefully ignored via `read_message_resilient()` (returns `ParsedMessage::Unknown` instead of a deserialization error).

## Who Holds a Side, and Who Is Told

A connection sends into a QUIC tunnel only while it holds one of its two sides, and only as that side. A side belongs to the connection that bound it last. A connection may have up to `max_tunnels_per_connection` (default 100) sides bound: each counts once however often it is bound, both sides of a tunnel count as two, and one taken over by a connection without its token counts on for the older one, which it can go back to (below).

Bind tokens can come after the binds they are for: after a relay restart the edges are back before the manager has registered the tokens again. With `require_bind_auth: false` any bind is taken meanwhile. The relay remembers which token each connection showed, and when the tokens come:

- a connection that showed the right one keeps its side, with no interruption;
- a side taken from a connection that showed the right one, by one that did not, goes back to it at once (`relay_unproven_holder_replaced`), also when the one that took it has left, or the tunnel is empty;
- any other holder keeps its side until an edge binds with the token. It may be an edge the manager could not reach to give it a new token, or one that has none.

A connection that another took the side from with the same token does not have it again: that is the same edge on a newer connection, or a clone of it.

The native-UDP plane does the same with an edge's next `Register`, so within 5 s: one that shows the registered token takes the slot from a holder that has not shown it, even while that holder's media would otherwise hold it.

What becomes of a tunnel is told to its edges on streams the relay opens:

| What happened | What the edge is told | What it does |
|---|---|---|
| its peer bound | `TunnelReady` | `ready` |
| its peer disconnected or unbound | `TunnelDown`, reason `peer disconnected` or `peer unbound` | `waiting`; keeps its connection and its bind, and is `ready` again when the peer is back |
| its own bind was removed (the manager's `close_tunnel`, `DELETE /api/v1/tunnels/{id}`), also if its side had been taken over | `TunnelDown`, any other reason | `down`; binds again on the same connection after 1 s, doubling to 60 s |
| another connection bound its side | nothing | nothing: it stays `ready`, and is not heard |

Edges up to v0.117.0 read these only while connecting: once up, such an edge stayed `ready` whatever became of its tunnel, and one whose side was removed did not bind it again until its connection ended or it was restarted. An unread message also used up one of the 256 streams the edge allows the relay; with none left the relay spent 5 s on each further one. Any relay release tells a newer edge, and there is no upgrade order.

## Stopping

On SIGTERM (systemd's stop, `KillSignal=SIGTERM`) or SIGINT a relay after v0.21.0 closes every edge's QUIC connection itself, with the application close code `CLOSE_SHUTTING_DOWN` (2) and the reason `relay shutting down`. New connections are refused from that moment, the REST API answers what it has been asked, and the process exits 0 once the closed connections are done with, or after 2 s (a request still open gets one more second at most), well inside the unit's `TimeoutStopSec=10` — 4 s at most whatever is still running. A stop takes a few round trips, and the whole 2 s when an edge was mid-handshake at the stop. Whatever else ends the relay (the QUIC server, the REST API or the manager link) goes through the same close. The sessions it closes raise nothing — no `Edge disconnected`, no `Tunnel down: edge disconnected`, and no `peer disconnected` to a peer whose own connection is closing too.

Up to v0.21.0 the relay listened for SIGINT alone, so SIGTERM killed it with every connection open. A relay draws new stateless-reset keys each start, so once restarted it could not tell an edge its connection had gone either, and every QUIC tunnel through it stayed down until the edges' 25 s idle timeout — a two-relay tunnel moved to its other relay only then.

What an edge does with the close is the edge's: one after v0.118.0 connects to a tunnel's other relay at once, or, with one relay, to this one after its usual second, and for 15 s takes this relay refusing it as its restart rather than an alarm ([A relay that stops](/edge/configuration/#redundant-relay-failover)). An older edge takes it as any other close and connects again about a second later, to this relay first. The code is not a message: `TUNNEL_PROTOCOL_VERSION` stays 2. Upgrade both edges of a two-relay tunnel together, since while they differ a restart of the relay the tunnel is on splits it for about 10 s, and under `require_bind_auth: true` upgrade edges up to v0.117.0 before the relays (below). An edge after v0.118.0 closes its own connections with the same code as it stops, which the relay treats as any other edge leaving.

Edges are now back within a second or two, which is before a restarted relay holds its bind tokens again (above). Under `require_bind_auth: true` it holds none until the manager has sent each tunnel's `authorize_tunnel` again, one tunnel at a time once the relay's link to it is up, and refuses an edge that binds first with `TunnelDown { reason: "bind authentication failed" }`, raising a Warning `Tunnel bind rejected: invalid token` for each such bind. An edge after v0.118.0 raises one Warning (`Tunnel bind refused by a relay that has just restarted`) and binds again every second until its token is back; an edge of v0.118.0 raises the Critical `Tunnel bind rejected by relay` and tries again after its doubling wait. Either way the tunnel is up within seconds of its token. An edge up to v0.117.0 does not read the refusal: it stays `connecting` until it is restarted, so under `require_bind_auth: true` upgrade such edges before the relays, the order the previous release already gives ([Upgrade order](/manager/ip-tunneling/#redundant-relay-failover)). Up to v0.21.0 the 25 s idle timeout hid this window: edges were rarely back before the tokens.

The native plain-UDP plane needs nothing: it holds no connection to close, and an edge after v0.117.0 that has a `Register` refused by a stopped relay sends its next ones every second, so it finds the relay again within a second of its return. Viewer distribution (if enabled) is not closed: its WHEP sessions, ingests and HTTP requests end with the process as before, and a browser's player connects again by its own back-off. The `bilbycast-portal` binary also stops on SIGTERM, answering the requests in flight for up to 2 s ([Portal — Upgrading](/relay/portal/#upgrading)).

## Tunnel State Machine

```
                  bind(ingress)
                  or bind(egress)
    +--------+   =================>   +---------+
    |        |                        |         |
    | (none) |                        | Waiting |
    |        |                        |         |
    +--------+                        +---------+
                                          |
                                          | bind(other side)
                                          v
                                      +--------+
                                      |        |
                                      | Active |-----> TunnelReady
                                      |        |      (sent to both)
                                      +--------+
                                       |      |
                           unbind() /  |      |  \ edge disconnect
                           one side    |      |    removes all tunnels
                                       v      v
                                   +-----------+
                                   |           |
                                   |  Cleanup  |-----> TunnelDown
                                   |           |      (sent to peer;
                                   +-----------+       to both sides
                                                       if removed)
```

## Data Flow: TCP Tunnel (Non-Blocking)

```
  Ingress Edge              Relay                    Egress Edge
  ============          ============                 ===========

  Local TCP conn                                     Local TCP conn
       |                                                  ^
       v                                                  |
  QUIC bi-stream -----> [Task A: read ingress]       QUIC bi-stream
  (StreamHeader)         write to egress peer ------>  (StreamHeader)
                         64KB async buffer
                                                          |
                        [Task B: read egress]             v
  QUIC bi-stream <-----  write to ingress peer <---- QUIC bi-stream
                         64KB async buffer

  Both Task A and Task B run concurrently via tokio::join!()
  Backpressure: write_all() awaits peer readiness (QUIC flow control)
```

## Data Flow: UDP Tunnel (Non-Blocking, Best-Effort)

```
  Ingress Edge              Relay                    Egress Edge
  ============          ============                 ===========

  Local UDP sock                                     Local UDP sock
       |                                                  ^
       v                                                  |
  QUIC datagram ------> [Datagram Loop]              QUIC datagram
  [16B UUID|payload]     Extract tunnel_id           [16B UUID|payload]
                         Lookup peer conn
                         send_datagram() ----------->
                         (2MB buffer, drop on full)

  No retransmission. No ordering. Fire-and-forget.
  Designed for SRT and real-time media at up to 10 Mbps.
```

## Native-UDP Relay Data Plane (no QUIC)

Alongside the QUIC server, the relay runs a **plain-UDP data plane**
(`udp_relay.rs`, default `:4434`, enabled by default). It is the carrier
for native SRT / RIST over relay and for individual bond legs — paths
whose inner protocol already runs its own ARQ + congestion control, so
wrapping them in QUIC would only add per-packet overhead and a competing
congestion controller.

```
  Edge A (NAT)            Relay (:4434, plain UDP)         Edge B (NAT)
  ===========            ========================          ===========

  Register(tunnel_id) -->  latch A's post-NAT src addr
                           into the tunnel's ingress slot
       (re-sent ~5s)
                                                  <-- Register(tunnel_id)
                           latch B's post-NAT src addr
                           into the egress slot

  [16B tunnel_id|AEAD] -->  lookup paired slot
                            forward payload VERBATIM ----> [16B tunnel_id|AEAD]
```

- **Source-address rendezvous**: both edges connect *outbound* and
  periodically send an authenticated `Register` control datagram
  (nil-UUID-prefixed); the relay latches each edge's post-NAT source
  address into the tunnel's ingress / egress slot. Because both ends dial
  out, a tunnel — and therefore a bond leg — works with **both ends
  behind NAT**.
- **Opaque forwarding**: media datagrams use the same
  `[16-byte tunnel_id][AEAD payload]` framing as the QUIC datagram path
  and are forwarded verbatim to the paired slot. The AEAD layer lives on
  the edges; the relay holds no media key and stays end-to-end opaque.
- **Idle reaping**: a session is reaped after ~30 s with no
  register / keepalive or data (edges re-register every ~5 s, tolerating
  a few missed keepalives across a cellular / satellite handover).
- **Non-fatal bind**: if the `:4434` socket can't bind, the relay logs,
  drops the `udp-relay` capability, and continues QUIC-only.

There is no "bond bridge" anywhere in the relay — a relayed bond leg is
just one of these native-UDP tunnels, and all bond aggregation /
recovery stays end-to-end between the edges.

## Security Layers

```
  +---------------------------------------------------------------+
  | Layer 1: End-to-End Encryption (Edge Level)                    |
  |   - ChaCha20-Poly1305 between edges                           |
  |   - Relay sees only encrypted ciphertext                      |
  |   - Relay cannot inspect or modify tunnel payloads             |
  +---------------------------------------------------------------+
  | Layer 2: Transport Security (QUIC + TLS 1.3)                  |
  |   - All traffic encrypted in transit (rustls)                  |
  |   - ALPN enforcement prevents protocol downgrade               |
  |   - Optional user-provided certificates for production         |
  +---------------------------------------------------------------+
  | Layer 3: Tunnel Bind Authentication (Optional)                 |
  |   - Manager pre-authorizes tunnels via authorize_tunnel cmd    |
  |   - Edges include HMAC-SHA256 bind_token in TunnelBind         |
  |   - Constant-time comparison prevents timing attacks           |
  |   - Unauthenticated bind allowed if no auth registered         |
  +---------------------------------------------------------------+
  | Layer 4: REST API Authentication (Optional)                    |
  |   - Bearer token auth via api_token config field               |
  |   - /health always public; other endpoints require token       |
  |   - Prevents unauthorized topology/tunnel enumeration          |
  +---------------------------------------------------------------+
  | Layer 5: Tunnel Isolation                                      |
  |   - Tunnel IDs must be valid UUIDs (v4 random)                 |
  |   - Brute-force discovery infeasible (2^122 search space)      |
  |   - Data taken only from a connection bound to the tunnel, and |
  |     routed only to the bound peer (ingress <-> egress)         |
  |   - No cross-tunnel data leakage possible via TunnelRouter     |
  +---------------------------------------------------------------+
  | Layer 6: Resource Protection                                   |
  |   - Max 1024 concurrent bi-streams per connection              |
  |   - Max 256 uni-streams per connection                         |
  |   - 5-second keep-alive detects and cleans dead connections    |
  +---------------------------------------------------------------+
```

Security is defense-in-depth: end-to-end encryption protects payload confidentiality, optional bind authentication prevents unauthorized tunnel hijacking, and optional API auth prevents topology enumeration.

## Non-Blocking Concurrency Model

```
  tokio runtime (multi-threaded)
  |
  +-- QUIC Server task (server.rs)
  |     |
  |     +-- Session task per edge (session.rs) -- tokio::spawn
  |           |
  |           +-- Control loop -------- sequential message processing
  |           +-- Data stream loop ---- tokio::spawn per bi-stream
  |           |     |
  |           |     +-- TCP forward --- tokio::join!(read/write, write/read)
  |           |
  |           +-- Datagram loop ------- inline forwarding (non-blocking send)
  |
  +-- Native-UDP relay task (udp_relay.rs, :4434) -- plain-UDP data plane
  |
  +-- REST API task (api.rs) ---- Axum with shared Arc<SessionContext>
  |
  +-- Manager client task (manager/client.rs) -- optional outbound WebSocket
  |
  +-- SIGTERM / SIGINT ---------- close every edge, then exit (§ Stopping)

  Zero locks:
    - DashMap for concurrent maps (lock-free sharded HashMap)
    - AtomicU64 for stats counters
    - Arc for shared ownership
    - No Mutex, no RwLock anywhere
```
