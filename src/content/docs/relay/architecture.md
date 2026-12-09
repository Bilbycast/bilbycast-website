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

Bind tokens can come after the binds they are for: after a relay restart the edges are back before the manager has registered the tokens again. With `require_bind_auth: false` any bind is taken meanwhile; with `true` and a manager, a relay after v0.21.0 holds it for them ([Binds held for their tokens](#binds-held-for-their-tokens)). The relay remembers which token each connection showed, and when the tokens come:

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

Up to v0.21.0 the relay listened for SIGINT alone, so SIGTERM killed it with every connection open. It drew new stateless-reset keys each start, so once restarted it could not tell an edge its connection had gone either, and every QUIC tunnel through it stayed down until the edges' 25 s idle timeout — a two-relay tunnel moved to its other relay only then. A relay that is killed still closes nothing; what tells its edges then is [A relay that did not stop](#a-relay-that-did-not-stop), below.

What an edge does with the close is the edge's: one after v0.118.0 connects to a tunnel's other relay at once, or, with one relay, to this one after its usual second, and for 15 s takes this relay refusing it as its restart rather than an alarm ([A relay that stops](/edge/configuration/#redundant-relay-failover)). An older edge takes it as any other close and connects again about a second later, to this relay first. The code is not a message: `TUNNEL_PROTOCOL_VERSION` stays 2. Upgrade both edges of a two-relay tunnel together, since while they differ a restart of the relay the tunnel is on splits it for about 10 s; upgrading the edges before the relays avoids the split altogether. An edge after v0.118.0 closes its own connections with the same code as it stops, which the relay treats as any other edge leaving.

Edges are now back within a second or two, which is before a restarted relay holds its bind tokens again (above). Under `require_bind_auth: true` it holds none until the manager has sent each tunnel's `authorize_tunnel` again, which it does once the relay's link to it is up — and the relay's QUIC listener is up before that link has even dialled. So a relay after v0.21.0 with a manager **holds** the bind of a tunnel it has no tokens for, rather than refuse it, for as long as the manager may still send them ([Binds held for their tokens](#binds-held-for-their-tokens), below): the bind is answered when the tunnel's authorization comes, checked against it as any bind is, and the tunnel is up within a round trip of it, with no warning, on every edge release. Only if the authorization has not come by the time binds are held no more — 30 s after the relay authenticated with the manager, 60 s after its start while it has not, and 12 s after the bind at least — is the bind refused as before, with `TunnelDown { reason: "bind authentication failed" }` and a Warning `Tunnel bind rejected: invalid token`. What an edge does with the refusal depends on its release:

| Edge | On the refusal |
|---|---|
| after v0.118.0 | it comes past the 15 s the edge takes as the relay's restart, so as any refusal: a Critical `Tunnel bind rejected by relay` once, and the tunnel's other relay, or with one relay this one again after its doubling wait. Within those 15 s (a bind the relay had no room to hold) it is one Warning (`Tunnel bind refused by a relay that has just restarted`) and a bind every second |
| v0.118.0 | a Critical `Tunnel bind rejected by relay`, and at once the tunnel's other relay; with one relay, this one again after its doubling wait (1, 2, 4 s and on, to 60 s) |
| up to v0.117.0 | nothing: it does not read the refusal, raises no event and tries no other relay. The tunnel stays `connecting` on this relay until that connection ends — an edge restart, the manager's `disconnect_edge`, or this relay's next stop |

The authorization comes in time unless the manager cannot be reached within a minute of the relay's start, no longer has the tunnel (it was deleted while the relay was down), or sends several hundred tunnels' authorizations one at a time over a long round trip: a manager after v0.93.0 sends a relay sixteen at a time, an older one each only once the last is answered, and about 500 tunnels at a 50 ms round trip fill the 30 s. Up to v0.21.0 a strict relay refused every such bind at once, which the edges' 25 s idle timeout hid: they were rarely back before the tokens. Nothing needs upgrading first for the hold, which works with every edge and manager release, but upgrade the manager before a strict relay with several hundred tunnels far from it.

The native plain-UDP plane needs nothing: it holds no connection to close, and an edge after v0.117.0 that has a `Register` refused by a stopped relay sends its next ones every second, so it finds the relay again within a second of its return. Viewer distribution (if enabled) closes what it holds within the same bound: every WHEP viewer, WHIP publisher and cascade pull is sent an RTCP BYE and a DTLS close_notify, so a player, a publisher or a cascade's upstream relay ends its session at once and comes back by its own back-off, rather than when ICE gives up on the relay some 30 s later; every QUIC ES ingest connection is closed with `CLOSE_SHUTTING_DOWN`, as an edge's is; and the HTTP listeners stop accepting and answer what they have been asked. The stop raises no `Viewer-distribution subsystem stopped` Critical. When distribution stops on its own while the relay runs, its ES ingest connections are closed with code 0 and the reason `distribution stopped` instead, since it is not coming back until the relay is restarted. Up to v0.21.0 distribution ended with the process, unannounced. The `bilbycast-portal` binary also stops on SIGTERM, answering the requests in flight for up to 2 s ([Portal — Upgrading](/relay/portal/#upgrading)).

### A relay that did not stop

A relay that is killed — SIGKILL, the OOM killer, a crash, a power cut — closes nothing. After v0.21.0 what tells an edge then is the restarted relay: the edge's next packet on its old connection reaches an endpoint that holds no such connection, which answers with a QUIC stateless reset (RFC 9000 §10.3), and the connection ends on the edge at once. For that the stateless-reset and connection-ID keys must outlive the process, so a relay derives both with HKDF-SHA256 from the node secret it keeps in its config file (`manager.node_secret`, whether or not the manager link is enabled) and from the address each endpoint is bound to — one set per endpoint, the IPv4 and IPv6 listeners on `:4433` and the distribution ingest on `:4486`, so that none answers for another's connections. Nothing new is stored and nothing is configured. The restarted relay answers every such packet, without quinn's default 20 ms spacing between resets: after a crash every tunnel's probes arrive together, and on loopback 64 edges were all reset within 5 ms with no spacing, where with 1 ms they took up to 7.6 s. A reset goes only to a connection ID carrying the key's signature, but that keeps nobody from drawing resets: any client is handed such an ID in the answer to its handshake, and once that connection is gone every packet carrying the ID draws a reset to whatever source address the packet bears, after a restart too. What makes answering every one safe is that a reset is always smaller than the packet that drew it, so it amplifies nothing and a loop of resets dies out; what the relay gives up is quinn's bound of 50 resets a second on such traffic.

A relay with no node secret (never registered, or run without a manager) draws random keys each start, as every relay did up to v0.21.0, whose edges waited out their 25 s idle timeout after a crash. The keys change, and the next start goes without the reset, when the relay first registers, when the manager rotates its secret, and when a listener moves to another address. The restart onto this release resets nothing, because the binary it replaces drew random keys, so nothing needs upgrading first.

A reset is not `CLOSE_SHUTTING_DOWN`. An edge takes it as any lost connection (`relay_stopping: false` on its `Tunnel disconnected from relay` Warning) and connects again after its usual second, to this relay whatever other relay its tunnel has, and an edge after v0.118.0 opens no 15 s restart window for it. A start after a kill holds binds as any start does — the hold is opened, and the keys derived from the config file, before the QUIC listener is up — so under `require_bind_auth: true` with a manager every edge release comes back when its authorization arrives, an edge up to v0.117.0 included. Only a refusal differs from a stop's: an edge after v0.118.0 raises its Critical `Tunnel bind rejected by relay` even within 15 s. A kill splits no two-relay tunnel: both its edges come back to this relay and wait there for the authorization. When it does not come, they reach the other relay only once the hold has run out and an edge from v0.118.0 on has read the refusal — up to 60 s after the start while the manager cannot be reached.

### Binds held for their tokens

A relay after v0.21.0 whose `require_bind_auth` is on and that has a manager to send it its tokens (`manager.enabled`) holds binds from its start — every start, one after a kill included — until 30 s after it first authenticates with the manager, or 60 s after the start while it has not; a manager link that authenticates later, or again, opens nothing. A relay with no manager holds nothing, since nothing would send the tokens, and neither does one that takes binds without them.

Only the want of any tokens is waited out. A bind of a tunnel the relay has tokens for is answered at once, and refused at once if it does not show its side's. A held bind waits on its connection for its tunnel's `authorize_tunnel`, or for its hold to run out, and is then answered as any bind is; meanwhile the connection is served as before — its pings, its other binds and its data. A held bind goes unanswered, its place given back, when its side is unbound or bound again on its connection, and when the connection ends. The place is given back as the bind is let go, so a bind of the same side again takes the room the older one had, and is held even on an address or a relay that is full.

How long a bind is held is what its edge waits for. A connection's first bind of a side is held until binds are held no more, and 12 s at least: every edge release waits for that answer without a limit, and an edge up to v0.117.0 never reads a refusal, so a hold that ended sooner would strand it while the tokens are still on their way. None is held past the later of 90 s after the start and 12 s after it was asked for. A bind of a side its connection has had answered, or has unbound, is held 12 s at most, since an edge from v0.118.0 on gives that answer up after 15 s.

At most 4096 binds are held on the relay, 16 on one connection, and on one address as many as it may have connections (`max_connections_per_ip`, default 64): an edge binds one tunnel on each connection, so the address's share holds all of an address's edges. A bind past any of the three is refused at once, as before, and the relay raises a Warning `Tunnel bind not held for its tokens: no room` (error code `relay_dos_suspect`, at most one in 10 s), since otherwise somebody who filled the room would be seen only in the refusals of the edges it kept out. A held bind counts against `max_tunnels_per_connection` as a bound side does. None of the bounds is configuration of its own.

The native plain-UDP plane holds nothing. Its refusal is silence (a `Register` that fails its token gets no `Ack`), which no edge takes as final: each sends its `Register` again every 5 s, or every second while it searches, so its slot is latched at the first one after the tokens.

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
  | Layer 4: REST API Authentication                               |
  |   - Bearer token auth via api_token (installer generates one)  |
  |   - /health always public; other endpoints require token       |
  |   - No token: tunnel ids and edge addresses only on the host   |
  |     (listings 403 off it; /metrics drops per-tunnel series)    |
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
