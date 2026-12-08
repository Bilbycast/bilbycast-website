---
title: IP Tunneling
description: Tunnel configuration and end-to-end encryption via bilbycast-manager.
sidebar:
  order: 4
---

## Overview

Bilbycast provides IP tunneling to transport UDP and TCP data between edge nodes at different locations when they cannot communicate directly (e.g., both behind NAT firewalls). This is essential for remote broadcast production where venue equipment needs to send/receive data to/from a production hub.

A tunnel rides one of two carriers, chosen per tunnel:

- **QUIC carrier** (default) — TCP traffic over QUIC streams, UDP traffic over QUIC datagrams, all under TLS 1.3.
- **Native-UDP carrier** (`transport: "udp"`, UDP tunnels only) — a plain-UDP path with no QUIC. Use it for native SRT / RIST over a relay, and for individual **bond legs** carried over a relay: SRT/RIST/bonding already run their own ARQ and congestion control, so wrapping them in QUIC just adds per-packet overhead and a second congestion controller that fights theirs.

Either way, data is additionally encrypted end-to-end between edge nodes with authenticated encryption, using per-tunnel keys generated and distributed by the manager. Relay servers are **generic, opaque per-path forwarders** — they pair the two ends of each path by tunnel ID and forward `[tunnel_id][ciphertext]` verbatim. They never see plaintext, never terminate or combine the streams they carry, never hold long-lived credentials, and security does not depend on their integrity.

## Architecture

```
┌──────────────────────┐          ┌─────────────────┐          ┌──────────────────────┐
│   Venue (NAT)        │          │  bilbycast-relay │          │   Hub (NAT)          │
│                      │          │  (public server) │          │                      │
│  Camera/Encoder      │          │                  │          │  Decoder/Playout     │
│    ↓ SRT/UDP         │   QUIC   │                  │   QUIC   │    ↑ SRT/UDP         │
│  bilbycast-edge  ────┼─────────→│   Tunnel Router  │←─────────┼── bilbycast-edge     │
│  (ingress tunnel)    │   TLS    │                  │   TLS    │  (egress tunnel)     │
│                      │   1.3    │                  │   1.3    │                      │
└──────────────────────┘          └─────────────────┘          └──────────────────────┘
```

## Tunnel Modes

### Relay Mode (both nodes behind NAT)

Use when **both** edge nodes are behind NAT firewalls and cannot accept inbound connections. Traffic flows through a `bilbycast-relay` server deployed on a public cloud instance.

- Both edges connect outbound to the relay.
- The relay pairs tunnel endpoints by tunnel ID and forwards data bidirectionally.
- TCP traffic is carried reliably; UDP traffic is carried as unreliable datagrams for low latency.
- All traffic is encrypted end-to-end between the edges.

**When to use:** Most remote production scenarios where both venue and hub networks use NAT.

### Direct Mode (one node has public IP)

Use when **one** edge node has a public IP address or an open firewall port. The other edge connects directly without needing a relay.

- One edge listens; the other connects.
- Same forwarding and encryption model as relay mode, without the relay hop.
- Lower latency.

**When to use:** When the hub (or venue) has a public IP or the network admin can open a firewall port.

## Configuring Tunnels

### Via the Manager UI

#### Creating a tunnel with an SRT flow

1. Navigate to the **Node Configuration** page for your source (ingress) node.
2. Click **New Flow** to create an SRT flow.
3. In the **Output** section, select **SRT** as the output type.
4. Under **NAT Tunnel**, select:
   - **Via Relay Tunnel** if both nodes are behind NAT
   - **Via Direct Tunnel** if one node has a public IP
5. Fill in the tunnel configuration:
   - **Tunnel Name**: A descriptive name (e.g., "venue-to-hub-srt")
   - **Destination Node**: Select the receiving edge node
   - **Ingress Port**: Local port on the source edge that the encoder connects to
   - **Egress Forward Address**: Local address on the destination edge to forward to (e.g., `127.0.0.1:9000`)
   - **Relay Server Address** (relay mode only): The bilbycast-relay server address (e.g., `relay.example.com:4433`)
   - (Optional) **Backup Relay Server**: A second relay address for automatic failover
6. The SRT output remote address will automatically be set to the tunnel's local endpoint.

#### Viewing tunnel status

- Flow cards on the **Node Detail** page show an amber **Tunnel** badge when a tunnel is in use.
- The outputs table shows **[Tunnel: relay]** or **[Tunnel: direct]** next to tunneled outputs.
- The SMPTE 2022-7 redundancy badge (blue **2022-7**) is shown independently of tunnel status.

### Via the REST API

Tunnels can also be managed programmatically under `/api/v1/tunnels` and `/api/v1/nodes/{node_id}/tunnels`. Request and response schemas are provided to commercial licensees and integration partners under NDA.

## SRT over Tunnel — Quick Start

This is the most common use case: transporting an SRT stream between two edge nodes that are both behind NAT.

1. **Deploy `bilbycast-relay`** on a cloud server with a public IP. The relay is stateless and requires no configuration:

   ```bash
   bilbycast-relay
   ```

   Optionally specify listen addresses:

   ```bash
   bilbycast-relay --quic-addr 0.0.0.0:4433 --api-addr 0.0.0.0:4480
   ```

2. **Create the tunnel** via the Manager UI (recommended) or REST API, pointing at the relay address.

3. **Configure SRT flows:**
   - **Venue edge (ingress):** SRT Output → Mode: Caller, Remote Address: `127.0.0.1:9000`. The edge's tunnel subsystem picks up the traffic and sends it through the relay.
   - **Hub edge (egress):** SRT Input → Mode: Listener, Local Address: `127.0.0.1:9000`. The edge's tunnel subsystem delivers traffic locally.

4. **Verify:** look for the amber **Tunnel** badge on the flow card in the Manager UI.

## Per-tunnel uplink (NIC) pinning

A native-UDP tunnel can be pinned to a specific uplink so it leaves a chosen interface regardless of the host routing table — the same mechanism the [multi-path bond](/edge/bonding/) uses for its legs. This is what lets several tunnels (or bond legs) sharing one destination each go out their own modem instead of collapsing onto the default route. Three optional fields on the tunnel (UDP carrier only — ignored on the QUIC carrier):

| Field | Meaning |
|---|---|
| `interface` | NIC name (e.g. `wwan0`, `eth0`). Pins egress via `SO_BINDTODEVICE`, with an automatic unprivileged `IP_UNICAST_IF` fallback when the edge lacks `CAP_NET_RAW`. **Interface-mode** path selection — the simplest, for a host with one NIC per uplink. |
| `source` | Source IP (or `ip/prefix`) the tunnel socket binds to. On its own it pins the egress source IP; in gateway mode it also keys the policy route. |
| `gateway` | **Gateway-mode** next-hop (router) this tunnel egresses through. Requires `source` (and `interface`). The edge programs a dedicated `from <source>` policy route via the gateway, so several tunnels on one NIC each leave through their own router (the dumb-switch / single-NIC topology). Best-effort. |

For the full NIC-pinning rationale (capability grants, the unprivileged fallback, and the policy-routing alternative), see [Bonding Network Setup](/edge/bonding-network-setup/) and [Cellular Modem Bonding Path](/edge/bonding-cellular-modem/).

## Carrying bond legs over a relay

A [multi-path bond](/edge/bonding/) leg can run direct or over a relay, independently per leg. A relayed leg is just a native-UDP tunnel loopback-bridged onto the leg, so the bond's ARQ / FEC / reordering / capacity scheduling all run end-to-end edge↔edge and the relay forwards it opaquely — there is no "bond bridge". Because each relayed leg is its own outbound tunnel, a bond can work with **both ends behind NAT** (a direct bonded leg is asymmetric — the destination must be reachable). Provision per-leg relay routing from the **Bonded-Link wizard** or the **Tunnels** page; see [Bonding over a relay](/edge/bonding/#bonding-over-a-relay-per-leg).

One tuning note for relayed legs: the bonded output's `path_mtu` (the datagram MTU-fit re-chunker that keeps a big datagram from IP-fragmenting and dropping wholesale on a cellular / low-MTU leg) automatically subtracts the relay's extra native-UDP tunnel framing — 16 B, or 44 B when the leg isn't bond-encrypted — from each datagram's TS-payload budget, on top of the usual IP/UDP and bond-header overhead. So set `path_mtu` to the measured physical path MTU of the constrained leg exactly as you would for a direct leg; a relayed leg simply carries a slightly smaller TS payload per datagram at the same `path_mtu`. See the bonded output's `path_mtu` field on the [Bonding](/edge/bonding/) page.

## Node Network Type

Each node can be tagged with a network type to help the Manager UI suggest tunnels:

| Network Type | Description | Tunnel Needed? |
|---|---|---|
| `nat` (default) | Node is behind a NAT firewall | Yes, if communicating with another NAT node |
| `public` | Node has a public IP address | Direct mode possible, or no tunnel needed |
| `unknown` | Network type not determined | UI will suggest checking |

## Redundant Relay Failover

A relay-mode tunnel can carry a primary and a backup relay. When the primary becomes unreachable for an edge, that edge reconnects via the backup, and its peer follows it there. When the primary recovers for both edges and its measured path quality is acceptable, the tunnel goes back to it and stays up through that. Events are emitted on every failover and failback so the Manager UI can surface the active leg. On the QUIC carrier this needs edges after v0.117.0 (an older edge fails back alone and does not follow its peer). On the native-UDP carrier, a native SRT/RIST tunnel or a relayed bond leg, it needs edges after v0.117.0 and relays after v0.20.0: with an older relay the tunnel changes relay only when its relay stops answering and never returns, and with one older edge the upgraded edge follows it but the pair does not return to the primary. When the carrier is native UDP and a backup relay is picked, the New Tunnel modal names any of the four nodes that runs an older release. The tunnel can still be created.

A relay after v0.21.0 that is stopped or restarted closes its QUIC tunnels itself, saying it stops, and edges after v0.118.0 move such a tunnel to its other relay at once rather than after their 25 s idle timeout; with a single relay they are back on it within a second or two of its return ([A relay that stops](/edge/configuration/#redundant-relay-failover)). **Upgrade both edges of a two-relay tunnel together**: while only one is after v0.118.0, a restart of the relay the tunnel is on splits it for about 10 s. A relay after v0.21.0 that has registered and is killed or crashes resets its edges' QUIC connections once it is back, so they return at once then too. Edges are back on a restarted relay before the manager has re-sent their bind tokens; a relay after v0.21.0 with `require_bind_auth: true` holds such a bind until the token comes (until 30 s after it authenticates with the manager, 60 s after its start while it has not) and answers it then, so every edge release comes back, one up to v0.117.0, which does not read a refused bind, included. The manager re-sends a reconnected relay's bind authorizations, a tunnel's and a Bonded Link service's alike, sixteen at a time after v0.93.0, where an older manager sent them one at a time and filled that 30 s at about 500 tunnels 50 ms away: upgrade the manager before a strict relay with several hundred tunnels far from it.

**Upgrade order.** Every manager instance, then the edges, then the relays one at a time. The edges go before the relays because a relay restart under an edge up to v0.117.0 can leave a native-UDP tunnel or bond leg with a backup relay with its two edges on different relays, carrying nothing, and an upgraded edge rides a relay restart out. The manager goes before the edges for output on/off, and can go before the relays because it moves a viewer-distribution relay off the shared key only once every such relay says it keeps the old key beside its own ([one key per relay](/relay/viewer-distribution/#one-key-per-relay-and-one-group-per-stream-name)): it waits for them.

This is not a *hitless* switchover — there is a short gap on the tunneled flow during failover. For hitless redundancy within a flow, use SMPTE 2022-7 dual-leg or SRT bonding end-to-end; tunnel-level redundancy only protects against the loss of a relay, or of an edge's path to one, not network-path jitter.

Detection windows, failover budgets, and failback thresholds are tuned for mobile/Starlink links and are documented in full in the commercial operator guide.

Single-relay tunnels (no backup) have no alternate path: the edge keeps trying the same relay until it and the peer are there.

## Security

- **End-to-end encryption** between edge nodes using authenticated encryption with per-tunnel keys generated by the manager and stored encrypted at rest.
- **Opaque relay**: the relay forwards traffic by tunnel UUID and holds no key that can decrypt or forge it. Opaque is not the same as unauthenticated — see the next bullet.
- **Per-tunnel bind authentication**: the manager mints a random bind secret per tunnel, stores it encrypted at rest, and registers per-direction bind tokens on the relay with `authorize_tunnel` (HMAC-SHA256 over `{tunnel_id}:{direction}`, hex-encoded, compared in constant time). Both carriers enforce it — the QUIC bind and the native-UDP register — so a bind that presents no token, or the token for the other direction, is refused. Set `require_bind_auth: true` on the relay to *also* fail closed for tunnels the manager has never authorized; the default (`false`) fails open for those only. Rotate a tunnel's secret with `POST /api/v1/tunnels/{id}/rotate-bind-secret`.
- **Tunnel ID security**: tunnel IDs are random 128-bit UUIDs. Knowledge of a UUID alone does not grant access — a leaked UUID still cannot claim an endpoint without the matching bind token.
- **Relay access controls**: the relay's REST API takes an optional Bearer `api_token` (32–128 chars) that guards every endpoint except `/health`, with the destructive delete routes refusing to run at all until it is configured. QUIC connections and native-UDP sessions are additionally capped per source IP.
- **Transport-level TLS 1.3** between each edge and the relay on the **QUIC carrier**. The **native-UDP carrier** has no transport TLS — its confidentiality rests entirely on the edge-to-edge authenticated encryption above (the relay still only ever sees ciphertext).
- **Defense-in-depth**: when using SRT over a tunnel, SRT's own encryption provides an additional layer.

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| Tunnel stays "pending" | Edges not connected to relay | Check relay address and firewall rules for QUIC (UDP port 4433) |
| High latency through relay | Relay server geographically distant | Deploy relay closer to the midpoint between venue and hub |
| Intermittent drops | Network stability | Check underlying link quality; QUIC sends regular keepalives |
| Decryption errors | Mismatched tunnel key | Ensure both edges received the same key from the manager |
| "peer doesn't support any known protocol" | Version mismatch | Ensure edge and relay are on compatible versions |
