---
title: NMOS
description: AMWA NMOS support — IS-04 Node API, IS-05 Connection Management, IS-08 Audio Channel Mapping, BCP-004 Receiver Capabilities, mDNS-SD discovery, and an opt-in IS-04 registration client.
sidebar:
  order: 7
---

bilbycast-edge implements the broadcast-audio, broadcast-data, and
uncompressed-video subsets of the AMWA NMOS specifications:

| Spec | Endpoint | Coverage |
|------|----------|----------|
| IS-04 v1.3 | `/x-nmos/node/v1.3/` | self, devices, sources, flows, senders, receivers |
| IS-04 v1.3 registration client | outbound to a registry's `/x-nmos/registration/v1.3/` | optional, opt-in via the `nmos_registration` config block — see below |
| IS-05 v1.1 | `/x-nmos/connection/v1.1/` | single sender/receiver staged + active + transporttype + constraints |
| IS-08 v1.0 | `/x-nmos/channelmapping/v1.0/` | io, map/active, map/staged, map/activate (active map persists to disk) |
| BCP-004 | embedded in IS-04 receiver caps | constraint_sets for ST 2110 audio, data, and video inputs |
| mDNS-SD | `_nmos-node._tcp` | best-effort registration via the `mdns-sd` crate |

**Known gap**: IS-04 sender resources are published with an empty
`manifest_href` and an empty `interface_bindings` list — nothing in the
node ever fills either field. A controller therefore gets no transport
file (SDP) and no NIC binding, so the usual "connect this sender to that
receiver" flow has nothing to hand the receiver — and the receiver's
staged `PATCH` body has no `transport_file` field to accept one either.
Activating a sender or receiver with explicit transport parameters is
unaffected; see **IS-05 activation refusals** below.

## Format detection

Each flow's input is classified at IS-04 list time:

- `InputConfig::St2110_30` / `St2110_31` → `urn:x-nmos:format:audio`
- `InputConfig::St2110_40` → `urn:x-nmos:format:data`
- `InputConfig::St2110_20` / `St2110_23` → `urn:x-nmos:format:video`
- everything else → `urn:x-nmos:format:mux`

The same classifier drives the receiver `caps` block:

- **Audio receivers** advertise BCP-004 constraint sets keyed by
  `urn:x-nmos:cap:format:*` URNs (sample_rate, channel_count,
  sample_depth).
- **Data receivers** (ST 2110-40) advertise
  `media_types: ["video/smpte291"]`.
- **Video receivers** (ST 2110-20 / -23) advertise
  `media_types: ["video/raw"]` with BCP-004 constraints:
  `urn:x-nmos:cap:format:color_sampling` (`YCbCr-4:2:2`),
  `component_depth` (8 or 10), `frame_width` / `frame_height` (the
  configured resolution), and `grain_rate` (the configured frame rate).

NMOS controllers use these constraint sets to reject incompatible
senders before activation.

## BCP-004 receiver capabilities

```json
{
  "caps": {
    "media_types": ["audio/L16", "audio/L24"],
    "constraint_sets": [{
      "urn:x-nmos:cap:format:media_type": { "enum": ["audio/L16", "audio/L24"] },
      "urn:x-nmos:cap:format:sample_rate": { "enum": [{ "numerator": 48000 }] },
      "urn:x-nmos:cap:format:channel_count": { "enum": [2] },
      "urn:x-nmos:cap:format:sample_depth": { "enum": [24] }
    }]
  }
}
```

ST 2110-40 receivers advertise `media_types: ["video/smpte291"]`.
Non-ST-2110 receivers continue to advertise the historical
`video/MP2T` shape so existing NMOS controllers don't break.

## PTP clocks

When any flow on the node sets `clock_domain`, the IS-04 `/self`
resource includes a single PTP clock entry (`name: "clk0"`,
`ref_type: "ptp"`). Sources whose flow has `clock_domain` set
reference this clock by name. The `locked` field is reported as `false`
until live PTP integration lands; the manager UI uses
`FlowStats.ptp_state.lock_state` for the real view — see
[ST 2110](/edge/st2110/#ptp-integration) for the PTP architecture.

## IS-05 activation refusals

A `PATCH` to `/single/senders/{id}/staged` or
`/single/receivers/{id}/staged` carrying `activation.mode:
"activate_immediate"` is validated **before** the runtime is touched.
The patched entity runs through the same `validate_output` /
`validate_input_definition` checks a config push would face, then a
cross-entity check rejects a rewritten local port that would collide
with another input, output or tunnel on this node. Either failure
returns `400 Bad Request` and the running flow is left alone — a
controller that stages `"not-an-ip:5004"` as `destination_ip` cannot
seed a config that refuses to boot.

IS-05 has no error body for this, so the reason is only visible on the
node that refused it: a Warning event on category `nmos` with
`details.error_code: "invalid_transport_params"`, alongside
`subsystem: "is-05"`, `action: "sender_activation_refused"` or
`"receiver_activation_refused"`, `resource_id`, `entity_id` and the
validator's `error` string.

An accepted receiver activation restarts the flow from the configuration as
it stands once the old run has stopped, so a PID-bus plan swap saved during
the restart is never left beside a flow running another plan. If the flow
no longer resolves after the change, the activation reports the failure — a
Critical `nmos` event (`action: "receiver_activation_failed"`) and HTTP 500
— as a failed restart does. Up to and including v0.116.0 such an
activation left the flow stopped and raised an "activated" event.

## IS-08 audio channel mapping

The IS-08 endpoints expose every ST 2110-30/-31 audio input and output
under `/io`. The active map is persisted to
`<config_dir>/nmos_channel_map.json` (next to `config.json`) and
reloaded on startup. Both staged and active maps support the standard
PUT/POST + activate workflow.

Bilbycast does not currently re-route channels internally — the map is
a passthrough — but the endpoints exist so external NMOS controllers
can stage and activate maps and the manager UI can render the channel
layout.

**Bounds**: at most 1024 outputs per map, at most 64 channels per
output. Controllers exceeding these limits receive a
`413 PAYLOAD_TOO_LARGE` response.

## Where the node says its API is

The IS-04 node resource names the Node API twice: `href`, one URL, and
`api.endpoints`, one `{host, port, protocol}` entry per address.
`GET /x-nmos/node/v1.3/self` and the [registration client](#registration-client-push-to-an-nmos-registry)
build it with the same function, so the two cannot disagree, from the
addresses the API server listens on: its bind list as it was bound at
start (`server.listen_addrs`, else `server.listen_addr`, after any
`--bind` / `--bind-addrs` override), `server.listen_port`, and `https`
when `server.tls` is set on a build with the `tls` feature, `http`
otherwise.

| API bind address | Endpoints |
|---|---|
| `0.0.0.0` | every IPv4 address of every interface that is up |
| `[::]` | every IPv6 address of every interface that is up, except link-local (`fe80::/10`) addresses |
| any other address, loopback included | that address |

A loopback address (`127.0.0.0/8`, `::1`) is left out whenever any other
address is listed, since a controller on another host cannot use it: a
bind of `127.0.0.1` and `0.0.0.0` names the LAN addresses alone, and
only a bind to loopback alone, such as the default `127.0.0.1` and
`[::1]`, names loopback. The source address of the host's default route,
IPv4 then IPv6, comes first when it is among them, and `href` names the
first entry (an IPv6 address in brackets). Unlike the mDNS record below,
the endpoints take in addresses on point-to-point links, since a
controller can reach the API across a VPN. Should the host's interfaces
not be listable, a wildcard bind names the source address of its
family's default route, and without one its family's loopback address.
The addresses are looked up on the host each time: on every `GET /self`,
and at every registration heartbeat.

The listeners are never rebound, so a change to the `server` block (a
manager push, `PUT /api/v1/config`, the setup wizard) lands on the next
restart, and until then the node goes on naming where it listens, not
what its config now says. Each listener logs
`Edge API server listening on <address>:<port>` as it binds.

Up to v0.118.0 `/self` named `server.listen_addr` over `http` whatever
the bind list and TLS said: on a node with the default
`listen_addr: "127.0.0.1"` and `listen_addrs: ["0.0.0.0"]`, the mDNS
record led a controller to the LAN address and `/self` then told it the
API was at `http://127.0.0.1`. The registration named the default
route's IPv4 address whatever the bind, and the startup line
`API server listening on <listen_addr>:<port>`, which named the legacy
field too, is gone.

## mDNS-SD registration

On startup the edge calls a small `mdns-sd` helper to register
`_nmos-node._tcp`, naming the addresses the API server listens on
(`server.listen_addrs`, else `server.listen_addr`, after any `--bind` /
`--bind-addrs` override), so that a controller following the record
reaches the API:

| API bind address | Addresses the record names |
|---|---|
| `0.0.0.0` | every IPv4 address of every interface that is up |
| `[::]` | every IPv6 address of every interface that is up, except link-local (`fe80::/10`) addresses (the edge binds `[::]` IPv6-only) |
| any other address, loopback included | that address |

`mdns-sd` looks the addresses up on the host's interfaces at
registration and follows them as they come and go; an address on a
point-to-point link is never named. The record is announced, and
queries for it are answered, only on an interface holding a named
address, with the named addresses in that interface's subnets. `mdns-sd`
decides which addresses belong on an interface by prefix alone, and
every interface's IPv6 link-local address is in `fe80::/64`, so a named
link-local address would be announced on every IPv6 interface, where
only its own link can reach it. That is why `[::]` leaves them out. An
interface whose only IPv6 address is link-local therefore announces no
IPv6 address: with an IPv4 bind it announces the record with its IPv4
addresses alone, and without one not at all. A `0.0.0.0` bind does name
IPv4 link-local addresses (`169.254.0.0/16`), so on a host where more
than one interface holds one, each of those interfaces announces them
all.

A loopback bind keeps the record on loopback: only this host can reach
the API, and only this host sees the record, so a controller on the same
host still finds the node. That is the default — a node with no config
file binds `127.0.0.1` and `[::1]`, and the packaged installer writes
`listen_addr: 127.0.0.1`. To be discovered on the LAN, bind `0.0.0.0`
(and `[::]` for IPv6), and enable `server.auth` with it. The startup log
line `NMOS mDNS-SD: registered ... on host ... naming ...` gives the
record's host and lists what the record names.

Up to v0.117.0 the record named `127.0.0.1` whatever the bind, so it was
seen on loopback alone and no controller on the network could discover
a node through it.

The record's host is `<name>-bilbycast.local.`, where `<name>` is the
node's name, which the IS-04 node resource carries as its `label` and
`hostname`: `$HOSTNAME`, else `$HOST`, else the system host name, cut to
its first dot-separated part and made a valid DNS label (any character
but an ASCII letter, digit or hyphen becomes a hyphen, at most 63
bytes), else `bilbycast-edge`. Where `<name>-bilbycast` would pass the
63 bytes a label holds, `<name>` is cut short in the host. systemd
passes neither variable to a service unless its unit sets one, and the
packaged unit does not, so a packaged edge goes by its system host
name. Up to v0.117.0 it fell straight back to `bilbycast-edge`, and the
record's host was `bilbycast-edge.local.` on every packaged edge.

The host is not `<name>.local.` because the machine's own mDNS
responder, where one runs (avahi-daemon, or systemd-resolved with
MulticastDNS on), already answers for that name with the addresses of
its interfaces, not all of which the record names (it never names an
IPv6 link-local address). The record would lose its conflict probe to
that responder at every start and go out as `<name>-2.local.`. A rename
can still happen between records for the same host that name different
addresses: two edges on one host whose APIs listen on different
addresses, or edges on two hosts of the same name in one subnet. The one
that probes second, which depends on the order they start, loses:
`mdns-sd` renames its host (`<name>-bilbycast-2.local.`) and the edge
logs a warning naming the new name, once per name. Two edges on one
host whose APIs both listen on `0.0.0.0` name the same addresses and
keep the one host name. Discovery works either way, since the record's
SRV follows the rename; the IS-04 `hostname` stays `<name>`.

Failures (no multicast on the selected interface, daemon errors) are
logged once and swallowed; flow startup is never blocked.

On a graceful shutdown (SIGTERM / SIGINT) the edge withdraws the record
once its API server has stopped, before the flows stop: the `mdns-sd`
daemon sends goodbye packets (TTL 0, so browsers drop the record) and
exits, and the edge waits up to 1 s for it to confirm. (Dropping the
handle sends the same command but cannot wait for it, and the edge
leaves through `_exit`, so the goodbye could be lost.) A process that
is killed, or that fails before that point, can leave the record
cached by browsers until its TTLs run out: 2 minutes for the address
and SRV records, 75 minutes for the PTR and TXT records (`mdns-sd`'s
defaults).

## Registration client (push to an NMOS registry)

mDNS-SD covers LAN-only deployments; registry-driven controllers
usually discover nodes through an NMOS **registry** instead. When
`nmos_registration.enabled: true`, the edge spawns a background task
that POSTs its IS-04 v1.3 resources (node + device + sources + flows +
senders + receivers) to a configured registry and heartbeats the node
so the registry's query API surfaces the edge to controllers.

```json
{
  "nmos_registration": {
    "enabled": true,
    "registry_url": "https://registry.example.com:8235",
    "api_version": "v1.3",
    "heartbeat_interval_secs": 5,
    "request_timeout_secs": 10,
    "bearer_token": "optional-static-bearer-token"
  }
}
```

| Field | Default | Notes |
|-------|---------|-------|
| `enabled` | `false` | Set to `true` to spawn the task. |
| `registry_url` | — | Base URL of the registry. Do **not** include `/x-nmos/...` — the path is appended internally. `https://` is recommended for any non-loopback registry. |
| `api_version` | `"v1.3"` | Only `v1.3` is supported. |
| `heartbeat_interval_secs` | `5` | 1–60 s. The registry treats nodes as expired after roughly 12 s of missed heartbeats. |
| `request_timeout_secs` | `10` | 1–30 s. |
| `bearer_token` | `null` | Optional static `Authorization: Bearer …` header attached to every registry request. Persisted encrypted in `secrets.json` and stripped before the config is sent to the manager. |

Resource UUIDs are deterministic (UUID v5 rooted at the persisted
`node_id`), so restarts update the registry record in place rather than
orphaning resources. The node resource posted is the one `GET /self`
serves, naming every address the API listens on (see
[Where the node says its API is](#where-the-node-says-its-api-is)),
looked up again at every tick. The task hashes the resource set on every
heartbeat tick, the node resource apart from the rest. When anything but
the node differs from what was last registered, every resource is
re-POSTed with a fresh `version`; when the node alone differs — an
address the API listens on came or went — the node alone is re-POSTed,
and the device, sources, flows, senders and receivers keep their
versions, so a controller watching them sees no change; otherwise it
just heartbeats. Network or 5xx errors retry with
exponential backoff capped at 30 s, and a clean shutdown issues a single
`DELETE` so the registry stops listing the node immediately.

Registration lifecycle surfaces on the manager's event feed under
category `nmos_registry`:

| Severity | error_code | Meaning |
|----------|-----------|---------|
| Info | `nmos_registered` | First successful POST of the node resource. |
| Warning | `nmos_heartbeat_lost` | Heartbeat returned non-2xx; the client falls back to re-registering. |
| Critical | `nmos_registration_failed` | A registration POST returned 4xx/5xx. Client retries with backoff. |
| Warning | `nmos_registry_unreachable` | Network / DNS / TLS error reaching the registry. Client retries with backoff. |

The registration client is purely additive — it does not turn off the
`_nmos-node._tcp` mDNS-SD advertisement, so a mixed network (some
controllers using mDNS, some using a registry) gets both. Registry
autodiscovery, multi-registry failover, and IS-10 OAuth2
client-credentials against the registry are out of scope in this
release (supply the registry URL and, if needed, a static bearer token
manually).

## Authentication

NMOS auth follows a secure-by-default policy tied to the main
`auth.enabled` switch:

- **`auth.enabled: true` and `nmos_require_auth` unset** — NMOS
  IS-04/IS-05/IS-08 require JWT Bearer auth. A startup info line confirms
  the policy.
- **`auth.enabled: true` and `nmos_require_auth: false`** — NMOS stays
  public to preserve compatibility with a controller that can't
  authenticate; a loud `SECURITY:` warning is logged at startup.
- **`auth.enabled: false`** — NMOS stays public regardless of
  `nmos_require_auth` (nothing to auth against).

When NMOS auth is active, controllers obtain a token via `/oauth/token`
first, then include `Authorization: Bearer <token>` on every NMOS
request. Both `admin` and `monitor` roles have full access.

## Backward compatibility

Multi-essence audio + data + video resources are additive — old NMOS
controllers that only consumed `format:mux` continue to work because
mux flows are still classified the same way. ST 2110-20 / -23 flows
advertise `format:video` with the `video/raw` media type; controllers
that don't recognise `video/raw` see the flow but ignore the constraint
set (graceful degrade). The IS-08 router is mounted under a fresh URL
prefix and is invisible to controllers that don't speak it. The mDNS-SD
registration is supplementary to manual NMOS registry configuration.

## Pending external validation

The following items are deferred until matching tooling becomes
available in the test lab:

- **AMWA NMOS Testing Tool** runs against IS-04, IS-05, IS-08, BCP-004.
  Expected pass matrix:
  - IS-04: pass on `test_01` (resources have valid UUIDs / formats /
    transports) through `test_19` (clocks).
  - IS-05: pass on staged/active round-trip for sender + receiver.
    Transport-file (SDP) advertisement is not expected to pass while
    `manifest_href` is empty — see the known gap above.
  - IS-08: pass on `io`, `map/active`, `map/staged`, `map/activate`
    happy paths.
  - BCP-004: pass on receiver caps containing `media_types` plus a
    `constraint_sets` block matching the configured sample rate /
    channel count / bit depth.
- **Sony NMOS Commissioning Tool** end-to-end smoke against a real
  Lawo or Riedel device.
