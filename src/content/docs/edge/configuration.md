---
title: Configuration Guide
description: Complete reference for the bilbycast-edge JSON configuration file.
sidebar:
  order: 3
---

Complete reference for the bilbycast-edge JSON configuration file. This guide covers every field, validation rule, and common configuration patterns.

---

## Table of Contents

- [Configuration File Basics](#configuration-file-basics)
- [Full Annotated Example](#full-annotated-example)
- [Top-Level Structure (AppConfig)](#top-level-structure-appconfig)
- [Server Configuration](#server-configuration)
- [TLS Configuration](#tls-configuration)
- [Auth Configuration](#auth-configuration)
- [Monitor Configuration](#monitor-configuration)
- [Manager Configuration](#manager-configuration)
- [Tunnel Configuration](#tunnel-configuration)
- [Flow Configuration](#flow-configuration)
- [Input Types](#input-types)
  - [RTP Input](#rtp-input)
  - [UDP Input](#udp-input)
  - [Multicast reception: SSM, ASM and socket binding](#multicast-reception-ssm-asm-and-socket-binding)
  - [SRT Input](#srt-input)
  - [RIST Input](#rist-input)
  - [RTMP Input](#rtmp-input)
  - [RTSP Input](#rtsp-input)
  - [WebRTC/WHIP Input](#webrtcwhip-input)
  - [WHEP Input](#whep-input)
  - [Media Player Input](#media-player-input)
  - [TestPattern Input](#testpattern-input)
  - [Bonded Input](#bonded-input)
  - [Replay Input](#replay-input)
  - [SDI Input (Blackmagic DeckLink)](#sdi-input-blackmagic-decklink)
- [Output Types](#output-types)
  - [RTP Output](#rtp-output)
  - [UDP Output](#udp-output)
  - [Egress pacing](#egress-pacing)
  - [Epoch lock (cross-node alignment)](#epoch-lock-cross-node-alignment)
  - [SRT Output](#srt-output)
  - [RIST Output](#rist-output)
  - [RTMP Output](#rtmp-output)
  - [HLS Output](#hls-output)
  - [CMAF Output](#cmaf-output)
  - [WebRTC Output](#webrtc-output)
  - [Display Output](#display-output)
  - [SDI Output (Blackmagic DeckLink)](#sdi-output-blackmagic-decklink)
  - [Bonded Output](#bonded-output)
- [Recording (Flow Attribute)](#recording-flow-attribute)
- [Resource Limits](#resource-limits)
- [Node Tuning](#node-tuning)
- [Structured JSON Logging](#structured-json-logging-logging)
- [Upgrade Configuration](#upgrade-configuration)
- [Flow Assembly (PID Bus — SPTS / MPTS from N inputs)](#flow-assembly-pid-bus--spts--mpts-from-n-inputs)
- [MPTS → SPTS filtering](#mpts--spts-filtering)
- [TS PID remapping (`pid_map` and `pid_overrides`)](#ts-pid-remapping-pid_map-and-pid_overrides)
- [SMPTE 2022-1 FEC Configuration](#smpte-2022-1-fec-configuration)
- [SMPTE 2022-7 SRT Redundancy](#smpte-2022-7-srt-redundancy)
- [Native libsrt SRT bonding (socket groups)](#native-libsrt-srt-bonding-socket-groups)
- [SRT Connection Modes](#srt-connection-modes)
- [CLI Argument Overrides](#cli-argument-overrides)
- [Config Persistence Behavior](#config-persistence-behavior)
- [Common Configuration Scenarios](#common-configuration-scenarios)

---

## Configuration File Basics

bilbycast-edge reads its configuration from two JSON files:

- **`config.json`** — Operational configuration (specified by `--config`, default: `./config.json`). Contains server settings, flow definitions (including user-configured parameters like SRT passphrases, RTSP credentials, RTMP stream keys, bearer tokens, HLS auth tokens), and tunnel routing.
- **`secrets.json`** — Infrastructure credentials (auto-derived: same directory as `config.json`). Contains manager auth secrets, tunnel encryption keys, API auth config (JWT secret, client credentials), TLS cert/key paths. Written with `0600` permissions on Unix.

If neither file exists at startup, an empty default configuration is used. Both files are loaded and merged into a single in-memory config, then validated at startup. Changes made through the API or manager commands are automatically persisted — flow configs and operational fields to `config.json`, infrastructure secrets to `secrets.json` — using atomic writes (write to temp file, then rename).

**Migration**: If upgrading from a version that used a single `config.json` with secrets, the node automatically splits them on first startup.

---

## Full Annotated Example

```json
{
  "version": 2,
  "device_name": "Studio-A Encoder",
  "setup_enabled": true,
  "server": {
    "listen_addr": "0.0.0.0",
    "listen_port": 8080,
    "tls": {
      "cert_path": "/etc/bilbycast/cert.pem",
      "key_path": "/etc/bilbycast/key.pem"
    },
    "auth": {
      "enabled": true,
      "jwt_secret": "a-cryptographically-random-string-of-at-least-32-characters",
      "token_lifetime_secs": 3600,
      "public_metrics": true,
      "clients": [
        {
          "client_id": "admin",
          "client_secret": "admin-secret-here",
          "role": "admin"
        },
        {
          "client_id": "grafana",
          "client_secret": "grafana-secret-here",
          "role": "monitor"
        }
      ]
    }
  },
  "monitor": {
    "listen_addr": "0.0.0.0",
    "listen_port": 9090
  },
  "inputs": [
    {
      "id": "rtp-main",
      "name": "Main RTP feed",
      "type": "rtp",
      "bind_addr": "239.1.1.1:5000",
      "interface_addr": "192.168.1.100",
      "fec_decode": {
        "columns": 8,
        "rows": 8
      },
      "allowed_sources": ["10.0.0.1", "10.0.0.2"],
      "allowed_payload_types": [33],
      "max_bitrate_mbps": 100.0,
      "tr07_mode": true
    }
  ],
  "outputs": [
    {
      "type": "rtp",
      "id": "rtp-local",
      "name": "Local Playout",
      "dest_addr": "192.168.1.50:5004",
      "interface_addr": "192.168.1.100",
      "fec_encode": {
        "columns": 8,
        "rows": 8
      },
      "dscp": 46
    },
    {
      "type": "srt",
      "id": "srt-remote",
      "name": "Remote Site via SRT",
      "mode": "caller",
      "local_addr": "0.0.0.0:0",
      "remote_addr": "203.0.113.10:9000",
      "latency_ms": 500,
      "passphrase": "my-encryption-passphrase",
      "aes_key_len": 32
    },
    {
      "type": "rtmp",
      "id": "twitch-out",
      "name": "Twitch Stream",
      "dest_url": "rtmp://live.twitch.tv/app",
      "stream_key": "live_123456789_abcdefghijklmnop",
      "reconnect_delay_secs": 5,
      "max_reconnect_attempts": 10
    }
  ],
  "flows": [
    {
      "id": "main-feed",
      "name": "Main Program Feed",
      "enabled": true,
      "input_ids": ["rtp-main"],
      "output_ids": ["rtp-local", "srt-remote", "twitch-out"]
    }
  ]
}
```

---

## Top-Level Structure (AppConfig)

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `version` | integer | Yes | - | Schema version. Currently must be `2`. |
| `node_id` | string | No | Auto-generated | Persistent UUID v4 identifying this edge node. Auto-generated on first startup and saved to config. Used as the NMOS IS-04 Node ID. |
| `device_name` | string | No | `null` | Optional human-readable label for this edge node (e.g. "Studio-A Encoder"). Max 256 characters. |
| `setup_enabled` | boolean | No | `true` | When true, the browser-based setup wizard is accessible at `/setup`. The edge flips it to `false` — and persists that — the first time the node registers successfully with a manager, so a managed node closes the wizard by itself. Flip it by hand on nodes that never register. |
| `setup_token` | string | No | Auto-generated | One-shot bearer token gating `/setup` against non-loopback callers. Minted on first boot while `setup_enabled` is true, and cleared alongside it on the first successful manager registration. Persisted **encrypted in `secrets.json`, never in `config.json`** — do not hand-author it. Re-print it with `--print-setup-token`. |
| `server` | object | Yes | - | API server configuration. |
| `monitor` | object | No | `null` | Web monitoring dashboard configuration. |
| `manager` | object | No | `null` | Manager WebSocket connection configuration. See [Manager Configuration](#manager-configuration). |
| `inputs` | array | No | `[]` | Top-level input definitions. Each has a stable `id` and `name` plus the type-tagged fields. See [Input Types](#input-types). |
| `outputs` | array | No | `[]` | Top-level output definitions. Same shape. See [Output Types](#output-types). |
| `flows` | array | No | `[]` | Flows, which reference inputs and outputs **by ID**. See [Flow Configuration](#flow-configuration). |
| `tunnels` | array | No | `[]` | List of IP tunnel configurations. See [Tunnel Configuration](#tunnel-configuration). |
| `resource_limits` | object | No | `null` | Host CPU / RAM thresholds that raise events when exceeded. See [Resource Limits](#resource-limits). |
| `tuning` | object | No | `null` | Node-wide defaults for ingress de-jitter and the startup hardware probes. See [Node Tuning](#node-tuning). |
| `flow_groups` | array | No | `[]` | SMPTE ST 2110 essence bundles — several flows that share PTP timing and NMOS activation. See [Flow groups](#flow-groups-essence-bundles). |
| `logging` | object | No | `null` | Structured-JSON log shipper for SIEM / NMS pickup. See [Structured JSON Logging](#structured-json-logging-logging). |
| `nmos_registration` | object | No | `null` | NMOS IS-04 registration-client configuration — the edge POSTs its IS-04 resources to an external registry. See [NMOS](/edge/nmos/). |
| `upgrades` | object | No | `null` | Manager-driven binary upgrades. Off unless `enabled`. See [Upgrade Configuration](#upgrade-configuration). |
| `bond_uplinks` | array | No | `[]` | Per-NIC hard ceilings for the shared-leg capacity broker. Only needed on a metered link whose capacity the broker cannot infer; listing an uplink is **not** what enables the broker. See [Bonding](/edge/bonding/). |
| `shared_leg_broker` | boolean | No | unset → **on** | Explicit on/off for the shared-leg capacity broker. Unset means enabled; `false` reverts to uncoordinated per-bond contention. See [Bonding](/edge/bonding/). |
| `cellular_uplinks` | array | No | `[]` | Read-only cellular telemetry sources (RutOS routers; ModemManager modems are auto-detected and need no entry). See [Cellular](/edge/cellular/). |
| `starlink_uplinks` | array | No | `[]` | Read-only Starlink dish telemetry sources. See [Starlink](/edge/starlink/). |

:::note[Inputs and outputs are first-class, not nested in flows]
An input or output is a top-level entity with its own stable ID, and it can exist without being attached to any flow. Flows reference them via `input_ids` / `output_ids`.

Assignment is exclusive: an input or output can belong to **one** flow at a time. This is what makes an input reusable across configurations, editable without touching the flow that carries it, and hot-attachable to a running flow.
:::

---

## Server Configuration

The `server` object controls the API server listener. New installs bind **loopback only** — `127.0.0.1` and `[::1]` — so the API is not reachable off-box out of the box. LAN exposure requires an explicit `0.0.0.0` / `[::]` bind (via `listen_addrs` or launching with `--bind-addrs 0.0.0.0,[::]`) **and** enabling authentication (see the `auth` sub-object).

```json
{
  "server": {
    "listen_addrs": ["0.0.0.0", "[::]"],
    "listen_port": 8080,
    "tls": { ... },
    "auth": { ... }
  }
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `listen_addrs` | array | No | `["127.0.0.1", "[::1]"]` | List of addresses to bind the API server to (dual-stack). Takes precedence over the legacy single `listen_addr`. Defaults to loopback only; set to `["0.0.0.0", "[::]"]` (or use `--bind-addrs`) for LAN exposure. |
| `listen_addr` | string | No | `"127.0.0.1"` | Legacy single bind address. Superseded by `listen_addrs` when that field is present. Defaults to loopback. |
| `listen_port` | integer | Yes | `8080` | TCP port for the API server. |
| `tls` | object | No | `null` | TLS configuration for HTTPS (`tls` feature enabled by default). |
| `auth` | object | No | `null` | OAuth 2.0 / JWT authentication configuration. When absent or `enabled: false`, all endpoints are open to non-browser callers — see [Browser-origin policy](#browser-origin-policy), which refuses browser-initiated state changes either way. |
| `nmos_browser_control` | array | No | `null` | Origins of browser-hosted NMOS controllers (sony/nmos-js and the like) permitted to drive IS-05 connection management from a web page. Each entry is one exact `scheme://host[:port]` — `http` or `https`, no path, no wildcard, no surrounding whitespace, at most 16 entries. Empty or unset means `/x-nmos/**` advertises safe methods only, so a browser never even sends the `PATCH .../staged`. Read once when the router is built, so a pushed change lands at the node's next restart. |

The listeners are bound once, at start: a change to `listen_addr`, `listen_addrs`, `listen_port` or `tls` lands on the next restart. What the node advertises for its API to NMOS controllers (IS-04 `/self`, its registry registration, its mDNS record) follows the listeners as bound — a wildcard bind names the host's interface addresses, and the scheme is `https` when `tls` is set — not `listen_addr` while `listen_addrs` overrides it. See [Where the node says its API is](/edge/nmos/#where-the-node-says-its-api-is).

### Browser-origin policy

The private API emits no `Access-Control-*` header on any route — only `/x-nmos/**` and the WHIP/WHEP signalling routes carry CORS at all — and a separate guard refuses **browser-initiated state changes** on both `/api/v1/**` and `/x-nmos/**` with HTTP 403. It runs whether or not `auth` is enabled.

A request is allowed through when, in this order:

1. it uses a safe method (`GET` / `HEAD` / `OPTIONS`); or
2. it is authenticated — a valid Bearer token, whatever its `Origin`; or
3. it carries no browser fingerprint (no `Sec-Fetch-*` header) and either no `Origin` or an `Origin` matching the authority it was addressed to; or
4. on `/x-nmos/**` only, its `Origin` is listed in `server.nmos_browser_control`.

Everything else gets 403 with an error naming the three ways out. Native NMOS controllers, `curl`, CI and the manager are unaffected — they send no `Origin` / `Sec-Fetch-*`. The allowlist does nothing on `/api/v1/**`: that policy is constructed empty, because neither the monitor dashboard nor the setup wizard writes to it cross-origin.

---

## TLS Configuration

Optional sub-object of `server`. The `tls` feature is enabled by default.

```json
{
  "tls": {
    "cert_path": "/etc/bilbycast/cert.pem",
    "key_path": "/etc/bilbycast/key.pem"
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `cert_path` | string | Yes | Path to PEM-encoded TLS certificate file (or fullchain). Cannot be empty. |
| `key_path` | string | Yes | Path to PEM-encoded TLS private key file. Cannot be empty. Its PEM label must match its encoding — see below. |

If TLS is configured but the binary was built without the `tls` feature, a warning is logged and the server starts without TLS.

**The private key's PEM label must match its encoding.** The edge takes the key's type from the label: `-----BEGIN PRIVATE KEY-----` is PKCS#8, `-----BEGIN RSA PRIVATE KEY-----` is PKCS#1 RSA, `-----BEGIN EC PRIVATE KEY-----` is SEC1 EC. A key under a label naming another encoding (a PKCS#8 key under `BEGIN RSA PRIVATE KEY`, say) does not load, and the edge stops at startup with `Failed to load TLS cert/key`; under the packaged systemd unit with the default `upgrades.max_boot_attempts`, a manager-driven upgrade onto such a key fails its boots and is rolled back (`upgrade_rolled_back`). v0.117.0 read the type from the key itself, so such a file loaded there: check the label before upgrading from it. Keys OpenSSL writes (`openssl req`, `openssl genpkey`) carry the right label. To repair one, rewrite it as PKCS#8 under `BEGIN PRIVATE KEY`:

```bash
openssl pkey -in key.pem -out key-fixed.pem
```

That reads a PKCS#8 key under any of the three labels, and an RSA or EC key under its own. If it cannot read the key, the file holds an RSA (PKCS#1) or EC (SEC1) key under another type's label, typically `BEGIN PRIVATE KEY`. Give it back its own label as you convert it: try the RSA line, and if that fails too, the EC one. A wrong guess fails and writes nothing.

```bash
sed -E 's/^-----(BEGIN|END) .*PRIVATE KEY-----/-----\1 RSA PRIVATE KEY-----/' key.pem | openssl pkey -out key-fixed.pem
sed -E 's/^-----(BEGIN|END) .*PRIVATE KEY-----/-----\1 EC PRIVATE KEY-----/' key.pem | openssl pkey -out key-fixed.pem
```

Then point `server.tls.key_path` at `key-fixed.pem`, or copy it over `key.pem`. `openssl` writes the new file readable by its owner only, and the packaged unit runs the edge as user `bilbycast`; copying it over the old file keeps that file's owner and mode.

---

## Auth Configuration

Optional sub-object of `server`. See the [Security Guide](/edge/security/#the-local-rest-api) for detailed usage.

```json
{
  "auth": {
    "enabled": true,
    "jwt_secret": "at-least-32-characters-of-random-data",
    "token_lifetime_secs": 3600,
    "public_metrics": true,
    "clients": [
      {
        "client_id": "admin",
        "client_secret": "strong-secret",
        "role": "admin"
      }
    ]
  }
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `enabled` | boolean | Yes | - | Master switch. When `false`, all endpoints are open to non-browser callers — the [browser-origin policy](#browser-origin-policy) still refuses browser-initiated state changes. |
| `jwt_secret` | string | Yes (if enabled) | - | HMAC-SHA256 signing secret. Must be >= 32 characters. |
| `token_lifetime_secs` | integer | No | `3600` | JWT token lifetime in seconds. |
| `public_metrics` | boolean | No | `true` | Whether `/metrics` and `/health` are accessible without auth. |
| `clients` | array | Yes (if enabled) | - | Registered OAuth clients. At least one required. |

**Client fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `client_id` | string | Yes | Unique client identifier. Cannot be empty. |
| `client_secret` | string | Yes | Client authentication secret. Cannot be empty. |
| `role` | string | Yes | Must be `"admin"` or `"monitor"`. |

---

## Monitor Configuration

Optional top-level object. When present, bilbycast-edge starts a second HTTP server serving a self-contained HTML monitoring dashboard.

```json
{
  "monitor": {
    "listen_addr": "0.0.0.0",
    "listen_port": 9090
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `listen_addr` | string | Yes | IP address for the dashboard server. |
| `listen_port` | integer | Yes | TCP port for the dashboard. Must differ from `server.listen_port` if the same `listen_addr` is used. |

**Validation:** The monitor address must differ from the API server address (same IP + same port is rejected).

---

## Manager Configuration

Optional connection to a bilbycast-manager instance for centralized monitoring and remote control. All communication uses an outbound WebSocket connection from the edge to the manager — no inbound connections are required, making this work behind NAT and firewalls.

```json
{
  "manager": {
    "enabled": true,
    "urls": ["wss://manager-host:8443/ws/node"],
    "accept_self_signed_cert": false,
    "cert_fingerprint": "ab:cd:ef:01:23:45:67:89:..."
  }
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `enabled` | boolean | No | `false` | Enable the manager connection. |
| `urls` | array of string | Yes (if enabled) | - | Ordered list of manager WebSocket URLs (1-16 entries), each `wss://` (TLS required). Example: `["wss://manager-host:8443/ws/node"]`. For an HA-paired manager cluster, list both hostnames — the edge tries them in order and rotates on WebSocket close with a 5-second backoff. Each entry max 2048 chars. |
| `accept_self_signed_cert` | boolean | No | `false` | Accept self-signed TLS certificates from the manager. **Dev/testing only** — disables all TLS validation. Requires `BILBYCAST_ALLOW_INSECURE=1` environment variable as a safety guard. |
| `cert_fingerprint` | string | No | `null` | SHA-256 fingerprint of the manager's TLS certificate for certificate pinning. Format: hex with colons, e.g. `"ab:cd:ef:01:23:..."`. When set, connections to servers presenting a different certificate are rejected, even if the certificate is CA-signed. Protects against compromised CAs. The server's fingerprint is logged on first connection. |
| `registration_token` | string | No | `null` | One-time registration token from the manager. Used on first connection only. After successful registration, the token is cleared and replaced by `node_id` + `node_secret`. **Stored in `secrets.json`.** |
| `node_id` | string | No | `null` | Persistent node ID assigned by the manager during registration. Saved automatically, to `config.json` and beside `node_secret` in `secrets.json`. |
| `node_secret` | string | No | `null` | Persistent node secret assigned by the manager during registration. **Stored in `secrets.json`** (encrypted at rest). |

### Registration Flow

1. Create a node in the manager UI — you receive a one-time registration token.
2. Provide the token via the setup wizard (`http://<edge-ip>:8080/setup`) or in `secrets.json`.
3. Start the edge. It connects to the manager, sends the token, and receives `node_id` + `node_secret`.
4. Credentials are saved automatically: `secrets.json` first and on its own, holding `node_secret` and the `node_id` it was issued for, then `config.json`, holding `node_id`. A restart reads the pair from `secrets.json`, so a `config.json` that could not be rewritten (a full disk fails the bigger file alone) does not lock the node out, and the setup wizard the registration closed stays closed: a `config.json` that does not hold the node ID `secrets.json` names predates the registration, so its `setup_enabled: true` is not read. One registration cannot be told apart this way — one the manager answers with the node ID `config.json` already holds, a token regenerated for the same node — and after it the wizard reopens until `setup_enabled` is set back to `false`. A `secrets.json` that cannot be written raises a Warning `manager_credentials_not_saved` (`during: registration`): the node stays connected on the issued credentials and the next config save that succeeds writes them, but a restart before then presents the spent token.
5. The registration token is cleared. Future connections use `node_id` + `node_secret`.
6. If the connection drops or an attempt fails, the edge dials the next entry in `urls` after a fixed 5 s, and keeps doing so until one answers.

### Validation Rules

- `url` must start with `wss://` (plaintext `ws://` is rejected).
- `url` max 2048 characters.
- `registration_token` max 4096 characters.
- `accept_self_signed_cert: true` is rejected unless `BILBYCAST_ALLOW_INSECURE=1` is set.

---

## Tunnel Configuration

IP tunnels create encrypted point-to-point links between edge nodes, either through a bilbycast-relay server (for NAT traversal) or directly via QUIC (when one edge has a public IP).

### Relay Mode

Both edges connect outbound to a bilbycast-relay server. The relay pairs them by tunnel UUID and forwards traffic. End-to-end encryption ensures the relay cannot read payloads.

`relay_addrs` is an ordered list: index 0 is the primary, and an optional second entry is a backup. When the primary becomes unreachable, the edge automatically fails over to the backup; when the primary recovers, for both edges, the tunnel goes back to it. See [Redundant Relay Failover](#redundant-relay-failover).

```json
{
  "tunnels": [
    {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "name": "Stadium to Studio",
      "protocol": "udp",
      "mode": "relay",
      "direction": "egress",
      "local_addr": "0.0.0.0:9000",
      "relay_addrs": [
        "relay-primary.example.com:4433",
        "relay-backup.example.com:4433"
      ],
      "tunnel_encryption_key": "0123456789abcdef...",
      "tunnel_bind_secret": "fedcba9876543210..."
    }
  ]
}
```

The legacy single-field `"relay_addr": "host:port"` form is still accepted on load and migrated into `relay_addrs[0]` automatically; new configs should use `relay_addrs`.

### Direct Mode

One edge has a public IP. Direct QUIC connection between edges — no relay needed.

```json
{
  "tunnels": [
    {
      "id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
      "name": "Direct Link",
      "protocol": "tcp",
      "mode": "direct",
      "direction": "ingress",
      "local_addr": "127.0.0.1:9000",
      "direct_listen_addr": "0.0.0.0:4433",
      "tunnel_psk": "abcdef0123456789..."
    }
  ]
}
```

### Tunnel Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `id` | string | Yes | - | Unique tunnel identifier. Must be a valid UUID. Both edges in a tunnel pair must use the same ID. |
| `name` | string | Yes | - | Human-readable name. |
| `enabled` | boolean | No | `true` | Whether the tunnel is active. |
| `protocol` | string | Yes | - | `"tcp"` (reliable, ordered — QUIC streams) or `"udp"` (unreliable — QUIC datagrams, best for SRT and media). |
| `mode` | string | Yes | - | `"relay"` (via relay server) or `"direct"` (QUIC peer-to-peer). |
| `direction` | string | Yes | - | `"ingress"` (receives tunnel traffic, forwards to `local_addr`) or `"egress"` (listens on `local_addr`, sends into tunnel). |
| `local_addr` | string | Yes | - | For **egress**: listen address for local traffic to tunnel (e.g. `"0.0.0.0:9000"`). For **ingress**: forward destination for received traffic (e.g. `"127.0.0.1:9000"`). |
| `relay_addrs` | string[] | Relay mode | `[]` | Ordered list of relay server QUIC addresses (e.g. `["relay1:4433", "relay2:4433"]`). Index 0 is the primary; a second entry enables automatic primary↔backup failover. Max 2 entries. Required for relay mode. |
| `relay_addr` | string | No | `null` | **Legacy.** Single relay address. Accepted on load for backward compatibility and migrated into `relay_addrs[0]`. Prefer `relay_addrs` in new configs. |
| `max_rtt_failback_increase_ms` | integer | No | `50` | A tunnel that is up on its backup does not fail back to a primary whose measured QUIC RTT exceeds the backup's by more than this many ms. Prevents flapping back to a degraded primary. It is asked of this edge only, and one edge that does not fail back keeps the other on the backup. A tunnel that waits on its backup goes to such a primary only if the peer is there and has not come to the backup 16 s later. A tunnel that starts takes its primary whatever the RTT. QUIC carrier only. Maximum 5000. |
| `tunnel_encryption_key` | string | Relay mode | `null` | End-to-end ChaCha20-Poly1305 encryption key. Hex-encoded, exactly 64 chars (32 bytes). Required for relay mode. Both edges must share the same key. **Stored in `secrets.json`.** |
| `tunnel_bind_secret` | string | No | `null` | HMAC-SHA256 bind authentication secret. Hex-encoded, exactly 64 chars. Proves authorization to bind on the relay. **Stored in `secrets.json`.** |
| `peer_addr` | string | Direct egress | `null` | Remote peer QUIC address (e.g. `"203.0.113.50:4433"`). Required for direct mode, egress direction. |
| `direct_listen_addr` | string | Direct ingress | `null` | QUIC listen address (e.g. `"0.0.0.0:4433"`). Required for direct mode, ingress direction. |
| `tunnel_psk` | string | Direct mode | `null` | Pre-shared key for direct mode HMAC-SHA256 authentication. Any string up to 256 characters (the manager mints 64 hex characters). Both edges must share the same PSK. Required to start a direct tunnel: `POST /api/v1/tunnels` and the manager's `create_tunnel` refuse a direct tunnel without one, unless it replaces a tunnel of the same `id` that holds one — a create keeps each of the replaced tunnel's secrets (this PSK, `tunnel_encryption_key`, `tunnel_bind_secret`, `tls_cert_pem`, `tls_key_pem`) that it leaves out, as `GET /api/v1/config` does, or sends `null`. **Stored in `secrets.json`.** |
| `tls_cert_pem` | string | No | Auto-generated | TLS certificate PEM for direct mode listener. Auto-generated if absent. **Stored in `secrets.json`.** |
| `tls_key_pem` | string | No | Auto-generated | TLS private key PEM for direct mode listener. **Stored in `secrets.json`.** |

### Tunnel Validation Rules

- `id` must be a valid UUID.
- `relay_addrs` (or legacy `relay_addr`) required when `mode` is `"relay"`; at least one, at most two entries; each 1–256 chars; duplicates rejected.
- `tunnel_encryption_key` required for relay mode; must be exactly 64 hex characters.
- `tunnel_bind_secret` must be exactly 64 hex characters if present.
- `peer_addr` required for direct mode egress.
- `direct_listen_addr` required for direct mode ingress.
- `tunnel_psk` is at most 256 characters. A direct tunnel needs one to start. `POST /api/v1/tunnels` and `create_tunnel` refuse a direct tunnel left without one once the secrets of any tunnel it replaces have been kept, and `PUT /api/v1/config` and the manager's `update_config` refuse each direct tunnel they add or change without one. Load does not, so a node whose config holds such a tunnel still starts (and the tunnel does not). Up to v0.118.0 the create routes checked the PSK only as the tunnel started, after tearing down the tunnel it replaced.
- All address fields must be valid socket addresses.

### Redundant Relay Failover

When `relay_addrs` contains a second entry, the edge provides automatic primary↔backup failover. On the QUIC carrier:

- **Detection.** The QUIC transport uses a 5 s keep-alive interval and a 25 s max-idle timeout, so a dead relay is detected after ~25 s of silence. This window is sized to tolerate Starlink satellite handovers and mobile cell-handoffs without flapping.
- **Failover.** Once the primary is detected down, the edge reconnects and walks to the next relay in `relay_addrs`. Each reconnect attempt is bounded to 6 s so a dead primary cannot stall the loop behind the transport timeout. Expected end-to-end failover budget is **~30–40 s** on WAN links (both edges detect independently; the slower side sets total latency).
- **A relay that stops.** A relay after v0.21.0 that is stopped (`systemctl stop` or `restart`, SIGTERM or SIGINT) closes every edge's connection itself, with the QUIC application close code `CLOSE_SHUTTING_DOWN` (2). An edge after v0.118.0 that reads it connects to the other relay at once, without the 1 s reconnect wait: the tunnel is up there as soon as its peer is, which a peer of the same release is at the same moment, and comes back to the primary by the failback below. With one relay there is nowhere else to go, and it dials that relay again after the usual 1 s: a stopping relay refuses new connections until it has drained the ones it closed (a few round trips, 2 s at most). For **15 s** after the close the edge takes that relay refusing it for its restart rather than a failure: a refused connection raises nothing, a refused bind raises one Warning `Tunnel bind refused by a relay that has just restarted` instead of the Critical `Tunnel bind rejected by relay`, and the relay is dialled again a second after each refusal instead of after the doubling wait. A relay with `require_bind_auth: true` holds bind tokens in memory only, so after a restart it has none until the manager has sent it each tunnel's authorization again. A relay after v0.21.0 with a manager holds the bind of a tunnel it has no token for meanwhile, rather than refuse it, and answers it when the authorization comes: the tunnel is up within a round trip of it, with no refusal, on every edge release. It refuses such a bind only once its hold has run out (30 s after it authenticated with the manager, 60 s after its start if it has not, and 12 s at least), which is after these 15 s, or at once when it has no room to hold it; that, and a strict relay with no manager, is what the Warning is left for ([Binds held for their tokens](/relay/architecture/#binds-held-for-their-tokens)). A refusal after the 15 s, or from a relay that did not say it stops, is the Critical it always was. A close with any other code — every close from a relay up to v0.21.0, which SIGTERM killed with its connections open, so its edges learned at their 25 s idle timeout — is reconnected to the relay the tunnel was on after 1 s, as before. So is the QUIC stateless reset with which a relay after v0.21.0 that was killed (SIGKILL, the OOM killer, a crash) and started again with its node secret ends each edge's connection at the edge's next packet, where its edges used to wait out their 25 s idle timeout: the edge connects to the relay it was on again after 1 s, even with two relays, and opens no 15 s window, so a refusal after a reset is the Critical; on a strict relay with a manager its bind is held there as after a stop ([A relay that did not stop](/relay/architecture/#a-relay-that-did-not-stop)). `Tunnel disconnected from relay` says which, in `relay_stopping`. **Upgrade both edges of a two-relay tunnel together**: while only one is after v0.118.0, a restart of the relay the tunnel is on splits it for about 10 s (the newer edge goes to the other relay at once, the older one binds the restarted relay again, and they meet when the edge that has waited 10 s binds the other relay too). Two older edges are both back on a restarted relay after v0.21.0 within a second or two; on one with `require_bind_auth: true` that is before their tokens, and the relay holds their binds until the tokens come, so an edge up to v0.117.0, which does not read a refused bind, comes back too. It still stays `connecting` until its connection ends (an edge restart, the relay's disconnect of that edge, or the relay's next stop) when no token comes in time (a manager unreachable for a minute, a tunnel deleted meanwhile, a bind the relay had no room to hold, or several hundred tunnels re-sent one at a time by a manager up to v0.93.0 far from the relay). A kill splits no tunnel: both edges take the reset as a lost connection and come back to the relay they were on, where on a strict relay that is not sent the tunnel's authorization they wait for their binds' hold to run out (60 s after the relay's start while its manager cannot be reached, 90 s at most) before an edge after v0.117.0 moves to the other relay.
- **Waiting for the peer.** A tunnel whose peer is not on its relay stays bound there. After 10 s it binds the other relay too, on a second connection, and stays bound on both for as long as it waits. It goes to the one that says first that both sides are there, so two edges meet wherever both can. If one edge alone has lost its path to the primary, the other follows it to the backup, and the tunnel is out for ~36–41 s. A tunnel that waits on its backup, and finds the peer on a primary that the RTT gate refuses, leaves the primary again, so that the peer comes to the backup; it goes there only if the peer is still there 16 s later, or has died there and the relay has not noticed yet (25 s). While a tunnel waits it sends the relays keep-alives and pings, and raises nothing. Once a minute it also binds its side again on each relay, which a relay reports as an unbind and a bind; a relay where no peer holds the other side counts the tunnel's bytes and uptime from zero then.
- **Failback.** A tunnel that has been up on its backup for 60 s binds its primary too, if the primary's RTT is within `max_rtt_failback_increase_ms` (default 50 ms) of the backup's, and waits there while the backup carries the traffic, binding again once a minute too. Once the primary has said for 1 s that both sides are there, both edges move. The tunnel stays up: the local sockets stay as they are, datagrams that are still on their way by the backup are taken for 2 s, and TCP connections that are open stay on the backup until they end. The first datagrams by the new connection come some tenths of a second late (0.5 s at 20 Mbit/s with an RTT of 100 ms between edge and relay). On longer or faster paths some are lost: about 500 each way at 40 Mbit/s with 100 ms, and 1600 at 20 Mbit/s with 300 ms. An edge that cannot reach the primary, or finds it too far, keeps the other on the backup. It tries again 60 s later. If both entries are addresses of one relay, a failback takes the tunnel out for 1 s.
- **Two connections.** Such a tunnel has a connection on each of its relays. Size the relay's `max_connections_per_ip` (64) for all the QUIC tunnels that name it, as primary or backup, from one address.
- **Event visibility.** Each failover emits a Warning event to the manager with `from_relay_addr`, `to_relay_addr`, `from_idx`, `to_idx` details, and each failback an Info event.

This is how edges after v0.117.0 behave, and both edges of a tunnel should be. An older edge fails back alone after 60 s on the backup, whether or not its peer can come: the tunnel is out for 10 to 11 s, every 71 s, for as long as they do not meet on the primary. It also does not learn that its peer has gone from the primary, so it does not follow it, and does not come to the backup from a primary that the other finds too far.

Tunnel-level failover is not *hitless* — expect a gap of 30 s or more on the tunneled flow when a relay or a path to it dies (a relay that stops cleanly costs far less, above). For hitless redundancy within a flow, use SMPTE 2022-7 dual-leg or SRT bonding end-to-end; tunnel-level redundancy only protects against the loss of a relay or of a path to one. A tunnel with a single `relay_addrs` entry has nowhere else to look: while it connects it lets go of the relay after 10 s without its peer, and binds it again after 1 s doubling to 60 s; once it has been up it waits there.

An edge that stops (after v0.118.0) closes each of its QUIC tunnels' connections, relayed and direct, with the same `CLOSE_SHUTTING_DOWN` code and the reason `edge shutting down`, after its flows have stopped, and waits up to 1 s for the closes to be sent (none when it has no QUIC tunnel up). A relay or a direct peer then learns at once that the edge has gone, rather than at its 25 s idle timeout, and the relay tells the peer edge (`TunnelDown`, `peer disconnected`). Up to v0.118.0 the connections were dropped with the process. A native-UDP tunnel holds no connection, and its relay and peer simply stop hearing it.

#### Native-UDP tunnels and relayed bond legs

A native-UDP tunnel (`transport: "udp"`) or a relayed bond leg with two relays meets its peer on whichever relay both reach, follows it there, and returns to the primary with it, on edges after v0.117.0 with relays after v0.20.0. It holds a socket on each relay it needs, sends its media on one and reads them all, so what the peer sends by either relay arrives. The loopback socket the local SRT/RIST endpoint talks to, and its port, stay the same through every move.

- **What the relay says.** Each socket registers every 5 s (every second for its first 5 s, for a minute after a refused datagram, and while an answer is late). A relay after v0.20.0 answers each Register with whether the tunnel's other side has been heard there in the last 16 s, and for how long both sides have been heard without a break.
- **Following.** The edge opens its other relay once the peer has been away from the active relay for 10 s, or that relay has not answered for 10 s, and moves there once the trouble has lasted 8 s and both sides are heard on the other relay. One edge's path to the primary cut puts both on the backup within 35 s.
- **Holding.** A relay restart of a few seconds, or a 30–75 s outage of one edge's uplink, moves nothing, and media is back within 6 s. A refused datagram (nothing listening while a relay restarts) moves nothing: it only brings the next Register forward.
- **Failing back.** On the backup the edge keeps a registration on the primary, flagged as standing by. Once both sides have been heard on the primary for 60 s and the RTT gate passes (`max_rtt_failback_increase_ms`; 50 ms on a bond leg), both move back, within about 70 s of the path's return, and nothing is lost as they cross.
- **Sessions.** While it looks for its peer or stands by, a tunnel holds a session on both of its relays, and each counts against that relay's `max_connections_per_ip`. A relay shows a pair standing by on both sides as `standby`.
- **Events.** The tunnel reads `waiting` while its relay does not hear the peer (`Tunnel peer disconnected: peer not heard by relay`, then `Tunnel ready again`). Each move raises the Warning `Tunnel failed over to {primary|backup} relay {addr}` with `reason` `relay_silent` or `peer_elsewhere`, and each failback the Info `Tunnel failing back to primary relay {addr}`; a relayed bond leg raises `bond_leg_relay_moved` instead.

**Older releases.** With a relay up to v0.20.0 the edge moves only after 25 s of silence, does not follow its peer and does not fail back, so an outage of about 20 s or more on one edge's path can leave the pair on two relays for good. An edge up to v0.117.0 moves on 25 s of silence or on one refused datagram, and never follows; an upgraded peer follows it within about 35 s of each move, and the pair stays where the older edge went.

**Upgrade order.** Every manager instance, then the edges, then the relays one at a time: the order of the release that brings this. The edges go before the relays because a relay restart under an older edge is what splits a pair, and an upgraded edge rides one out against either relay release. The manager goes before the edges for output on/off, and can go before the relays because it moves a viewer-distribution relay onto a key of its own only once every such relay says it keeps the old key beside its own ([one key per relay](/relay/viewer-distribution/#one-key-per-relay-and-one-group-per-stream-name)): it waits for them.

### What the Relay Tells an Edge

A QUIC relay tunnel that is up is told by the relay what becomes of it, and follows with no new connection (edges after v0.117.0, with any relay release):

- **The peer left or is back.** The state goes to `waiting` and to `ready` again. The edge keeps its connection and its bind. With two relays it looks for the peer on the other one as well ([above](#redundant-relay-failover)).
- **This edge's side was removed** (the manager's `close_tunnel`, or a delete on the relay's REST API). The state goes to `down` and the edge binds again on the same connection: after 1 s, and later and later, up to 60 s, if it keeps being removed.
- **A bind was refused.** The edge raises `Tunnel bind rejected by relay`, and tries again on the next relay in the list, after 1 s doubling to 60 s once each has refused. So a relay with `require_bind_auth` on can come up ahead of the manager's authorisations (one after v0.21.0 with a manager holds such a bind for them instead, refusing it once its hold has run out or at once when it has no room to hold it). Within 15 s of that relay closing the connection because it stops (edges after v0.118.0), the refusal is its restart: one Warning `Tunnel bind refused by a relay that has just restarted`, and another try every second ([above](#redundant-relay-failover)).

A native-UDP relay tunnel learns the same from the answer to each of its Registers, from a relay after v0.20.0: whether the peer has been heard there in the last 16 s, and for how long both sides have been. Its state is `waiting` while the peer is not heard there or the relay does not answer (`Tunnel peer disconnected: peer not heard by relay`, or `relay not heard`), and `ready` again when both are (`Tunnel ready again`). An older relay says only that both sides were latched once, so with one the tunnel is `ready` from then on. The edge registers again every 5 s whatever the relay holds, so a side the relay has cleared is latched again by its next Register. A direct tunnel's connection is its peer.

---

## Flow Configuration

A flow connects one or more inputs to any number of outputs, **by reference**. The inputs and outputs themselves are defined once at the top level.

```json
{
  "id": "main-feed",
  "name": "Main Program Feed",
  "enabled": true,
  "input_ids": ["srt-in-1", "srt-in-backup"],
  "output_ids": ["udp-out-1", "rtmp-out-1"]
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `id` | string | Yes | - | Unique identifier. Cannot be empty. Must be unique across all flows. |
| `name` | string | Yes | - | Human-readable display name. Cannot be empty. |
| `enabled` | boolean | No | `true` | Whether to auto-start this flow on startup or creation. |
| `input_ids` | array | No | `[]` | IDs of the inputs this flow uses. In a passthrough flow **at most one is active at a time**; the rest are standby, switched with a Take. In an assembled flow every member runs concurrently. May be empty — an empty list makes this an *output-only* flow that owns its outputs and consumes another flow's published inputs. |
| `output_ids` | array | No | `[]` | IDs of the outputs this flow feeds. May be empty — an empty list makes this an *input-host* flow that owns its inputs and publishes them for sibling flows to consume. |
| `media_analysis` | boolean | No | `true` | Enable media content analysis (codec, resolution, frame rate detection). |
| `thumbnail` | boolean | No | `true` | Enable thumbnail generation. |
| `thumbnail_program_number` | integer | No | `null` | When the input is an MPTS, render the thumbnail from this program only. Must be `> 0` if set. See [MPTS → SPTS filtering](#mpts--spts-filtering). |
| `thumbnail_interval_secs` | integer | No | `5` | Capture cadence, 1–60 s. Freeze detection samples on its own fixed floor, decoupled from this, so a fast preview does not false-trip "frozen". |
| `bandwidth_limit` | object | No | `null` | Per-flow bandwidth monitoring (RP 2129). See [Bandwidth Limit](#bandwidth-limit). |
| `bandwidth_profile` | string | No | auto | Broadcast-channel sizing: `"standard"` (TS contribution to ~500 Mbps), `"high_bitrate"` (0.5–3 Gbps compressed), `"uncompressed"` (ST 2110-20/-23, MXL). Auto-derived from the input set; set this only to override. |
| `assembly` | object | No | `null` | PID-bus assembly block. `null` (or `"kind": "passthrough"`) forwards the active input verbatim. `"spts"` / `"mpts"` builds a fresh MPEG-TS from elementary streams pulled off any of the flow's inputs. See [Flow Assembly (PID Bus)](/edge/flow-assembly/). |
| `content_analysis` | object | No | `null` | In-depth content analysis tier — `lite`, `audio_full` or `video_full`. Each tier is an independent subscriber that drops rather than backpressuring the media path. |
| `recording` | object | No | `null` | Continuous recording to disk for replay. See [Recording (Flow Attribute)](#recording-flow-attribute). |
| `master_clock` | object | No | `null` | Override the per-flow master clock. Auto-selected by flow role when unset — see [Master Clock & A/V Sync](/edge/clocking/). |
| `flow_group_id` | string | No | `null` | ST 2110 flow-group membership. |
| `clock_domain` | integer | No | `null` | PTP clock domain for ST 2110 flows. Advertised on NMOS IS-04. |

:::caution[Changing some fields restarts the flow]
Most edits are applied surgically — adding or removing an input, editing a standby input's definition, or adding an output does not interrupt what is on air.

Five flow-level fields are read once when the flow starts and therefore **force a full restart** when changed: `bandwidth_limit`, `content_analysis`, `recording`, `master_clock` and `assembly`. Changing a hitless leg list does the same.
:::

### Bandwidth Limit

Optional per-flow bandwidth monitoring for SMPTE RP 2129 trust boundary enforcement. Monitors the flow's input bitrate and takes action when it exceeds the configured limit for the grace period. Works with all input types (RTP, UDP, SRT, RTMP, RTSP, WebRTC).

```json
{
  "bandwidth_limit": {
    "max_bitrate_mbps": 25.0,
    "action": "alarm",
    "grace_period_secs": 5
  }
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `max_bitrate_mbps` | float | Yes | - | Expected maximum bitrate in Mbps. Must be positive and at most 10000 (10 Gbps). |
| `action` | string | Yes | - | `"alarm"`: raise warning event + flag on dashboard. `"block"`: drop all packets until bandwidth normalizes. |
| `grace_period_secs` | integer | No | `5` | Seconds the bitrate must continuously exceed the limit before triggering (1-60). |

**Alarm action:** Emits a warning event and flags the flow on the dashboard. The flow continues operating. An info event is emitted when bitrate returns to normal.

**Block action:** Gates the flow — drops all incoming packets while bandwidth exceeds the limit. The flow stays alive and automatically resumes when bandwidth normalizes via a probe-and-check mechanism. Blocked packets are counted in `packets_filtered`.

:::note
This is distinct from `max_bitrate_mbps` on RTP input, which is a hard token-bucket rate limiter that drops excess packets immediately. `bandwidth_limit` monitors aggregate flow bitrate over time with a grace period and configurable response actions.
:::

---

## Input Types

Each entry in the top-level `inputs` array carries an `id`, a `name`, and a `type` discriminator selecting the variant. There are twenty-three:

`rtp`, `rtp_audio`, `udp`, `srt`, `rist`, `rtmp`, `rtsp`, `webrtc`, `whep`, `media_player`, `test_pattern`, `mosaic`, `bonded`, `replay`, `sdi`, `st2110_20`, `st2110_23`, `st2110_30`, `st2110_31`, `st2110_40`, `mxl_video`, `mxl_audio`, `mxl_anc`.

The transport types are documented below. The five ST 2110 types and `rtp_audio` have their own section further down ([SMPTE ST 2110](#smpte-st-2110)); `mosaic` — the multiviewer wall compositor, feature-gated on `multiviewer` — is documented under [Multiviewer](/edge/multiviewer/); and the three `mxl_*` types — feature-gated on `mxl`, whose library is probed at boot — under [MXL](/edge/mxl/).

### Fields shared across input types

| Field | Type | Default | Applies to | Description |
|-------|------|---------|-----------|-------------|
| `active` | boolean | `true` | All inputs | Every member of a flow runs and holds its connection (warm passive), but only the active one publishes to the flow's broadcast channel. In a passthrough flow at most one member is active at a time. Switched at runtime with `activate_input` / a Take — a whole-config push deliberately does **not** move it. |
| `group` | string | `null` | All inputs | Optional free-form tag for UI grouping. Max 64 characters. |
| `passthrough_clock` | boolean | `false` | TS-carrying inputs | Forward the source's PCR and PES timestamps **unchanged**. By default the edge regenerates them against its own master clock (encoder-style), which is what you want for a jittery or free-running source. Set `true` for relay / transparent-forwarder behaviour — and note it is **required** for [epoch lock](#epoch-lock-cross-node-alignment). |
| `ingress_dejitter_ms` | integer | `null` | RTP, UDP | De-jitter buffer depth, 20–2000 ms. Recovers the source rate from inter-PCR observations and releases packets paced at that rate, so analysers, the PCR PLL, the PID bus and every output see a smooth cadence regardless of network jitter. Cooperates with SMPTE 2022-7 — it runs after the merge. Unset falls back to the node-wide [`tuning.ingress_dejitter_ms`](#node-tuning); with that unset too, this input runs ingress passthrough. |
| `ingress_residence_ms` | integer | `max(4 × setpoint, 250)` | RTP, UDP | Hard-shed residence cap for this input's de-jitter buffer, `ingress_dejitter_ms + 40` – 5000 ms. A packet older than the cap is shed rather than released late, which is what bounds ingress latency when a burst or a source-rate offset outruns the servo's ±5 % authority. Unset falls back to the node-wide [`tuning.ingress_residence_ms`](#node-tuning). **Rejected at config load without `ingress_dejitter_ms` on the same input** — there is no buffer to cap, so accepting it would be a silent no-op. |
| `ingress_delay_ms` | integer | `null` | RTP, UDP, SRT, RTMP, RTSP | Fixed delay line ahead of the flow, 0–1000 ms. Unlike the `ingress_dejitter_ms` servo it **preserves** jitter — it shifts every packet by the same amount rather than re-pacing. Setting both on one input logs a warning and de-jitter wins. On an SRT input it stacks on top of `latency_ms` (libsrt's own jitter buffer), which is usually redundant and raises a Warning `srt` event. |
| `interface_binding` | object | `null` | Most inputs and outputs | Pin this endpoint to a specific NIC by name. Also honoured per-leg inside 2022-7 redundancy. A per-endpoint copy inside [native SRT bonding](#native-libsrt-srt-bonding-socket-groups) binds that member's source when its `local_addr` is unset, resolved again on every connect. |

:::note[Transcoding is available on the input side too]
`audio_encode`, its companion `transcode`, and `video_encode` are accepted on **eleven** input types — `rtp`, `udp`, `srt`, `rist`, `rtmp`, `rtsp`, `webrtc`, `whep`, `media_player`, `replay` and `test_pattern` — not only on outputs.

Normalising a feed once at ingress amortises the codec cost across every output attached to the flow, instead of paying it per output. The blocks take the same shape wherever they appear: see [Audio Gateway](/edge/audio-gateway/#the-audio_encode-block--compressed-audio-egress-rtmp--hls--webrtc) for `audio_encode` / `transcode` and the [Codec matrix](/edge/codec-matrix/) for `video_encode`.
:::

:::note[passthrough_clock and clock regeneration are opposites]
Leave `passthrough_clock` unset (regeneration on) for ordinary contribution — it re-anchors output timing to a clean local reference.

Set it to `true` when the source timing must reach the wire untouched: transparent forwarding, and any output participating in cross-node alignment. You cannot have both on the same input.
:::

### RTP Input

Receives RTP-wrapped MPEG-TS packets (SMPTE ST 2022-2). Requires valid RTP v2 headers. Supports unicast, multicast, IPv4, and IPv6. For raw TS without RTP headers, use the UDP input type.

```json
{
  "type": "rtp",
  "bind_addr": "239.1.1.1:5000",
  "interface_addr": "192.168.1.100",
  "fec_decode": {
    "columns": 8,
    "rows": 8
  },
  "allowed_sources": ["10.0.0.1"],
  "allowed_payload_types": [33],
  "max_bitrate_mbps": 100.0,
  "tr07_mode": true
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | - | Must be `"rtp"`. |
| `bind_addr` | string | Yes | - | Local socket address to bind (`ip:port`). For multicast, use the group address (e.g., `"239.1.1.1:5000"`). For unicast, use `"0.0.0.0:5000"`. IPv6: `"[::]:5000"` or `"[ff7e::1]:5000"`. |
| `interface_addr` | string | No | `null` | Network interface IP for multicast group join. Required for multicast on multi-homed hosts. Must be the same address family as `bind_addr`. |
| `source_addr` | string | No | `null` | Source-Specific Multicast (S,G) filter — join only this sender's traffic. See [Multicast reception](#multicast-reception-ssm-asm-and-socket-binding). |
| `fec_decode` | object | No | `null` | SMPTE 2022-1 FEC decode parameters. See [FEC Configuration](#smpte-2022-1-fec-configuration). |
| `tr07_mode` | boolean | No | `null` | Enable VSF TR-07 mode to detect and report JPEG XS streams in the transport stream. |
| `allowed_sources` | array of strings | No | `null` | Source IP allow-list (RP 2129 C5). Only RTP packets from these source IPs are accepted. Each entry must be a valid IP address. When `null`, all sources are allowed. |
| `allowed_payload_types` | array of integers | No | `null` | RTP payload type allow-list (RP 2129 U4). Only packets with these PT values (0-127) are accepted. When `null`, all payload types are allowed. |
| `max_bitrate_mbps` | float | No | `null` | Maximum ingress bitrate in megabits per second (RP 2129 C7). Excess packets are dropped. Must be positive. When `null`, no rate limiting is applied. |
| `redundancy` | object | No | `null` | SMPTE 2022-7 second leg; the parent `bind_addr` is leg 1. `{ "bind_addr", "interface_addr", "source_addr", "interface_binding", "path_differential_ms" }` — leg 2's socket, its multicast join interface, SSM source and NIC pin. Both legs feed one merger keyed on the RTP sequence number, and `fec_decode` runs on each leg ahead of it. **`path_differential_ms`** (5–2000 ms, unset by default): unset, each sequence number is forwarded as it first arrives; set, every packet is held that long from its first arrival on either leg and released in sequence order, so the later leg fills what the earlier lost as long as its copy arrives within the hold. Set it above the legs' path-delay difference, with headroom; the input then runs that much later, constantly, and the hold keeps at most 12 000 packets. The input's `packets_lost` counts what the pair lost, not either leg's gaps (up to and including v0.116.0 it stayed 0 on a 2022-7 input). This buffered merger publishes `buffered_hitless` stats and raises the `redundancy_leg_dropped` / `redundancy_leg_recovered` / `redundancy_both_legs_down` and `redundancy_ssrc_mismatch` events ([Events](/edge/events-and-alarms/#smpte-2022-7-redundancy-redundancy)). |

**Validation rules:**
- `bind_addr` must be a valid `ip:port` socket address.
- `interface_addr` must be a valid IP address (no port) in the same address family as `bind_addr`.
- `allowed_payload_types` values must be 0-127.
- `max_bitrate_mbps` must be positive.
- `redundancy.bind_addr` must be in the same address family as `bind_addr`, and `redundancy.path_differential_ms` 5–2000.

### UDP Input

Receives raw UDP datagrams without requiring RTP headers. Suitable for raw MPEG-TS over UDP from OBS, ffmpeg (`-f mpegts udp://`), srt-live-transmit, VLC, or any source that sends plain TS.

```json
{
  "type": "udp",
  "bind_addr": "0.0.0.0:5000",
  "interface_addr": "192.168.1.100"
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | - | Must be `"udp"`. |
| `bind_addr` | string | Yes | - | Local socket address to bind (`ip:port`). For multicast, use the group address. |
| `interface_addr` | string | No | `null` | Network interface IP for multicast group join. Must be the same address family as `bind_addr`. |
| `source_addr` | string | No | `null` | Source-Specific Multicast (S,G) filter — join only this sender's traffic. See [Multicast reception](#multicast-reception-ssm-asm-and-socket-binding). |

**Validation rules:**
- `bind_addr` must be a valid `ip:port` socket address.
- `interface_addr` must be a valid IP address in the same address family as `bind_addr`.

### Multicast reception: SSM, ASM and socket binding

Applies to the `rtp` and `udp` inputs above, to all five ST 2110 input types and `rtp_audio`, and to each leg of a 2022-7 `redundancy` block — every one of those carries its own `source_addr`, so a Red/Blue plant whose two paths have different source IPs can filter each leg independently. The RIST input has no `source_addr`.

**ASM (any-source) is the default.** Leaving `source_addr` unset issues a plain `IP_ADD_MEMBERSHIP` join: the host accepts traffic sent to the group from any sender, and a mis-configured second encoder on the same group is indistinguishable from the real one.

**SSM (source-specific)** sets `source_addr` to the sender's **unicast** address and issues an `IP_ADD_SOURCE_MEMBERSHIP` join instead, so the kernel filters in the network stack. Validation rejects a `source_addr` when `bind_addr` is not multicast (there is no group to filter), a multicast `source_addr`, and an address-family mismatch between the two. Edges through v0.119.0 get an IPv4 SSM join wrong: the kernel refuses it and the input does not start.

**How the receive socket binds.** On Linux the socket is bound to `<group>:<port>`, so two inputs on the same port subscribed to different groups each see only their own group's traffic. `SO_REUSEADDR` stays set, so several inputs may still deliberately share one `<group>:<port>`. If the group-address bind is refused the edge falls back to the wildcard `0.0.0.0:<port>` / `[::]:<port>` and logs a warning naming the group and "no same-port group isolation" — there is no event and no config surface for that fallback, so it is a log line to watch for. Non-Linux hosts always bind the wildcard and therefore have **no** same-port group isolation: every socket on that port sees every group any socket on the host has joined.

### SRT Input

Receives RTP encapsulated in SRT. Supports caller, listener, and rendezvous modes with optional encryption and SMPTE 2022-7 redundancy.

```json
{
  "type": "srt",
  "mode": "listener",
  "local_addr": "0.0.0.0:9000",
  "remote_addr": null,
  "latency_ms": 500,
  "passphrase": "my-encryption-key",
  "aes_key_len": 32,
  "crypto_mode": "aes-gcm",
  "redundancy": {
    "mode": "listener",
    "local_addr": "0.0.0.0:9001",
    "latency_ms": 500,
    "passphrase": "my-encryption-key",
    "aes_key_len": 32,
    "crypto_mode": "aes-gcm"
  }
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | - | Must be `"srt"`. |
| `mode` | string | Yes | - | SRT connection mode: `"caller"`, `"listener"`, or `"rendezvous"`. See [SRT Connection Modes](#srt-connection-modes). |
| `local_addr` | string | Conditional | `null` | Listen address (`ip:port`) — **required** for `listener` and `rendezvous`. For `caller` it is the optional **source** bind: omit it and the socket binds `0.0.0.0:0` (ephemeral). Never set it equal to `remote_addr` on a caller; validation rejects that as a self-connect. |
| `remote_addr` | string | Conditional | `null` | Remote address to connect to. Required for `caller` and `rendezvous` modes. |
| `latency_ms` | integer | No | `120` | SRT receive latency buffer in milliseconds. Higher values provide more resilience to network jitter at the cost of increased delay. |
| `passphrase` | string | No | `null` | AES encryption passphrase. Must be 10-79 characters. When `null`, encryption is disabled. |
| `aes_key_len` | integer | No | `16` | AES key length in bytes: `16` (AES-128), `24` (AES-192), or `32` (AES-256). Only meaningful if `passphrase` is set. |
| `crypto_mode` | string | No | `null` | Cipher mode: `"aes-ctr"` (default) or `"aes-gcm"` (authenticated encryption). AES-GCM requires libsrt >= 1.5.2 on the peer and only supports AES-128/256 (not AES-192). |
| `redundancy` | object | No | `null` | SMPTE 2022-7 redundancy configuration for a second SRT leg, with the optional `path_differential_ms` hold on an input. See [SRT Redundancy](#smpte-2022-7-srt-redundancy). |

**Validation rules:**
- `local_addr` is required for `listener` and `rendezvous` modes; on a `caller` it is optional, and when present must not equal `remote_addr`. Any value given must be a valid socket address.
- `remote_addr` is required for `caller` and `rendezvous` modes and must be a valid socket address.
- `passphrase` must be 10-79 characters.
- `aes_key_len` must be 16, 24, or 32.
- `crypto_mode` must be `"aes-ctr"` or `"aes-gcm"`. AES-GCM with `aes_key_len` 24 is rejected.
- `redundancy.path_differential_ms`, when set, must be 5–2000.

**A caller reconnecting across a listener restart.** When a caller's connection came up just as the listening input's flow stopped, the SRT library could be left holding it with nothing reading it: the caller stayed connected and sent the whole stream to nothing, and the restarted listener on the port never heard from it, even across further restarts; only restarting the caller recovered it. After v0.116.0 such an unclaimed connection is closed, so the caller sees it drop and redials. The same holds for a 2022-7 or bonded listener leg and for an SRT listener output.

**Payload format.** The input works out for itself whether the sender carries RTP/TS (SMPTE ST 2022-2: an RTP version 2 header ahead of the TS) or raw TS (OBS, ffmpeg, srt-live-transmit, Haivision: at least 188 bytes starting with the 0x47 sync byte). It settles the format on the first datagram that can tell and keeps it across reconnects; a 2022-7 pair settles it once for the pair, from whichever leg delivers first, and afresh only after both legs are lost. A datagram made only of NULL-PID (0x1FFF) packets cannot tell: it is a sender's idle keepalive — a bilbycast flow sends one at its start and whenever its input falls silent — and is raw TS whatever framing the media takes. Until the format is settled such datagrams are dropped, neither published nor counted (as packets or as loss), and the next datagram decides. Data that is neither RTP nor TS is taken for raw TS, on a 2022-7 pair as on a single socket. Once the format is RTP/TS, any datagram that is not RTP is dropped. A single-socket input (listener, caller or bonded) follows a sender that changes framing, or one that misled it at the start: 50 datagrams in a row clearly in the other framing — an RTP version 2 header over whole TS packets, or whole TS packets alone that are not all NULL — re-settle it, with the Warning `srt_payload_format_changed` (`details.from` / `.to`: `rtp_ts` / `raw_ts`). Until the run completes, such datagrams are dropped. A datagram in the settled framing starts the count again, so the few raw PSI datagrams an older bilbycast sender puts into an RTP stream at a Take never move it. A 2022-7 pair is not rechecked; it settles afresh only after both legs are lost. Up to and including v0.116.0 the first settle held for the input's life, so a sender restarted with the other framing was dropped for good; and a keepalive arriving first settled raw TS, and every RTP datagram after it was published with its RTP header inside the TS — corrupt output until the input restarted (on a 2022-7 pair, until both legs were lost), with a false `redundancy_failover_mode` Warning — and a 2022-7 pair fed data that was neither RTP nor TS raised that Warning on every datagram.

#### SRT advanced socket parameters

Beyond the fields above, an SRT input or output accepts the full libsrt socket-tuning set. Every field below is optional and sits on **both** `srt` inputs and `srt` outputs, with identical names and identical bounds — one validator serves both sides. Unset means "leave libsrt's own default alone"; the Default column is libsrt's value, not something the edge writes. Under [native SRT bonding](#native-libsrt-srt-bonding-socket-groups) these are parent-level settings and apply to **all** members uniformly.

| Field | Type | Default | Bounds / notes |
|-------|------|---------|----------------|
| `recv_latency_ms` | integer | `latency_ms` | Receiver-side latency override — how long the receiver buffers before delivering. Overrides `latency_ms` for the receive direction only. |
| `peer_latency_ms` | integer | `latency_ms` | Sender-side latency override — the minimum latency the sender asks the receiver to hold. |
| `peer_idle_timeout_secs` | integer | `30` | Drop the connection after this long with no data. 30 s suits broadcast; lower it only if you want faster failover than SRT's own recovery. |
| `stream_id` | string | unset | Max **512** characters (SRT spec). Callers send it in the handshake for identification; a listener that sets it accepts only matching connections. Plain strings and the structured `#!::key=value,…` form both work. |
| `packet_filter` | string | unset | SRT FEC, e.g. `"fec,cols:10,rows:5,layout:staircase,arq:onreq"`. Max 512 chars; `cols` and `rows` each 1–256. Negotiated in the handshake, so **both peers must agree**. **Rejected in `rendezvous` mode** — libsrt 1.5.5 cannot negotiate the filter extension when both sides induct simultaneously, and the handshake silently loops on retry. |
| `max_bw` | integer | unset (libsrt default) | Total send-rate cap in **bytes/sec**. Must be `>= 0` when set; `0` means unlimited. |
| `input_bw` | integer | `0` (auto) | Estimated input rate in bytes/sec, feeding congestion control. `0` auto-detects from the data rate. |
| `overhead_bw` | integer | `25` | Retransmission headroom as a **percentage** over the input rate. Range **5–100**. |
| `max_rexmit_bw` | integer | `-1` | Retransmission bandwidth cap in bytes/sec (token-bucket shaper). `-1` unlimited, `0` disables retransmission entirely, `> 0` caps it. Values below `-1` are rejected. |
| `retransmit_algo` | string | `"default"` | `"default"` or `"reduced"` (libsrt 1.5.5's efficient algorithm). |
| `send_drop_delay` | integer | `-1` | Extra delay in ms before the sender drops a packet. `-1` = off. Must be `>= -1`. |
| `loss_max_ttl` | integer | `0` | Reorder tolerance in packets. `0` = adaptive. Must be `>= 0`. |
| `tlpkt_drop` | boolean | `true` in live mode | Too-late packet drop: discard packets that arrive after their TSBPD deadline. Turn **off** for recording / archival paths where completeness beats timeliness. |
| `flight_flag_size` | integer | `25600` | Flow-control window, in packets. Must be `>= 32`. |
| `send_buffer_size` | integer | `8192` | Send buffer, in packets. Must be `>= 32`. |
| `recv_buffer_size` | integer | `8192` | Receive buffer, in packets. Must be `>= 32`. |
| `payload_size` | integer | `1316` | Bytes of payload per SRT packet. Range **188–1456**. `1316 = 7 × 188` is the MPEG-TS-aligned default. |
| `mss` | integer | `1500` | Maximum Segment Size in bytes, including the SRT header. Range **76–9000**. Lower it for VPN / tunnel paths that fragment; raise it for jumbo frames. |
| `ip_tos` | integer | `0` | `IP_TOS` byte (DSCP × 4 + ECN). Range **0–255**. |
| `ip_ttl` | integer | `64` | IP Time To Live. Range **1–255**. |
| `connect_timeout_secs` | integer | `3` | Caller/rendezvous connect timeout. |
| `enforced_encryption` | boolean | `true` | Reject peers that do not present matching encryption. |
| `km_refresh_rate` | integer | ~16 M | Key-material refresh period, in packets. Must be `> 0`. |
| `km_pre_announce` | integer | `4096` | Packets of advance notice before a key refresh. Must be `> 0`. |
| `external_address` | string | unset | Public `host:port` this listener is reachable on from outside (a firewall port-forward). Listener mode only. **Hint to the manager UI** — the edge binds `local_addr` and ignores this semantically; the manager's topology matcher uses it so cross-NAT links draw correctly. |

### RIST Input

Receives RIST Simple Profile (VSF TR-06-1:2020) — reliable RTP transport with RTCP NACK-based retransmission. Interoperable with librist `ristsender` / `ristreceiver`. RIST is always compiled in — there is no feature flag. It binds an even RTP port `P` locally and RTCP on `P+1`, learning the peer's RTCP address dynamically. Optional SMPTE 2022-7 redundancy merges a second RIST leg.

```json
{
  "type": "rist",
  "bind_addr": "0.0.0.0:6000",
  "buffer_ms": 1000,
  "max_nack_retries": 10,
  "rtcp_interval_ms": 100
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | - | Must be `"rist"`. |
| `bind_addr` | string | Yes | - | Local socket address to bind (`ip:port`). The port **must be even** — RIST binds RTCP on `port+1`. |
| `buffer_ms` | integer | No | `1000` | Receiver jitter / retransmit buffer depth in milliseconds. Range 50–30000. |
| `max_nack_retries` | integer | No | `10` | Maximum NACK retransmission attempts per lost packet. |
| `cname` | string | No | `null` | CNAME emitted in RTCP SDES packets. Auto-generated when absent. |
| `rtcp_interval_ms` | integer | No | `null` | RTCP emission interval in milliseconds (TR-06-1 requires ≤ 100 ms). |
| `redundancy` | object | No | `null` | SMPTE 2022-7 redundancy — the primary `bind_addr` is leg 1; this defines leg 2. |
| `external_address` | string | No | `null` | Optional public `host:port` reachable from outside this node's network (advertised, not consumed). |
| `pid_map` / `pid_overrides` | object | No | `null` | TS PID rewriting on the ingested stream. See [TS PID remapping](#ts-pid-remapping-pid_map-and-pid_overrides). RIST has **no** `source_addr` — SSM filtering is not available on this input type. |

### RTMP Input

Accepts incoming RTMP publish connections from OBS, ffmpeg, Wirecast, etc.

```json
{
  "type": "rtmp",
  "listen_addr": "0.0.0.0:1935",
  "app": "live",
  "stream_key": "my_secret_key"
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | - | Must be `"rtmp"`. |
| `listen_addr` | string | Yes | - | Local socket address to accept publishers on, e.g. `"0.0.0.0:1935"`. |
| `external_address` | string | No | `null` | Public `host:port` this listener is reachable on from outside. Advertised to the manager's topology matcher only — the edge binds `listen_addr` regardless. |
| `app` | string | No | `"live"` | The RTMP URL's application (path) component. A publisher connecting to another app is refused. |
| `stream_key` | string | No | `null` | Expected stream key. `null` accepts any key. |
| `max_publishers` | integer | No | `1` | **Accepted but currently inert** — nothing in the RTMP server reads it. The real ceiling is a hard-coded 8 concurrent connections per RTMP input, enforced by a semaphore in the accept loop and not operator-settable. One publish is on air at a time: the newest takes over with its first H.264 or AAC frame, and what an older one still sends is dropped until the newer ends. Up to and including v0.117.0 two publishers at once were muxed into each other. |

`audio_encode`, `transcode`, `video_encode`, `program_number`, `pid_map` and `pid_overrides` are also accepted here — see the sections those fields link to elsewhere on this page. `passthrough_clock` and `ingress_delay_ms` are covered by the [shared input-field table](#fields-shared-across-input-types).

### RTSP Input

Pulls H.264 or H.265/HEVC video and AAC audio from RTSP sources (IP cameras, media servers). Uses the `retina` RTSP client with automatic reconnection. Produces MPEG-TS with proper PAT/PMT program tables. Audio-only streams are supported (PAT/PMT are emitted even without video).

```json
{
  "type": "rtsp",
  "rtsp_url": "rtsp://camera.local:554/stream1",
  "username": "admin",
  "password": "secret",
  "transport": "tcp"
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | - | Must be `"rtsp"`. |
| `rtsp_url` | string | Yes | - | RTSP source URL. Must start with `rtsp://`: the RTSP client speaks no TLS, so an edit refuses `rtsps://`. Credentials in the URL (`rtsp://user:pass@camera/…`) are used unless `username` and `password` are both set; percent-encode a `#`, `/`, `?` or `@` in them (`%23`, `%2F`, `%3F`, `%40`), or use the two fields. Logs, events and stats never show the password. |
| `username` | string | No | `null` | RTSP authentication username (Digest or Basic). |
| `password` | string | No | `null` | RTSP authentication password. |
| `transport` | string | No | `"tcp"` | `"tcp"` (interleaved, reliable) or `"udp"` (lower latency). |
| `timeout_secs` | integer | No | `10` | 1–300 seconds. How long the input waits on the camera: for a session's setup (connect, DESCRIBE, SETUP and PLAY together) and, once the session plays, for its first video or audio frame and for each one after it (the receive watchdog, below). Past it the session is given up and retried after `reconnect_delay_secs`. |
| `reconnect_delay_secs` | integer | No | `5` | Delay between reconnection attempts on failure. |

**The receive watchdog.** A session that plays but delivers no video or audio frame for `timeout_secs` — counted from PLAY until its first frame, then from each frame — is given up and retried, like a lost session. Only a frame counts: an RTCP sender report shows the camera is alive, not that its media is arriving. It catches a camera that answers PLAY and sends nothing the RTSP client keeps — RTP blocked on the way back (`transport: "udp"` through NAT or a firewall), or RTP whose payload type differs from the SDP's `rtpmap` with no `ssrc` in the SETUP reply, which the client drops — and one that stops sending while it keeps the session open. A frame counts once it reaches the input, so an input kept busy past `timeout_secs` (an ingress transcode opening its encoder) does not give up a session whose frames are waiting. The watchdog is per session, not per stream: a session whose video stops while its audio still arrives carries on. The camera is reported once per episode — one Warning `rtsp_no_media`, then one Info `rtsp_media_restored` when a session delivers a frame again (see [Events and Alarms](/edge/events-and-alarms/#rtsp-rtsp)) — and the flow's health shows `no_data` meanwhile.

:::caution[Upgrading from v0.118.0 or earlier: `timeout_secs` now bounds the wait for media too]
Up to v0.118.0 the input had no receive watchdog: such a session showed `RTSP connected` and sat silent until the camera closed the connection. An input set to a few seconds against a camera whose frames come further apart than that (a very low frame rate, or a stream that pauses while nothing moves), or whose first frame comes later than that after PLAY, now reconnects every `timeout_secs` + `reconnect_delay_secs`, with one `rtsp_no_media`. Raise the value (the default is 10). In the manager's RTSP input form this is the field labelled *Connect Timeout (s)*.
:::

### WebRTC/WHIP Input

Accepts WebRTC contributions from publishers (OBS, browsers) via the WHIP protocol (RFC 9725). The `webrtc` feature is enabled by default.

```json
{
  "type": "webrtc",
  "bearer_token": "my-auth-token"
}
```

Publishers POST an SDP offer to `/api/v1/flows/{flow_id}/whip` and receive an SDP answer. The Bearer token (if configured) must be included in the `Authorization` header, on the offer and on the session `DELETE` alike; it stands in for the node's JWT rather than beside it, so a publisher on an auth-enabled node sends the flow's token alone.

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | - | Must be `"webrtc"`. |
| `bearer_token` | string | No | `null` | When set, the flow's two `/whip` routes (the offer and the session `DELETE`) take `Authorization: Bearer <this token>` and nothing else — no node JWT is needed beside it, and one in its place is refused 401, whether `server.auth` is on or off. When unset, the node's own API auth applies (a valid JWT when `server.auth` is on, else open). Up to v0.118.0 the node's JWT was required as well, so a token here could not be used on an auth-enabled node. See [Security](/edge/security/). |
| `video_only` | boolean | No | `false` | Ignore audio tracks from publisher. |
| `public_ip` | string | No | `null` | Public IP to advertise in ICE candidates (for NAT traversal). |
| `stun_server` | string | No | `null` | STUN server URL for ICE candidate gathering. |

**Track layout.** The publish's H.264 and Opus are remuxed into a single-program TS. A track the publish negotiated and does not send — a camera offered and never sent, or one the publisher stops sending — leaves the PMT, with a version bump, once the other track has run 3 s without it; when that is the video, the PCR moves to the Opus. The track's next frame brings it back. A track negotiated after the media began joins the PMT with a version bump. Up to and including v0.116.0 the PMT went on naming a silent video PID as PCR_PID, so such a publish carried no PCR at all, and a late audio track joined without a version bump, so a receiver holding the PMT by its version never saw it.

### WHEP Input

Pulls media from an external WHEP server. The edge acts as a WHEP client. The `webrtc` feature is enabled by default.

```json
{
  "type": "whep",
  "whep_url": "https://server.example.com/whep/stream",
  "bearer_token": "optional-token"
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | - | Must be `"whep"`. |
| `whep_url` | string | Yes | - | WHEP endpoint URL to pull from. |
| `bearer_token` | string | No | `null` | Bearer token for WHEP authentication. |
| `video_only` | boolean | No | `false` | Receive only video (ignore audio). |
| `accept_self_signed_cert` | boolean | No | **`true`** | Skip TLS certificate validation when pulling from the WHEP server. It defaults to **true** for historical compatibility — set it `false` for any production pull from an external server. Unlike the `manager` block's identically-named field, this one is **not** gated by `BILBYCAST_ALLOW_INSECURE`. |
| `cert_fingerprint` | string | No | `null` | SHA-256 fingerprint of the expected WHEP server's leaf certificate (colon-separated hex). When set, full CA-chain validation runs **and** the leaf must match — it overrides `accept_self_signed_cert`. |
| `program_number` | integer | No | `null` | MPTS program selector for the synthesised TS. Must be `> 0` if set. |
| `pid_map` | object | No | `null` | Flat source-PID → target-PID rewrite. See [TS PID remapping](#ts-pid-remapping-pid_map-and-pid_overrides). |
| `pid_overrides` | object | No | `null` | Per-program PID pinning. Synthetic-TS path, so exactly one entry keyed `1`. |
| `audio_encode` / `transcode` / `video_encode` | object | No | `null` | Optional input-side re-encode blocks, normalising the pulled feed once at ingress. An `audio_encode` here re-encodes the server's Opus to the configured codec. |

**What a pull carries.** The pull's H.264 and Opus are remuxed into a single-program TS on one timeline, starting 100 ms in, with the Opus in the Opus-in-TS carriage ffmpeg reads. The layout starts from the tracks the server's answer accepted — video and Opus, video alone (`video_only`, or a server that refuses Opus), or **Opus alone** (a server that refuses H.264), when the Opus carries the PCR — and then follows what the server actually sends, since an answer accepts a track whether or not anything will be sent on it (another edge's WHEP output accepts H.264 from a flow with no video). A track that sends no frame while the other runs **3 s** leaves the PMT, with a version bump; when that is the video, the PCR moves to the Opus. The track's next frame brings it back. A pause of both tracks, a network outage say, does not count. So a pull of audio alone carries no PCR for its first 3 s, a pull of video alone lists an Opus stream for its first 3 s, and a first picture up to about 2.5 s behind the audio (a server that sends video from the source's next IDR) neither leaves the PMT nor moves the PCR.

An answer that accepts neither H.264 nor Opus, or that the input cannot apply, raises the Warning `whep_answer_unusable` once per episode, and the input pulls again after its backoff (1 s, doubling to 30 s). However a pull ends, its resource on the server is released with a `DELETE` to the answer's `Location`, in the background and bounded to 10 s.

Up to and including v0.116.0 the input muxed the video alone, on the server's raw RTP timestamps: an A/V pull lost its audio, a pull of a server sending no video published nothing but NULL keepalives, an answer the input could not apply was a log line only, and every reconnect left the previous pull's resource to the server's own timeout. Outputs of a WHEP-input flow now receive Opus where the server sends it: a WebRTC output passes it through, and RTMP and CMAF outputs, which cannot publish Opus-in-TS, raise `audio_codec_unpublishable` for it.

### Media Player Input

Replays one or more local files (MPEG-TS, MP4 / MOV / MKV, or still images) as a paced fresh MPEG-TS feed onto the flow's broadcast channel, so every output type works unchanged. The marquee use case is a slate / standby fallback on a PID-bus Hitless leg of an assembled flow — the live primary takes precedence; if it stalls past the hitless threshold, playback of the local file kicks in transparently. Files live under the edge's media library directory (`BILBYCAST_MEDIA_DIR`) and are uploaded from the manager.

```json
{
  "type": "media_player",
  "id": "slate-1",
  "name": "Standby slate",
  "sources": [
    { "kind": "ts",    "name": "loop.ts" },
    { "kind": "mp4",   "name": "promo.mp4" },
    { "kind": "image", "name": "slate.png", "fps": 5, "bitrate_kbps": 250, "audio_silence": true }
  ],
  "loop_playback": true,
  "shuffle": false,
  "paced_bitrate_bps": null
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | — | Must be `"media_player"`. |
| `sources` | array | Yes | — | 1–256 entries. Each is a source tagged by `kind` (`"ts"`, `"mp4"`, or `"image"`) with a `name` referencing a file in the media library. |
| `loop_playback` | boolean | No | `true` | Restart at the head of the playlist when the last source ends. |
| `shuffle` | boolean | No | `false` | Randomise source order each time the playlist starts. |
| `paced_bitrate_bps` | integer | No | `null` | TS-only override for the egress pacer when the source has no usable PCR. Range 100 000 – 200 000 000. Leave `null` to pace from PCR. |
| `program_number` | integer | No | `null` | MPTS program filter. Must be `> 0` if set. |
| `ts_packets_per_datagram` | integer | No | `7` | 188-byte TS packets bundled into each broadcast-channel / tunnel datagram. Range 1–348. |
| `pid_map` / `pid_overrides` | object | No | `null` | TS PID rewriting on the generated stream. Synthetic-TS path, so `pid_overrides` takes exactly one entry keyed `1`. See [TS PID remapping](#ts-pid-remapping-pid_map-and-pid_overrides). |
| `operator_control` | boolean | No | node default (on) | Run this player through the transition state machine — the path the manager's **Next** button drives. `false` pins this input to the legacy sequential loop, and a `Next` issued against it is answered `media_player_control_unavailable`. Unset falls back to [`tuning.media_player_controller`](#node-tuning). |
| `pcr_deadlines` | boolean | No | node default (on) | Pace this input's TS playout on deadlines anchored to the asset's own PCR. `false` selects the legacy byte-rate estimate, whose error integrates without bound on variable-bitrate assets. Per-input because the failure it guards against is *asset*-dependent — a spliced file whose PCR steps mid-asset — so one playlist can be moved without changing the node. Unset falls back to [`tuning.media_player_pcr_deadlines`](#node-tuning). |

**Source fields:** `kind` (`"ts"` / `"mp4"` / `"image"`) and `name` are required on every entry. Image sources also take `fps` (1–60, default 5), `bitrate_kbps` (50–50 000, default 250), and `audio_silence` (default `true`). `mp4` sources must be **plain (unfragmented)** H.264 + AAC — fragmented MP4 is rejected with a Critical `media_player_source_unsupported` event.

**A file cut mid-PES.** A TS capture usually starts inside a PES whose header is not in the file, and ends inside an audio frame. The player drops the leading continuation packets on every elementary stream (a packet carrying a PCR stays, adaptation-field-only), as it always did on the video; on an MPTS played whole whose first PAT lies past the first 512 KB, every PID is held to its first PES start until every program's PMT has been read. And before a file plays, its last 4 MB are read and each audio PID is cut after its last whole frame (ADTS, LATM / LOAS, MPEG audio, AC-3 / E-AC-3 — an E-AC-3 time slot whole), the PES that cut falls in declaring only what it keeps; an audio track the edge cannot frame (AC-4, DTS) loses its last PES when that PES is short of its declared length. This applies to every output, passthrough included, and costs only audio no decoder could play whole. Up to and including v0.116.0 the leading continuation packets went out on the audio and data PIDs and, at a loop or playlist splice, completed the previous file's truncated last frame: a burst of up to full scale in every re-encode once per loop, the first 0.3 s of the next loop's audio lost on a TS output re-encoding the track, and — on audio that straddles its PES, as NHK's 1seg services carry it — a frame of garbage on every passthrough output at every loop.

**Loop period.** The next file's first PCR is placed 30 ms after the later of the previous file's last audio PTS and last PCR, which keeps every PID moving forward but pauses each loop for as long as the file's audio leads its PCR at its start. On a broadcast capture that is tens of milliseconds. ffmpeg's mpegts muxer starts its PCR 0.7 s ahead of its first timestamp (`-muxdelay`), so a file it made loops about 0.7 s longer than it plays, with its audio back about 0.7 s into each lap; mux such a file with a smaller `-muxdelay` (0.1 s, say) to loop it tight.

### TestPattern Input

Generates a synthetic colour-bars-and-tone test pattern as an MPEG-TS stream with H.264 video and AAC audio. Useful for end-to-end pipeline tests, smoke-testing newly-deployed flows, and exercising downstream gear without a real source.

```json
{
  "type": "test_pattern",
  "id": "in-test",
  "name": "Test pattern",
  "width": 1280,
  "height": 720,
  "fps": 25,
  "video_bitrate_kbps": 2000,
  "audio_enabled": true,
  "tone_hz": 1000.0,
  "tone_dbfs": -20.0,
  "av_sync_marker": false,
  "av_sync_style": "flash",
  "audio_channels": 2,
  "audio_content": "tone",
  "screen_id": "STUDIO A",
  "ts_packets_per_datagram": 7
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | — | Must be `"test_pattern"`. |
| `width` | integer | No | `1280` | Video width in pixels. Must be divisible by 2. |
| `height` | integer | No | `720` | Video height in pixels. Must be divisible by 2. |
| `fps` | integer | No | `25` | Frame rate. Range 1–60. |
| `video_bitrate_kbps` | integer | No | `2000` | Target video bitrate in kbit/s. |
| `audio_enabled` | boolean | No | `true` | When `false`, emits a video-only TS. |
| `tone_hz` | number | No | `1000.0` | Audio tone frequency. Range 50–8000. |
| `tone_dbfs` | number | No | `-20.0` | Audio level in dBFS (negative). `-20 dBFS` is the broadcast reference. |
| `av_sync_marker` | boolean | No | `false` | A/V-sync test mode (EBU R 49 / SMPTE 2-pop style). When `true`, the tone gates into a ~80 ms burst on the timecode second boundary and a visual marker appears on the same frames. Offset between audible pip and visible marker reads off directly as A/V skew. Overrides `audio_content` while on, and requires `audio_enabled = true`. |
| `av_sync_style` | string | No | `"flash"` | Visual style of that marker. `"flash"` — a corner luma patch that flashes on the beep (EBU R 49 / 2-pop). `"sweep"` — a dot orbits a ring once per second and the beep fires as it crosses 12 o'clock, so skew reads off the dot's position rather than off a memory of the flash. |
| `audio_channels` | integer | No | `2` | Synthetic audio channels. Legal values are `1`, `2`, `6`, `8` — the AAC channel modes the encoder can open (7 has none, so it is rejected at config load). Distinct from the SDI input's `0`/`2`/`8`/`16`. |
| `audio_content` | string | No | `"tone"` | What each channel carries. `"tone"` — the same sine on every channel, classic line-up. `"channel_ident"` — each channel announces its own 1-based number: a looped spoken digit when a voice clip is present in the testgen-voice directory (`BILBYCAST_TESTGEN_VOICE_DIR`), otherwise N counted beeps per cycle. |
| `channel_ident_layout` | string | No | `"sequential"` | How those idents are arranged in time, when `audio_content = "channel_ident"`. `"sequential"` — one channel per one-second slot, the BLITS / GLITS approach, so the numbers survive a summed downmix; N channels take N seconds per loop. `"simultaneous"` — every channel announces at once: right when soloing one channel at a time, a cacophony on a downmix. |
| `screen_id` | string | No | `null` | Burnt-in identifier near the top of frame so several generators are told apart on a multiviewer. Max 32 characters; rendered uppercase, and characters the 5×7 glyph set does not cover are dropped rather than rejected. |
| `ts_packets_per_datagram` | integer | No | `7` | Number of 188-byte MPEG-TS packets bundled into each UDP datagram on the flow's broadcast channel and the QUIC/UDP tunnel path (both forward each datagram unchanged). Range 1–348 (348 × 188 = 65424 B, the largest that fits one UDP datagram). Default `7` → 7 × 188 = 1316 B, the standard / SRT datagram size. Lower it (e.g. 4–5) for a constrained / low-MTU internet or cellular path where a big datagram IP-fragments and drops; raise it (8+) to test jumbo datagrams on a LAN. Independent of any downstream UDP/RTP/SRT output, which re-chunk to their own fixed 1316 B wire size. |
| `program_number` | integer | No | `null` | MPTS program selector. Must be `> 0` if set. |
| `pid_map` | object | No | `null` | Flat source-PID → target-PID rewrite. See [TS PID remapping](#ts-pid-remapping-pid_map-and-pid_overrides). |
| `pid_overrides` | object | No | `null` | Per-program PID pinning. Synthetic-TS path, so the map must hold exactly one entry keyed `1`. |
| `audio_encode` / `transcode` / `video_encode` | object | No | `null` | Optional input-side re-encode blocks — normalise the generated feed once at ingress rather than per output. |

Requires the edge build to include the `media-codecs` and `fdk-aac` features (both on by default).

### Bonded Input

Receives a media flow over the bilbycast multi-path bonding stack — the protocol that replaces appliances like Peplink/SpeedFusion with a media-aware bonded transport. Multiple network paths are aggregated for throughput and failover; per-packet sequencing reorders into a single ordered stream at this end.

```json
{
  "type": "bonded",
  "id": "in-bonded",
  "name": "Bonded receive",
  "bond_flow_id": 42,
  "hold_ms": 400,
  "keepalive_ms": 200,
  "paths": [
    { "id": 0, "name": "path-a", "weight_hint": 1, "transport": { "type": "udp", "bind": "0.0.0.0:7100" } },
    { "id": 1, "name": "path-b", "weight_hint": 1, "transport": { "type": "udp", "bind": "0.0.0.0:7102" } }
  ]
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | — | Must be `"bonded"`. |
| `bond_flow_id` | integer | Yes | — | Bond identifier; must match the sender's value. |
| `paths` | array | Yes | — | Receive legs, each with a unique `id`, a `name`, a `weight_hint`, and a `transport` block carrying that leg's own `bind` address. **There is no top-level `local_addr`** — bind addresses are per-leg. |
| `hold_ms` | integer | No | — | Reorder hold before a gap is declared. |
| `hold_max_ms` | integer | No | — | Upper bound on that hold. |
| `nack_delay_ms` / `max_nack_retries` | integer | No | — | Cross-leg ARQ timing and retry ceiling. |
| `keepalive_ms` | integer | No | `200` | Keepalive interval, which also drives per-path RTT / liveness. |
| `encryption_key` | string | No | `null` | 64 hex characters — the 32-byte ChaCha20-Poly1305 AEAD key opening the encrypted UDP and relay legs. Must match the sender's. It cannot cover a RIST leg, so a keyed bond with one is refused on every write route and, held in a config already, does not start (Critical `bond_rist_leg_unencrypted`). |
| `fec` | object | No | `null` | Proactive FEC; geometry must match the sender's. |
| `ingress_dejitter_ms` | integer | No | `null` | **Ignored on a bonded input** — setting it above 0 logs a warning and raises `bond_ingress_dejitter_ignored`. Use the hold / latency knobs instead. |
| `equalization` | string | No | `auto` | `auto` / `on` / `off` per-leg latency equalization. Should match the sender. |
| `max_bonding_latency_ms` | integer | No | derived | Equalization latency budget and loss-recovery deadline. |

The full Bonded protocol — path adapters, link selection, latency budgets — is covered in [Bonding](/edge/bonding/). The bonded sender at the other end uses the matching [Bonded Output](#bonded-output).

### Replay Input

Plays back a recording (or a single clip from a recording) onto a flow's broadcast channel as if it were a live source. Paced by PCR — only available when the edge was built with the `replay` feature (default on).

```json
{
  "type": "replay",
  "id": "in-replay",
  "name": "Replay",
  "recording_id": "record-flow",
  "clip_id": null,
  "start_paused": true,
  "loop_playback": false
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | — | Must be `"replay"`. |
| `recording_id` | string | Yes | — | Recording subdirectory under the replay root. |
| `clip_id` | string | No | `null` | When set, only that clip's `[in_pts, out_pts]` range plays. |
| `start_paused` | boolean | No | `true` | When `true`, the input idles on flow start until a `play_clip` / `cue_clip` command activates playback. |
| `loop_playback` | boolean | No | `false` | When `true`, restart at the beginning on EOF. |
| `pid_map` / `pid_overrides` | object | No | `null` | TS PID rewriting on playback. Synthetic-TS path, so `pid_overrides` takes exactly one entry keyed `1`. See [TS PID remapping](#ts-pid-remapping-pid_map-and-pid_overrides). |

Playback supports variable speed (0.1×–1.0× via `set_speed`), frame-step forward and back (`step_frame`), MP4 export of a clip or whole recording (`export_clip` / `export_recording`), and a recordings library (`list_recordings` / `delete_recording`). Full operator workflow: [Replay](/edge/replay/) and [Replay (operator UI)](/manager/replay/).

### SDI Input (Blackmagic DeckLink)

Captures SDI directly off a Blackmagic **DeckLink** card — video plus embedded audio — encodes in-process, and publishes a standard A+V MPEG-TS flow with no external SDI→IP converter in the path. Self-clocked (no PTP requirement). Gated on the `sdi-decklink` Cargo feature, which is compiled into every `*-full` release; the schema is always present so configs round-trip on builds without it, and the capability is advertised only when the host has Blackmagic Desktop Video and a card.

```json
{
  "type": "sdi",
  "id": "sdi1",
  "name": "SDI 1",
  "device": "DeckLink Quad (1)",
  "format": "auto",
  "pixel_format": "uyvy422",
  "audio_channels": 2,
  "video_encode": { "codec": "h264_nvenc", "chroma": "yuv420p", "bitrate_kbps": 10000, "gop_size": 50 }
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | — | Must be `"sdi"`. |
| `device` | string | Yes | — | DeckLink display name as listed by the boot probe and `HealthPayload.sdi_devices[]`, e.g. `"DeckLink Quad (1)"`. |
| `format` | string | No | `"auto"` | `"auto"` (card input-format detection — recommended) or a DeckLink mode FourCC (`"Hi50"`, `"Hp25"`, …). A forced mode that mismatches the source makes the card report no signal. 1080p23.98 and 1080p24 are `"23ps"` and `"24ps"`, not `"Hp23"` / `"Hp24"`: no card has those, and manager releases after v0.93.0 refuse them. |
| `pixel_format` | string | No | `"uyvy422"` | `"uyvy422"` (8-bit) is the only implemented format. `"v210"` is rejected at config load (no 10-bit unpacker). |
| `audio_channels` | integer | No | `2` | Embedded-audio channels to capture: `0` (video-only), `2`, `8`, or `16`. |
| `scte35_extraction` | boolean | No | `false` | Translate SCTE-104 VANC (DID `0x41` / SDID `0x07`) cue-out / cue-in / cancel into an SCTE-35 section on PID `0x01FC`, stream type `0x86`, in the egress TS. |
| `timecode_extraction` | boolean | No | `false` | Decode SMPTE 12M-2 ATC VANC timecode (DID `0x60`) into `InputStats.sdi_stats.timecode`. Continuous state, not an event — a locked source updates it every frame. |
| `captions_extraction` | boolean | No | `false` | Detect CEA-608/708 caption **presence** from VANC (DID `0x61`) — presence and cc_count only, no text decode. Fires `sdi_captions_detected` once per caption type per session. |
| `video_encode` | object | Yes | — | Mandatory H.264/HEVC encoder block. `chroma` must be `yuv420p` or `yuv422p`, `bit_depth` `8` (a constraint of the 8-bit 4:2:2 capture format); every backend is reachable, including `h264_auto` / `hevc_auto`. Backend / chroma / bit-depth support: [Codec matrix](/edge/codec-matrix/). |
| `audio_encode` | object | No | AAC-LC | AAC family only (`aac_lc` / `he_aac_v1` / `he_aac_v2`). Unset gives an AAC-LC default. |
| `pid_overrides` | object | No | `null` | Accepted and validated, but **not applied** on the SDI path — the capture pipeline runs no ingress post-process stage. |

Signal loss does **not** stop the stream — the card keeps delivering frames (bars/black) with the cable out and the edge keeps encoding them, so bitrate and `state` read healthy on a dead feed; `InputStats.sdi_stats.signal_present` is the honest indicator. Build prereqs, per-port health payload, and event catalogue: `bilbycast-edge/docs/sdi.md`.

---

## Output Types

Each output has a `type` discriminator. There are twenty:

`rtp`, `rtp_audio`, `udp`, `srt`, `rist`, `rtmp`, `hls`, `cmaf`, `webrtc`, `display`, `sdi`, `bonded`, `st2110_20`, `st2110_23`, `st2110_30`, `st2110_31`, `st2110_40`, `mxl_video`, `mxl_audio`, `mxl_anc`.

The five ST 2110 types and `rtp_audio` are covered in [SMPTE ST 2110](#smpte-st-2110) below; the three `mxl_*` types under [MXL](/edge/mxl/).

Four fields are shared by every output type:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `id` | string | — | Unique output ID. Cannot be empty; max 64 characters. |
| `name` | string | — | Human-readable display name. Max 256 characters. |
| `active` | boolean | `true` | A passive output stays in config but is never spawned by the engine — the flow loop skips it. Toggle it at runtime with `POST /api/v1/outputs/{id}/active`, no re-creation needed. |
| `group` | string | `null` | Optional free-form tag for UI grouping. Max 64 characters. |

### RTP Output

Sends RTP-wrapped MPEG-TS packets to a unicast or multicast destination. Supports SMPTE 2022-1 FEC encoding.

```json
{
  "type": "rtp",
  "id": "rtp-out-1",
  "name": "Local Playout",
  "dest_addr": "192.168.1.50:5004",
  "bind_addr": "192.168.1.100:0",
  "interface_addr": "192.168.1.100",
  "fec_encode": {
    "columns": 8,
    "rows": 8
  },
  "dscp": 46
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | - | Must be `"rtp"`. |
| `id` | string | Yes | - | Unique output ID within the flow. Cannot be empty. |
| `name` | string | Yes | - | Human-readable display name. |
| `dest_addr` | string | Yes | - | Destination socket address (`ip:port`). For multicast, use the group address (e.g., `"239.1.2.1:5004"`). IPv6: `"[::1]:5004"`. |
| `bind_addr` | string | No | `"0.0.0.0:0"` | Source bind address. Use to control the source IP/port of outgoing packets. Must be same address family as `dest_addr`. |
| `interface_addr` | string | No | `null` | Network interface IP for multicast send. Must be same address family as `dest_addr`. |
| `fec_encode` | object | No | `null` | SMPTE 2022-1 FEC encode parameters. See [FEC Configuration](#smpte-2022-1-fec-configuration). |
| `dscp` | integer | No | `46` | DSCP value for QoS marking (RP 2129 C10). Range 0-63. Default 46 = Expedited Forwarding (RFC 4594). |
| `program_number` | integer | No | `null` | MPTS → SPTS program filter. `null` = full MPTS passthrough; `Some(N)` = forward only program N as a rewritten single-program TS. Applied before FEC, so the receiver's FEC protects the filtered SPTS. Must be `> 0`. See [MPTS → SPTS filtering](#mpts--spts-filtering). |
| `redundancy` | object | No | `null` | SMPTE 2022-7 hitless redundancy — duplicate this output onto a second RTP leg. |
| `pid_map` | object | No | `null` | Flat source-PID → target-PID rewrite. See [TS PID remapping](#ts-pid-remapping-pid_map-and-pid_overrides). |
| `pid_overrides` | object | No | `null` | Per-program PID pinning for the transcoded elementary streams. See [TS PID remapping](#ts-pid-remapping-pid_map-and-pid_overrides). |
| `cbr_pad_to_kbps` | integer | No | `null` | Inflate the emitted TS to a stable CBR target by injecting NULL packets. Range 1000–1000000 kbit/s, and it must exceed the declared `audio_encode` + `video_encode` budget by at least 5 % or there is no room to pad. On a single-leg output it pads an RTP-framed flow too; up to and including v0.116.0 it padded one only when the output transcoded. Incompatible with `epoch_lock` — the padder seeds its budget from this node's own clock, so two members' inter-PCR byte streams diverge. |
| `delay` | object | No | `null` | Output delay for path synchronisation: `fixed` (0–10000 ms) or `target_ms` (1–10000 ms), each packet leaving that long after the input received it, or `target_frames` (0.01–300 video frames). A write that brings or changes it is refused out of range; a `config.json` already holding one loads. Held in a 64 MiB buffer per output, past which packets are dropped and reported (`output_delay_overflow`). See [Output Delay](/edge/supported-protocols/#output-delay-path-synchronisation). |
| `audio_encode` / `transcode` / `video_encode` | object | No | `null` | Optional egress re-encode blocks. See [Audio Gateway](/edge/audio-gateway/#the-audio_encode-block--compressed-audio-egress-rtmp--hls--webrtc) and [Video transcoding](/edge/supported-protocols/#video-transcoding-video_encode). |
| `interface_binding` | object | No | `null` | Pin this output to a named NIC. See the [shared field table](#fields-shared-across-input-types). |
| `egress_pacing` | string | No | auto | Wire-emission pacing model. See [Egress pacing](#egress-pacing). |
| `egress_buffer_ms` | integer | No | `null` | Servo de-jitter cushion. Only valid with `egress_pacing: "servo"`. See [Egress pacing](#egress-pacing). |
| `epoch_lock` | object | No | `null` | Cross-node egress alignment. See [Epoch lock](#epoch-lock-cross-node-alignment). |

**Validation rules:**
- `id` cannot be empty.
- `dest_addr`, `bind_addr`, and `interface_addr` must all use the same address family.
- `dscp` must be 0-63.
- `program_number` must be `> 0` if set (program_number 0 is reserved for the NIT).

**The RTP header it sends.** Every RTP output, single-leg and SMPTE 2022-7 alike, sends each datagram under an SSRC and contiguous sequence numbers of its own, seven TS packets to a datagram (1328 bytes with its header), whatever sizes the flow delivers them in: it re-cuts the flow's TS, raw TS and RTP alike, stripping an RTP datagram's whole upstream header (CSRCs and header extensions included). A short datagram — a Take's PAT and PMT, a slate's loop-splice remainder, a datagram `program_number` or a PID rewrite thinned — therefore goes out inside a full one, and every FEC column and row is protected. A tail of fewer than seven packets waits for the bytes after it, so once a short datagram has shifted the cut each datagram can wait up to one upstream datagram's interval longer (about 5 ms at 2 Mbit/s); each carries the RTP timestamp of the datagram its first byte came from. An RTP payload that is not whole TS packets (an essence) still goes out as it came. Its FEC protects contiguous numbers, and an upstream's gaps in numbering show only in the TS continuity counters, not in the output's sequence numbers. The RTP timestamp stays on one timeline across a Take: each input brings its own RTP timebase, so a step back, or a forward step of more than 10 s, continues from the last timestamp sent rather than jumping inside the one SSRC by however far apart the inputs' clocks are; an input's own steps, and a pause its clock runs through, pass as they come. Up to and including v0.116.0 an RTP-framed flow was re-wrapped datagram for datagram, so its short datagrams went out short and their FEC groups unprotected. The two legs of one 2022-7 output carry identical datagrams. Up to and including v0.116.0 a 2022-7 output forwarded an RTP-framed flow's datagrams with their upstream header while wrapping the raw-TS keepalives it sent in an input gap under its own SSRC, so a receiver saw two streams interleaved; and RTP carrying CSRCs or a header extension put those bytes ahead of the TS on a single-leg output, misaligning every packet.

:::caution[Pairing legs across two edges]
A receiver keyed on the upstream SSRC or sequence numbers now sees each output's own. In particular a downstream 2022-7 input, or a seq-aware Hitless slot, that merged this output with another edge's relay of the same source no longer merges: each edge numbers its own stream. That only ever worked on a flow passing the source's bytes unchanged (`passthrough_clock: true`, no program filter or PID rewrite) and never across the keepalives. For two legs a receiver can merge, take both from one 2022-7 output.
:::

### UDP Output

Sends raw MPEG-TS over UDP without RTP headers. Datagrams are TS-aligned (7×188 = 1316 bytes). If the input is RTP-wrapped, the whole RTP header is stripped, CSRCs and header extension included; up to and including v0.116.0 a fixed 12 bytes were, so RTP carrying either put those bytes ahead of the TS and misaligned every packet. Compatible with ffplay, VLC, and standard IP/TS multicast receivers.

```json
{
  "type": "udp",
  "id": "udp-out-1",
  "name": "Local Playout (raw TS)",
  "dest_addr": "192.168.1.50:5004",
  "dscp": 46
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | - | Must be `"udp"`. |
| `id` | string | Yes | - | Unique output ID within the flow. |
| `name` | string | Yes | - | Human-readable display name. |
| `dest_addr` | string | Yes | - | Destination socket address (`ip:port`). For multicast, use the group address. |
| `bind_addr` | string | No | `"0.0.0.0:0"` | Source bind address. Must be same address family as `dest_addr`. |
| `interface_addr` | string | No | `null` | Network interface IP for multicast send. |
| `dscp` | integer | No | `46` | DSCP value for QoS marking. Range 0-63. |
| `program_number` | integer | No | `null` | MPTS → SPTS program filter. `null` = full MPTS passthrough; `Some(N)` = forward only program N as a rewritten single-program TS. Must be `> 0`. See [MPTS → SPTS filtering](#mpts--spts-filtering). |
| `transport_mode` | string | No | `null` | Set to `"audio_302m"` to ship 48 kHz LPCM as SMPTE 302M-in-MPEG-TS. Mutually exclusive with `program_number`, `pid_map`, `audio_encode` and `video_encode`. |
| `pid_map` | object | No | `null` | Flat source-PID → target-PID rewrite. See [TS PID remapping](#ts-pid-remapping-pid_map-and-pid_overrides). |
| `pid_overrides` | object | No | `null` | Per-program PID pinning for the transcoded elementary streams. See [TS PID remapping](#ts-pid-remapping-pid_map-and-pid_overrides). |
| `cbr_pad_to_kbps` | integer | No | `null` | Inflate the emitted TS to a stable CBR target by injecting NULL packets. Range 1000–1000000 kbit/s, and it must exceed the declared `audio_encode` + `video_encode` budget by at least 5 %. Incompatible with `epoch_lock`. |
| `delay` | object | No | `null` | Output delay for path synchronisation: `fixed` (0–10000 ms) or `target_ms` (1–10000 ms), each packet leaving that long after the input received it, or `target_frames` (0.01–300 video frames). A write that brings or changes it is refused out of range; a `config.json` already holding one loads. Held in a 64 MiB buffer per output, past which packets are dropped and reported (`output_delay_overflow`). See [Output Delay](/edge/supported-protocols/#output-delay-path-synchronisation). |
| `audio_encode` / `transcode` / `video_encode` | object | No | `null` | Optional egress re-encode blocks. See [Audio Gateway](/edge/audio-gateway/#the-audio_encode-block--compressed-audio-egress-rtmp--hls--webrtc) and [Video transcoding](/edge/supported-protocols/#video-transcoding-video_encode). |
| `interface_binding` | object | No | `null` | Pin this output to a named NIC. See the [shared field table](#fields-shared-across-input-types). |
| `egress_pacing` | string | No | auto | Wire-emission pacing model. See [Egress pacing](#egress-pacing). |
| `egress_buffer_ms` | integer | No | `null` | Servo de-jitter cushion. Only valid with `egress_pacing: "servo"`. See [Egress pacing](#egress-pacing). |
| `epoch_lock` | object | No | `null` | Cross-node egress alignment. See [Epoch lock](#epoch-lock-cross-node-alignment). |

**Validation rules:**
- `id` cannot be empty.
- `dest_addr` must be a valid socket address.
- `dscp` must be 0-63.
- `program_number` must be `> 0` if set.

### Egress pacing

UDP and RTP outputs choose **when** each datagram leaves the wire. Both accept the same two fields.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `egress_pacing` | string | auto | `"forward"`, `"pcr"` or `"servo"` — see below. |
| `egress_buffer_ms` | integer | `null` | De-jitter cushion in milliseconds of content, 20–2000. **Only valid with `"servo"`** and rejected otherwise. Holds roughly this much content in the egress queue, absorbing arrival jitter at the cost of that much latency. |

| Mode | What it does | When to use it |
|---|---|---|
| `forward` | Emit at the input's own cadence, no re-pacing. Lowest latency. | A clean upstream — the common case. |
| `pcr` | Re-pace at the instants the stream's own PCR implies. | SMPTE 2022-7 dual-leg coherence, strict receivers, or smoothing a bond-reassembled cadence. **Required for [epoch lock](#epoch-lock-cross-node-alignment).** |
| `servo` | Closed-loop release-rate servo. | A genuinely bursty, unpaced ingress. |

**Unset is auto**, resolved when the output starts: `"pcr"` when the flow has a `bonded` input — the bond releases recovered packets in bursts, and forwarding at that cadence puts the burst structure straight onto the wire — and `"forward"` otherwise. A bounded residence cap guards against latency runaway in every mode.

:::caution[Upgrade note for bonded flows]
An existing bonded flow whose UDP/RTP outputs never set `egress_pacing` changes from `forward` to `pcr` on the release that introduced auto-resolution. Pin `"forward"` explicitly before upgrading if you need the old wire behaviour.

Because resolution happens when the output starts, adding or removing a bonded input on a **running** flow does not re-pace outputs already running. The edge raises `egress_pacing_auto_stale` naming them; restart those outputs (or the flow) to re-resolve.
:::

#### Outputs that re-encode video

Auto does **not** pick `"pcr"` because an output re-encodes video: on a flow without a bonded input such an output stays `"forward"`, the lowest latency, and its packets leave as the transcode chain emits them. An encoder delivers in bursts and stalls, so the output's PCR send jitter (`OutputStats.pcr_trust`) follows them. On the test rig its p99 ranged from about 11 ms to over 400 ms depending on source and encoder, where audio-only transcodes and passthrough outputs of the same feeds measured a few ms; gate 4's operational tier 2 is 30 ms. (A forward output also carries whatever burstiness its input brings — passthrough outputs of an RTMP publish measured near 200 ms on the same rig. The warning below watches an output's own video re-encode only.)

The edge says when such an output needs more: a forward-paced UDP or RTP output that re-encodes video raises Warning `egress_pcr_accuracy_exceeded` once its p99 has been above 30 ms for two consecutive 5 s polls, and clears it with `egress_pcr_accuracy_recovered` under 20 ms or when the output restarts on another pacing. It judges only once the reservoir has rotated the output's first 1024 samples out, a few minutes after start, so an encoder's open does not raise it. An explicit `"forward"` warns too; acknowledge it if the latency matters more. The edge changes no pacing itself.

The fix the warning names is `egress_pacing: "pcr"`, which releases each packet at its PCR-implied instant. What it costs and assumes:

- **Latency.** About 50 ms (the pacer's preroll) to begin with. A transcode stall then becomes latency for good: the pacer replays the backlog it left at the PCR rate, so latency grows to the longest stall seen. Only the 1000 ms residence cap bounds it — past it the queue is shed (`egress_shed`) and pacing re-anchors. That includes the **encoder's open** on the restart that switching to `"pcr"` causes: an encoder whose open takes most of a second (some hardware encoders) can leave the output close to 1 s late. The warning's `estimated_added_latency_ms` is the larger of 50 ms and the measured worst sample — a floor, which leaves that open out.
- **Long stalls cost latency, not jitter.** After the longest stall the pacer holds that latency and smooths every shorter one, so stalls up to the residence cap (x265 at a slow preset, a whole-MPTS transcode on a loaded host) are expected to reach the limit on `"pcr"` at that latency; a lighter encode keeps the latency down. Measure the output on `"pcr"` before relying on it. An MPTS output's sampler covers one program's PCR only.
- **It is open-loop.** `"pcr"` follows the source's clock, so a live source fast against the host grows the egress queue at its offset (about 108 ms/h at 30 ppm) until the residence cap sheds it, and a large VBR I-frame tail costing more than 5 ms on every GOP steps the latency once per GOP until the same cap sheds. Watch `OutputStats.latency` (flat on a healthy `pcr` output) and `egress_shed`, not only the p99 — see [Wire pacing](/edge/wire-pacing/).
- **It holds I-frame bursts to their PCR instant.** A receiver with a shallow buffer has underrun on that before, so verify the receiver after switching.
- **RTP timestamps** are stamped before the pacer, so a receiver that de-jitters on them sees the re-paced spread.
- **The advice assumes the `clock_nanosleep_fifo` tier** (`OutputStats.wire_pacing_tier`, also in the warning's details); a wire thread without SCHED_FIFO can add its own late re-anchors on a busy transcoding host.

`pcr_trust` measures at the edge's own socket, so network PDV only adds to it: the warning's absence is not proof of tier 2 at the receiver. The sampler also discards any pair more than 500 ms apart, so stalls longer than that leave no sample at all and a p99 that looks clean.

### Epoch lock (cross-node alignment)

Puts this output on a **shared timeline** with the same output on other nodes, so independent nodes forwarding the same feed emit the same content at the same instant and a downstream switcher can cut between them cleanly. Available on **UDP and RTP outputs only**.

Arming a group is a manager operation — a single node cannot mint its own shared timeline. Configure the fields here, then create the group under **Alignment** in the manager. Full operator guide: [Aligned Output](/manager/aligned-output/).

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `egress_offset_ms` | integer | Yes | - | Hold time before release, 150–800. **Must be identical on every member of the group** — a mismatch misaligns the group by exactly the difference while every node reports healthy. |
| `group_label` | string | No | `null` | Operator label surfaced on telemetry so the manager can group members visually. No behaviour. Max 64 chars. |
| `pcr_pid` | integer | No | `null` | PCR PID to anchor on, for a source carrying more than one program. Must be `< 0x1FFF`. Required unless the source is single-program. |
| `source_anchor` | object | No | `null` | The shared timeline itself. **Written by the manager, not by hand.** |

```json
{
  "type": "udp",
  "id": "udp-out-1",
  "name": "Aligned Playout",
  "dest_addr": "239.1.2.3:5004",
  "egress_pacing": "pcr",
  "epoch_lock": { "egress_offset_ms": 300, "group_label": "MCR-A" }
}
```

**`egress_offset_ms` budgets the difference between your nodes, not total latency.** The manager derives the timeline from the slowest member's arrival, so each node's required hold is its lead over the slowest, plus this margin — absolute path latency cancels out. Sizing it against end-to-end latency instead pushes the output past the edge's residence cap, at which point it sheds most of the stream.

**Requirements — validation enforces every one:**

- Explicit `egress_pacing: "pcr"` on this output (never auto, `forward` or `servo`).
- Exactly **one input** on the flow, and the flow is **not** assembled (no PID bus).
- **No transcoding** on this output, and an unambiguous PCR PID.
- Every input on the flow is `bonded`, or sets `passthrough_clock: true`.

:::caution[Alignment and clock regeneration are mutually exclusive]
Alignment reads the timing already in the stream, which only works if the node forwards it untouched. In default muxer mode the edge re-anchors output timing to *its own* clock, so the result carries that node's ingest latency — exactly the quantity alignment must cancel.

Setting `passthrough_clock: true` keeps the rewriter out of the path. Turning alignment on therefore means giving up PCR/PTS regeneration on those inputs.
:::

A violated flow-level requirement is handled two different ways, and only one of them is harmless. When a flow is **started, restarted or hot-edited**, the edge strips `epoch_lock` from that flow's outputs and keeps running, logging why — a live flow must not be taken off air by a mis-specified alignment knob, and the absent alignment telemetry is what tells the manager the group never armed. But **whole-config validation rejects the same block outright**, and that is what runs at node startup: an `epoch_lock` block that violates a flow-level requirement and has been saved into `config.json` will stop the edge from booting on its next restart, not merely disarm alignment. The same validation guards a whole-config push from the manager, the REST flow endpoints (HTTP 400) and the setup wizard, so the usual way you meet a bad block is an error message rather than a silent strip. Fix a rejected block — do not leave it in place on the strength of the runtime strip.

Nodes that do not support alignment ignore the block **silently**, which looks exactly like success — so the manager hides the controls for them rather than letting you configure something that will not happen.

### SRT Output

Sends RTP encapsulated in SRT.

```json
{
  "type": "srt",
  "id": "srt-out-1",
  "name": "Remote Site",
  "mode": "caller",
  "local_addr": "0.0.0.0:0",
  "remote_addr": "203.0.113.10:9000",
  "latency_ms": 500,
  "passphrase": "encryption-key-here",
  "aes_key_len": 32,
  "redundancy": {
    "mode": "caller",
    "local_addr": "0.0.0.0:0",
    "remote_addr": "203.0.113.11:9000",
    "latency_ms": 500,
    "passphrase": "encryption-key-here",
    "aes_key_len": 32
  }
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | - | Must be `"srt"`. |
| `id` | string | Yes | - | Unique output ID within the flow. Cannot be empty. |
| `name` | string | Yes | - | Human-readable display name. |
| `mode` | string | Yes | - | SRT connection mode: `"caller"`, `"listener"`, or `"rendezvous"`. |
| `local_addr` | string | Conditional | `null` | Listen address — **required** for `listener` and `rendezvous`. For `caller` it is the optional source bind; omit it (or set `"0.0.0.0:0"`) for an ephemeral port. |
| `remote_addr` | string | Conditional | `null` | Remote address. Required for `caller` and `rendezvous`. |
| `latency_ms` | integer | No | `120` | SRT send latency in milliseconds. |
| `passphrase` | string | No | `null` | AES encryption passphrase (10-79 characters). |
| `aes_key_len` | integer | No | `16` | AES key length: 16, 24, or 32. |
| `crypto_mode` | string | No | `null` | Cipher mode: `"aes-ctr"` (default) or `"aes-gcm"`. |
| `redundancy` | object | No | `null` | SMPTE 2022-7 redundancy for a second SRT output leg. Mutually exclusive with `bonding`. |
| `bonding` | object | No | `null` | Native libsrt socket-group bonding. See [Native libsrt SRT bonding](#native-libsrt-srt-bonding-socket-groups). |
| `program_number` | integer | No | `null` | MPTS → SPTS program filter. `null` = full MPTS passthrough; `Some(N)` = forward only program N as a rewritten single-program TS. Applied once and mirrored to both legs when 2022-7 is enabled. Must be `> 0`. See [MPTS → SPTS filtering](#mpts--spts-filtering). |
| `transport_mode` | string | No | `null` | Set to `"audio_302m"` to ship 48 kHz LPCM as SMPTE 302M-in-MPEG-TS. Mutually exclusive with `packet_filter`, `program_number`, `redundancy`, `pid_map`, `audio_encode` and `video_encode` — 302M is a lossless PCM wrap, so there is nothing left to filter, remap or re-encode. |
| `pid_map` | object | No | `null` | Flat source-PID → target-PID rewrite. See [TS PID remapping](#ts-pid-remapping-pid_map-and-pid_overrides). |
| `pid_overrides` | object | No | `null` | Per-program PID pinning for the transcoded elementary streams. See [TS PID remapping](#ts-pid-remapping-pid_map-and-pid_overrides). |
| `cbr_pad_to_kbps` | integer | No | `null` | Inflate the emitted TS to a stable CBR target by injecting NULL packets. Range 1000–1000000 kbit/s; must exceed the declared `audio_encode` + `video_encode` budget by at least 5 %. |
| `webrtc_compatible` | boolean | No | `false` | Force a browser-safe H.264 egress — the answer to "route this SRT feed to a WebRTC audience through mediamtx / Janus". When true the edge always re-encodes video: **zero B-frames** (the load-bearing constraint — B-frames give non-monotonic RTP timestamps that browser jitter buffers and WHEP SFUs freeze on), 8-bit 4:2:0, profile downgraded to `main` if higher, `tune=zerolatency`, whatever the source GOP. Requires an H.264 encoder backend compiled in and rejects an explicit HEVC `video_encode.codec`, both at config load. |
| `delay` | object | No | `null` | Output delay for path synchronisation: `fixed` (0–10000 ms) or `target_ms` (1–10000 ms), each packet leaving that long after the input received it, or `target_frames` (0.01–300 video frames). A write that brings or changes it is refused out of range; a `config.json` already holding one loads. Held in a 64 MiB buffer per output, past which packets are dropped and reported (`output_delay_overflow`). See [Output Delay](/edge/supported-protocols/#output-delay-path-synchronisation). |
| `audio_encode` / `transcode` / `video_encode` | object | No | `null` | Optional egress re-encode blocks. See [Audio Gateway](/edge/audio-gateway/#the-audio_encode-block--compressed-audio-egress-rtmp--hls--webrtc) and [Video transcoding](/edge/supported-protocols/#video-transcoding-video_encode). |
| `interface_binding` | object | No | `null` | Pin this output to a named NIC. |

Beyond these, an SRT output accepts the full libsrt socket-tuning set — the same fields, names and bounds as an SRT input. See [SRT advanced socket parameters](#srt-advanced-socket-parameters). `redundancy.path_differential_ms` is refused on an output: there is nothing to merge.

**Framing and the flow's keepalive.** An SRT output sends each packet in the framing it reached the flow in: an RTP input's datagrams keep their RTP header, raw TS stays raw TS, and an output that transcodes sends raw TS. A flow carries one framing whichever of its inputs is on air (see [one framing per flow](/edge/supported-protocols/#seamless-input-switching)), so the output carries one framing too. Each item goes out as one SRT live message of at most 1316 bytes. Raw TS longer than that is cut into seven-packet chunks, but an RTP datagram cannot be cut, so from the first RTP datagram that does not fit — an RTP/UDP SMPTE 2022-2 sender's seven-packet datagram is 1328 bytes — the output numbers the stream itself: every RTP datagram from then on goes out as datagrams of up to six TS packets under the output's own SSRC and contiguous sequence numbers, keeping the source's timestamp. The stream's SSRC changes once when that happens (per connection; for the output's life on a 2022-7 output). An RTP-over-SRT source of six-packet datagrams, which fit, is still relayed with its own header. Up to and including v0.116.0 a 1328-byte datagram left as 1316 bytes and a 12-byte tail with no RTP header, so RTP over SRT from such a source was unreadable. While the active input is silent — at flow start until the source delivers, and through any gap such as a file loop — the flow publishes a keepalive of seven NULL-PID packets, which is raw TS whatever the input's framing. The output sends it only once the last media datagram it sent went out raw TS: never into an RTP-framed stream, and not before its first media datagram, while the framing is still unknown (judged per connection; over the output's life on a 2022-7 output). A receiver that connects to a silent flow therefore gets nothing until the source delivers; SRT keeps the connection up meanwhile with its own transport keepalive. With nothing to send, the output still notices a lost peer, a lost 2022-7 leg or a failed bonded group, and redials. Up to and including v0.116.0 the keepalive went out whatever the framing, so a receiver that settles its framing on the first datagram — as SRT inputs on those releases do — could take a keepalive arriving first for raw TS and read every RTP header after it as TS.

**Listener liveness probe.** After accepting a caller, a listener-mode output judges the connection by the ACKs to what it sends: no ACK within 3 s of the **first datagram it sends** reads as a stale connection (a caller that timed out its handshake and retried), which is closed and re-accepted with a Warning `stale connection detected`. Media that first comes late still gets the whole 3 s for its ACK to come back. An output that has had nothing to send 3 s after the accept — its input still silent — keeps the connection, and a stale one then breaks on the peer idle timeout (`peer_idle_timeout_secs`, 30 s by default) instead. The probe sends the flow's stream as it was published, so it runs only on an output that sends it that way: one that transcodes (`audio_encode`, `video_encode`), runs `transport_mode: "audio_302m"`, filters a program (`program_number`), rewrites PIDs (`pid_map`, `pid_overrides`) or delays its stream (`delay`) runs no probe, starts its own stream at once and judges the caller by the ACKs to its own first datagrams, with the same 3 s. Up to and including v0.116.0 the probe ran on every listener output for 3 s from the accept, so a silent input's stale caller was caught within 3 s on the keepalives' ACKs, and an output that transformed its stream sent a new caller up to 3 s of the flow as published ahead of its own — an RTP input's datagrams ahead of a transcoding output's raw TS, which a receiver that settles its framing on the first datagram then dropped.

**Reconnections.** A single-connection SRT output, listener or caller, and a bonded one, starts each connection's stream on the flow as it is when the connection comes up. An output that transcodes (`audio_encode`, `video_encode`) drops whatever its transcode chain still holds from the last connection and resets its audio and video re-encoders as an input switch does — and, unlike a switch, closes and reopens its video encoder, so no picture it held from the last connection reaches the new receiver. The CBR padder (`cbr_pad_to_kbps`) starts afresh too. The new receiver's first PCR is the live programme's, its audio is on the same timeline, and its video starts on an IDR. A transcoding output also hands on everything its chain has ready each time round. Up to and including v0.116.0 the chain and the padder ran on across connections: a re-joining caller first got TS the previous receiver never did, then a PCR jump the length of the reconnection gap with no discontinuity indicator, and the padder sent the gap's worth of NULL packets in bursts; and taking one chunk from the chain per chunk given to it left late chunks queued, adding to the output's latency for as long as it ran. Nothing changes for an output that neither transcodes nor pads.

### RIST Output

Sends RIST Simple Profile (VSF TR-06-1:2020) reliable RTP to a peer, with RTCP NACK-based retransmission. Interoperable with librist `ristreceiver`. RIST is always compiled in — there is no feature flag. Binds a local even RTP port (RTCP on `port+1`) and transmits to the peer's even RTP port; the peer's RTCP is learned dynamically. Optional SMPTE 2022-7 redundancy duplicates the output to a second leg.

```json
{
  "type": "rist",
  "id": "rist-out-1",
  "name": "Remote Site",
  "remote_addr": "203.0.113.10:6000",
  "buffer_ms": 1000,
  "rtcp_interval_ms": 100
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | - | Must be `"rist"`. |
| `id` | string | Yes | - | Unique output ID within the flow. |
| `name` | string | Yes | - | Human-readable display name. |
| `remote_addr` | string | Yes | - | Remote RIST address (`ip:port`). Port **must be even**. |
| `local_addr` | string | No | `"0.0.0.0:0"` | Local bind for the sender's RTP socket. When set, the port must be even. |
| `buffer_ms` | integer | No | `1000` | Sender retransmit buffer depth in milliseconds. |
| `retransmit_buffer_capacity` | integer | No | `2048` | Retransmit buffer capacity in packets. |
| `cname` | string | No | `null` | CNAME emitted in RTCP SDES packets. |
| `rtcp_interval_ms` | integer | No | `null` | RTCP emission interval in milliseconds. |
| `redundancy` | object | No | `null` | SMPTE 2022-7 redundancy — duplicate this output to a second leg. |
| `program_number` | integer | No | `null` | MPTS → SPTS program filter. Must be `> 0` if set. See [MPTS → SPTS filtering](#mpts--spts-filtering). |
| `pid_map` / `pid_overrides` | object | No | `null` | TS PID rewriting on the emitted stream. See [TS PID remapping](#ts-pid-remapping-pid_map-and-pid_overrides). |
| `delay` | object | No | `null` | Output delay for path synchronisation: `fixed` (0–10000 ms) or `target_ms` (1–10000 ms), each packet leaving that long after the input received it, or `target_frames` (0.01–300 video frames). A write that brings or changes it is refused out of range; a `config.json` already holding one loads. Held in a 64 MiB buffer per output, past which packets are dropped and reported (`output_delay_overflow`). See [Output Delay](/edge/supported-protocols/#output-delay-path-synchronisation). |
| `audio_encode` / `transcode` / `video_encode` | object | No | `null` | Optional egress re-encode blocks. See [Audio Gateway](/edge/audio-gateway/#the-audio_encode-block--compressed-audio-egress-rtmp--hls--webrtc) and [Video transcoding](/edge/supported-protocols/#video-transcoding-video_encode). |

### RTMP Output

Publishes to an RTMP/RTMPS server (e.g., Twitch, YouTube Live, Facebook Live). Demuxes H.264 and AAC from MPEG-2 TS and muxes into FLV.

```json
{
  "type": "rtmp",
  "id": "twitch",
  "name": "Twitch Stream",
  "dest_url": "rtmp://live.twitch.tv/app",
  "stream_key": "live_123456789_abcdefghijklmnop",
  "reconnect_delay_secs": 5,
  "max_reconnect_attempts": 10
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | - | Must be `"rtmp"`. |
| `id` | string | Yes | - | Unique output ID. Cannot be empty. |
| `name` | string | Yes | - | Human-readable display name. |
| `dest_url` | string | Yes | - | RTMP server URL. Must start with `rtmp://` (port 1935 unless it names one) or `rtmps://` (RTMP over TLS). After v0.119.0 `rtmps://` uses port 443 unless the URL names one, and the server needs a certificate valid for the URL's host from a public certificate authority. **Up to v0.119.0 an `rtmps://` output was not encrypted**: see [RTMP/RTMPS](/edge/supported-protocols/#rtmprtmps). |
| `stream_key` | string | Yes | - | Stream key for authentication with the RTMP server. Cannot be empty. |
| `reconnect_delay_secs` | integer | No | `5` | Seconds to wait before reconnecting after a failure. Must be > 0. |
| `max_reconnect_attempts` | integer | No | `null` (unlimited) | Maximum reconnection attempts in a row; the output then stops until it is restarted. When `null`, reconnects indefinitely. After v0.119.0 a publish that fails before it has run for 10 s is a failed attempt, and one that runs for 10 s starts the count over; up to v0.119.0 every connect started it over. |
| `program_number` | integer | No | `null` | MPTS program selector. `null` = lock onto the lowest program_number in the PAT (deterministic default); `Some(N)` = extract elementary streams from program N only. RTMP is single-program by spec, so this only changes *which* program is published. Must be `> 0`. See [MPTS → SPTS filtering](#mpts--spts-filtering). |
| `pid_overrides` | object | No | `null` | Per-program PID pinning for the regenerated elementary streams. See [TS PID remapping](#ts-pid-remapping-pid_map-and-pid_overrides). |
| `audio_encode` / `transcode` / `video_encode` | object | No | `null` | Optional egress re-encode blocks. RTMP audio is AAC-family only — see the [codec matrix below](#audio-gateway-extensions). |

**Limitations:**
- Video: H.264 over classic FLV and HEVC over Enhanced RTMP v2 (`hvc1`), passed through or re-encoded with `video_encode`. No VP9 or AV1.
- Audio: AAC only. MP2, AC-3, E-AC-3 and AAC-LATM sources reach RTMP re-encoded through `audio_encode`; AC-4 and Opus-in-TS are never published.
- To receive RTMP, use the [RTMP input](#rtmp-input).

### HLS Output

Segments MPEG-2 TS data and uploads via HTTP for HLS ingest (e.g., YouTube HLS).

```json
{
  "type": "hls",
  "id": "youtube-hls",
  "name": "YouTube HLS",
  "ingest_url": "https://a.upload.youtube.com/http_upload_hls?cid=xxxx&copy=0&file=index.m3u8",
  "segment_duration_secs": 2.0,
  "auth_token": "ya29.a0ARrdaM...",
  "max_segments": 5
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | - | Must be `"hls"`. |
| `id` | string | Yes | - | Unique output ID. Cannot be empty. |
| `name` | string | Yes | - | Human-readable display name. |
| `ingest_url` | string | Yes | - | HLS ingest base URL. Must start with `http://` or `https://`. |
| `segment_duration_secs` | float | No | `2.0` | Target segment duration in seconds. Range: 0.5-10.0. |
| `auth_token` | string | No | `null` | Bearer token sent with each HTTP upload request. |
| `max_segments` | integer | No | `5` | Maximum segments in the rolling playlist. Range: 1-30. |
| `program_number` | integer | No | `null` | MPTS → SPTS program filter. `null` = each segment carries the full MPTS; `Some(N)` = each segment carries only program N as a rewritten single-program TS. Must be `> 0`. See [MPTS → SPTS filtering](#mpts--spts-filtering). |
| `pid_map` | object | No | `null` | Flat source-PID → target-PID rewrite applied to the segmented TS. See [TS PID remapping](#ts-pid-remapping-pid_map-and-pid_overrides). |
| `audio_encode` | object | No | `null` | Optional audio re-encode — `aac_lc`, `he_aac_v1`, `he_aac_v2`, `mp2` or `ac3`. See the [codec matrix below](#audio-gateway-extensions). |
| `transcode` | object | No | `null` | PCM channel-shuffle / sample-rate / bit-depth conversion between decoder and encoder. **Rejected at validation without `audio_encode`.** |

**Limitations:**
- Output only. Segment-based transport inherently adds 1-4 seconds of latency.

### CMAF Output

Pushes fragmented MP4 (ISO BMFF) segments to an HTTP(S) ingest endpoint with parallel HLS (`.m3u8`) and MPEG-DASH (`.mpd`) manifests built off the same segment set. Supports whole-segment PUT (standard CMAF) and chunked-transfer streaming PUT (low-latency CMAF), plus ClearKey CENC encryption with optional Widevine / PlayReady / FairPlay PSSH passthrough.

**Standard CMAF — HLS + DASH, AAC passthrough, unencrypted:**

```json
{
  "type": "cmaf",
  "id": "cdn-primary",
  "name": "CDN primary push",
  "ingest_url": "https://ingest.cdn.example.com/live/channel1",
  "auth_token": "Bearer-xyz",
  "segment_duration_secs": 4.0,
  "max_segments": 6,
  "manifests": ["hls", "dash"]
}
```

**LL-CMAF — HLS-only, chunked-transfer PUT (clear):**

```json
{
  "type": "cmaf",
  "id": "ll-ios",
  "name": "Low-latency iOS",
  "ingest_url": "https://ll.cdn.example.com/live/ios",
  "low_latency": true,
  "chunk_duration_ms": 333,
  "segment_duration_secs": 2.0,
  "manifests": ["hls"]
}
```

:::caution[`low_latency` and `encryption` do not combine]
An `encryption` block alongside `low_latency: true` is **refused at config load** — the low-latency chunk writer applies no CENC transform, so the media would go out in the clear while every surface reported it encrypted. Pick one: `low_latency: false` for an encrypted output, or drop `encryption`.
:::

**DASH-only — HEVC re-encode at 5 Mbps, ClearKey CENC + Widevine PSSH passthrough.** Note the absence of `audio_encode`: an encrypted CMAF output is video-only (see Limitations), so an audio block here would be accepted and then silently ignored.

```json
{
  "type": "cmaf",
  "id": "uhd-dash",
  "name": "UHD DASH egress",
  "ingest_url": "https://ingest.cdn.example.com/live/uhd",
  "segment_duration_secs": 4.0,
  "manifests": ["dash"],
  "video_encode": { "codec": "x265", "bitrate_kbps": 5000, "preset": "medium", "profile": "main10" },
  "encryption": {
    "scheme": "cenc",
    "key_id": "0123456789abcdef0123456789abcdef",
    "key": "fedcba9876543210fedcba9876543210",
    "pssh_boxes": ["<widevine-pssh-hex>", "<playready-pssh-hex>"]
  }
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | - | Must be `"cmaf"`. |
| `id` | string | Yes | - | Unique output ID. Cannot be empty. |
| `name` | string | Yes | - | Human-readable display name. |
| `ingest_url` | string | Yes | - | CMAF ingest base URL. Must start with `http://` or `https://`, max 2048 chars, no control characters. |
| `auth_token` | string | No | `null` | Bearer token sent as `Authorization: Bearer <token>` on every PUT. Max 4096 chars, no control/whitespace characters. |
| `segment_duration_secs` | float | No | `2.0` | Target closed-GoP segment duration in seconds. Range 1.0-10.0. Used as the GoP alignment target when `video_encode` is set. |
| `max_segments` | integer | No | `5` | Rolling playlist depth. Range 1-30. |
| `dvr_window_secs` | float | No | `null` | Rolling playlist window expressed in **time**, for DVR / scrub-back. Supersedes `max_segments` when set — the entry count is derived as `ceil(dvr_window_secs / segment_duration_secs)`, so the window keeps its intended duration if segment length changes. Minimum `1.0`; rejected when the derivation exceeds 21600 entries. The playlist *slides*, so origin retention must be sized to match or clients seek to evicted segments. |
| `thumbnails` | object | No | `null` | Publish a scrub-preview thumbnail track — sprite sheets plus a WebVTT index — PUT beside the media. See the sub-table below. |
| `low_latency` | boolean | No | `false` | `false` = standard CMAF (whole-segment PUT). `true` = LL-CMAF (chunked-transfer PUT + `#EXT-X-PART` in HLS and `availabilityTimeOffset` in DASH). Mutually exclusive with `encryption` — the pair is refused at config load. |
| `chunk_duration_ms` | integer | No | `500` | Sub-segment chunk cadence for LL-CMAF. Range 100-2000. Only meaningful when `low_latency = true`; ignored otherwise. |
| `manifests` | array&lt;string&gt; | No | `["hls", "dash"]` | Which manifests to publish. Non-empty subset of `["hls", "dash"]`. Use `["hls"]` for Apple-only, `["dash"]` for Widevine/PlayReady-centric CDNs, both for maximum reach. |
| `encryption` | object | No | `null` | ClearKey CENC encryption block — see below. Omit for clear (unencrypted) output. **Refused together with `low_latency: true`**, and an encrypted output is video-only. |
| `audio_encode` | object | No | `null` | Optional AAC re-encode (codec: `aac_lc`, `he_aac_v1`, `he_aac_v2`). Omit for AAC passthrough. MP2/AC-3/Opus are rejected — CMAF audio is AAC-family only. |
| `transcode` | object | No | `null` | Optional PCM channel-shuffle / sample-rate / bit-depth conversion, sits between the AAC decoder and the target encoder. Only effective when `audio_encode` is set; rejected at validation otherwise. |
| `video_encode` | object | No | `null` | Optional re-encode. Unlike every other surface, CMAF needs an **explicit** backend — one of `x264`, `x265`, `h264_nvenc`, `hevc_nvenc`, `h264_qsv`, `hevc_qsv`, `h264_vaapi`, `hevc_vaapi`, `h264_rkmpp`, `hevc_rkmpp`. The `h264_auto` / `hevc_auto` / `auto` aliases the ST 2110 video inputs accept are **rejected at config load** here, because the CMAF re-encoder resolves no alias. HEVC is *recommended* with `manifests: ["dash"]` (see Limitations) but not enforced. Backend / chroma / bit-depth support: [Codec matrix](/edge/codec-matrix/). Omit for passthrough. |
| `program_number` | integer | No | `null` | MPTS → SPTS program filter. `null` = source must already be SPTS (CMAF is inherently single-program). `Some(N)` = filter to program N before segmenting. Must be `> 0`. |

**Encryption block (`encryption`):**

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `scheme` | string | Yes | - | `"cenc"` (AES-CTR — Widevine/PlayReady standard, pairs with DASH) or `"cbcs"` (AES-CBC with 1:9 pattern — FairPlay / Apple standard, pairs with HLS). |
| `key_id` | string | Yes | - | Key identifier. Exactly 32 hex characters (16 bytes). |
| `key` | string | Yes | - | AES-128 content key. Exactly 32 hex characters (16 bytes). |
| `pssh_boxes` | array&lt;string&gt; | No | `[]` | Pre-built Widevine / PlayReady / FairPlay `pssh` boxes for commercial DRM passthrough. Each entry is a hex-encoded `pssh` ISO-BMFF box (32-4096 bytes, fourcc `pssh` at bytes 4-7). The edge copies each entry verbatim into the init segment's `moov` alongside the ClearKey `pssh` box it emits automatically. |

**Thumbnail track (`thumbnails`):**

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `interval_secs` | integer | No | `2` | Seconds between preview frames. Range 1-30. The default matches a typical segment duration, so there is one preview per segment and the scrub bar has no gaps. |
| `frames_per_sheet` | integer | No | `20` | Frames packed into one sprite sheet before it is published. Range 1-200. This is the **lag of the newest preview**, not a size knob — a sheet only exists once it is full, so the most recent `interval_secs × frames_per_sheet` of the window has no picture. |
| `width` | integer | No | `160` | Preview frame width in pixels. Range 64-640. |
| `height` | integer | No | `90` | Preview frame height in pixels. Range 36-360. |

Three cross-checks run at config load. `interval_secs × frames_per_sheet` must be **strictly less** than the playlist window (`dvr_window_secs`, or `max_segments × segment_duration_secs` when that is unset) — otherwise no sheet would ever describe a segment the playlist still lists. The sheet is laid out ten frames wide, and both axes are capped at 4096 px, so `width × 10` and `ceil(frames_per_sheet / 10) × height` must each stay within it.

The track reuses the replay filmstrip's frame capture, so it needs a build carrying the `replay` feature (on by default, and present in all three published release artefacts). Without it the config still validates and the output still runs — but no preview is ever published, and a Warning `config` event says so.

**How encryption works on the wire:**
- CMAF uses ISO/IEC 23001-7 Common Encryption with subsample encryption: video NAL prefixes and parameter sets stay in the clear (~first 32 bytes per NAL), the rest is encrypted under the chosen scheme.
- Each segment carries `senc` (sample encryption), `saio` (sample auxiliary info offsets), `saiz` (sample auxiliary info sizes), and `tenc` (track encryption) boxes.
- The init segment's `moov` carries one or more `pssh` boxes — the edge-emitted ClearKey `pssh` plus any operator-supplied commercial-DRM boxes.
- Commercial DRM license servers (Widevine, PlayReady, FairPlay) are operator-managed; bilbycast does not proxy license requests.

**Limitations:**
- Output only. Players are browsers, iOS/tvOS/Android apps, smart TVs, STBs — the edge does not ingest CMAF.
- HEVC (`x265`, `hevc_nvenc`) on HLS is rejected client-side by many Apple devices. The edge does not reject the combination — operators who need HEVC should emit `manifests: ["dash"]`.
- `transcode` requires `audio_encode`; rejected at validation when set alone.
- `encryption` and `low_latency: true` are **mutually exclusive** — refused at config load, because the low-latency chunk writer applies no CENC transform and the media would go out in the clear while every surface said it was encrypted.
- **Encrypted outputs are video-only.** Audio encryption is written but unwired, so an encrypted output settles its init segment on a video-only track list and any source audio is dropped with a one-time warning. `audio_encode` alongside `encryption` is accepted by validation and then has no effect.
- **LL-CMAF outputs are video-only too**, for a separate structural reason: each low-latency chunk carries a single `traf`, so `low_latency: true` publishes a video-only `init.mp4` whatever the source carries.

**Reference:** `bilbycast-edge/docs/cmaf.md` in the repo covers the ISO-BMFF box writer, LL-CMAF threading model, DASH MPD profile (dynamic, `availabilityStartTime`, `minimumUpdatePeriod`, `timeShiftBufferDepth`, `SegmentTemplate`), HEVC `hvc1` vs `hev1` signalling, and the CENC subsample algorithm.

### WebRTC Output

Supports two modes: WHIP client (push to external endpoint) and WHEP server (serve viewers). The `webrtc` feature is enabled by default.

**WHIP Client mode** — push to an external WHIP endpoint:

```json
{
  "type": "webrtc",
  "id": "whip-push",
  "name": "Push to CDN",
  "mode": "whip_client",
  "whip_url": "https://whip.example.com/ingest/stream1",
  "bearer_token": "my-auth-token"
}
```

**WHEP Server mode** — serve browser viewers:

```json
{
  "type": "webrtc",
  "id": "whep-serve",
  "name": "Browser Viewers",
  "mode": "whep_server",
  "max_viewers": 20,
  "bearer_token": "viewer-auth-token"
}
```

Viewers POST an SDP offer to `/api/v1/flows/{flow_id}/whep` and receive an SDP answer. With a `bearer_token` set, the offer and the session `DELETE` take that token in the `Authorization` header and nothing else.

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | - | Must be `"webrtc"`. |
| `id` | string | Yes | - | Unique output ID. |
| `name` | string | Yes | - | Human-readable display name. |
| `mode` | string | No | `"whip_client"` | `"whip_client"` (push to endpoint) or `"whep_server"` (serve viewers). |
| `whip_url` | string | WHIP only | - | WHIP endpoint URL. Required for `whip_client` mode. |
| `bearer_token` | string | No | `null` | `whip_client` mode: sent to the WHIP endpoint as `Authorization: Bearer`. `whep_server` mode: when set, the flow's two `/whep` routes (the viewer's offer and its session `DELETE`) take this token and nothing else — no node JWT beside it, and one in its place is refused 401, whether `server.auth` is on or off; when unset, the node's own API auth applies (a valid JWT when `server.auth` is on, else open). |
| `max_viewers` | integer | No | `10` | Max concurrent viewers (WHEP server mode only, 1-100). |
| `public_ip` | string | No | `null` | Public IP for ICE candidates (NAT traversal). |
| `video_only` | boolean | No | `false` | Only send video. When set, any `audio_encode` block is rejected at validation (an audio MID is required in the SDP to carry Opus). |
| `program_number` | integer | No | `null` | MPTS program selector. `null` = lock onto the lowest program_number in the PAT (deterministic default); `Some(N)` = extract elementary streams from program N only. WebRTC is single-program by spec, so this only changes *which* program is sent. Must be `> 0`. See [MPTS → SPTS filtering](#mpts--spts-filtering). |
| `accept_self_signed_cert` | boolean | No | **`true`** | WHIP-client mode only: skip TLS certificate validation on the WHIP endpoint. It defaults to **true**, so a WHIP push validates no CA chain unless you set this `false` or set `cert_fingerprint`. |
| `cert_fingerprint` | string | No | `null` | SHA-256 fingerprint of the expected WHIP endpoint's leaf certificate (colon-separated hex). When set, full CA-chain validation runs **in addition**, and it overrides `accept_self_signed_cert`. |
| `video_encode` | object | No | `null` | Optional video re-encode. **H.264 only** — `x265`, `hevc_nvenc`, `hevc_qsv`, `hevc_vaapi`, `hevc_rkmpp` and `hevc_auto` are all rejected at config load, because browsers cannot decode HEVC and a rebuild would not help. `h264_auto` is allowed. Backend / chroma / bit-depth support: [Codec matrix](/edge/codec-matrix/). |
| `webrtc_compatible` | boolean | No | `false` | Force a browser-safe H.264 egress: zero B-frames (non-monotonic RTP timestamps are what browser jitter buffers freeze on), 8-bit 4:2:0, profile downgraded to `main` if higher, `tune=zerolatency` — whatever the source GOP. Requires an H.264 encoder backend compiled in, and rejects an explicit HEVC `video_encode.codec`. |
| `transcode` | object | No | `null` | PCM channel-shuffle / sample-rate / bit-depth conversion. **Rejected at validation without `audio_encode`.** |
| `pid_overrides` | object | No | `null` | Per-program PID pinning for the regenerated elementary streams. See [TS PID remapping](#ts-pid-remapping-pid_map-and-pid_overrides). |
| `audio_encode` | object | No | `null` | Optional Phase B `audio_encode` block (codec: `opus`). When absent, Opus sources are carried natively and **AAC sources automatically fall back to video-only** because WebRTC does not carry AAC. When present, the input AAC is decoded via the Phase A `engine::audio_decode::AacDecoder` (FDK AAC by default, supporting AAC-LC/HE-AAC v1/v2/multichannel) and re-encoded as Opus in-process via the `engine::audio_encode::AudioEncoder` (libavcodec + libopus, from the default `media-codecs` feature) — see [Audio Gateway — `audio_encode`](/edge/audio-gateway/#the-audio_encode-block--compressed-audio-egress-rtmp--hls--webrtc). |

**Audio:** Opus passthrough by default — Opus flows natively on WebRTC paths. AAC contribution sources need an `audio_encode: { codec: "opus" }` block to be carried as Opus; without it, AAC sources fall back to video-only.

### Display Output

Plays the flow's video to a locally-attached HDMI / DisplayPort connector and (optionally) routes its audio to an ALSA device. Linux-only and gated on the `display` Cargo feature (on by default in every release tarball).

```json
{
  "type": "display",
  "id": "out-confidence",
  "name": "Green-room HDMI",
  "device": "HDMI-A-1",
  "audio_device": "hw:0,3"
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | — | Must be `"display"`. |
| `device` | string | Yes | — | KMS connector name from the edge's display enumeration: `"HDMI-A-1"`, `"DP-2"`, `"DVI-D-1"`. Validated against `^[A-Z][A-Z0-9-]{0,63}$`. |
| `audio_device` | string | No | `null` | ALSA device id (`"hw:0,3"`, `"plughw:0,3"`, `"default"`, `"sysdefault"`, `"pulse"`). Omit for video-only. |
| `program_number` | integer | No | `null` | MPTS program filter (1-based; `0` reserved). `null` selects the lowest program in the active input's PAT. |
| `audio_track_index` | integer | No | `null` | Audio elementary-stream index within the chosen program. Must be < 16. |
| `audio_channel_pair` | array | No | `[0, 1]` | Stereo pair to render from decoded multichannel audio. Both indices < 8 and not equal. |
| `resolution` | string | No | `null` | **Deprecated and ignored at runtime** — superseded by `scaling_mode`. Still accepted so old configs round-trip; setting it logs a warning. |
| `refresh_hz` | integer | No | `null` | **Deprecated and ignored at runtime** — same story as `resolution`. |
| `sync_mode` | string | No | `"vsync_to_display"` | `"vsync_to_display"` (default, audio-master: video is paced to the measured ALSA playout clock) or `"genlock"` (the display's audio is locked to the flow master clock, so the panel stays rate-coherent with the flow's wire outputs). Lip-sync is identical either way. |
| `mpeg2_cpu_decode` | boolean | No | `null` | Per-output override of the fleet-wide MPEG-2 CPU pin. MPEG-2 decodes on CPU on every hardware backend except NVDEC — a capability fact on RKMPP (no MPEG-2 decoder exists there), a conservative default on VAAPI. Unset keeps the pin; `false` opts this output onto the hardware backend; `true` forces CPU even on NVDEC. H.264 / HEVC on the same output keep the hardware path either way, and the *runtime-learned* pin behind `display_hw_decode_mpeg2_pinned` is deliberately not overridable. |

Connectors are enumerated at edge startup and surfaced in `HealthPayload.display_devices` — the manager UI populates the **Device** dropdown from this list. HDMI hotplug discovery is startup-only in v1; new cables require restarting the edge.

The remaining fields — `scaling_mode`, `hw_decode`, `show_audio_bars`, `present_lead_ms` and `present_vblank_cadence` — plus A/V sync, supported codecs, the capacity budget and the `display_*` event catalogue, are documented in [Display Output](/edge/display/).

### SDI Output (Blackmagic DeckLink)

Native SDI playout via a Blackmagic **DeckLink** card: the flow's video and audio are decoded and scheduled against the card's clock, with no external IP→SDI converter. Gated on the `sdi-decklink` Cargo feature (compiled into every `*-full` release); the schema is always present so configs round-trip on builds without it.

```json
{
  "type": "sdi",
  "id": "sdi-out-1",
  "name": "SDI playout",
  "device": "DeckLink Quad (1)",
  "mode": "Hi50",
  "pixel_format": "uyvy422",
  "audio_channels": 2
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `type` | string | Yes | — | Must be `"sdi"`. |
| `id` | string | Yes | — | Unique output ID within the flow. |
| `name` | string | Yes | — | Human-readable display name. |
| `device` | string | Yes | — | DeckLink device display name, e.g. `"DeckLink Quad (1)"`. |
| `mode` | string | Yes | — | DeckLink mode FourCC to play out (`"Hi50"`, `"Hp25"`, …). Determines the raster + frame rate the card opens at; must match the decoded video's raster. 1080p23.98 and 1080p24 are `"23ps"` and `"24ps"`; the other 1080p rates the manager's mode picker offers are `Hp25`, `Hp29`, `Hp30`, `Hp50`, `Hp59` and `Hp60`; the edge's own validation takes any four-character code and leaves it to the card whether it has that mode. `"Hp23"` / `"Hp24"`, which the manager's SDI editors offered through v0.93.0, name no DeckLink mode, so such an output plays nothing; manager releases after v0.93.0 refuse them on every save. |
| `pixel_format` | string | No | `"uyvy422"` | Wire pixel format. `"uyvy422"` (8-bit) is the only one implemented. |
| `audio_channels` | integer | No | `2` | Embedded-audio channels to play out: `0` (video-only), `2`, `8`, or `16`. Audio is scheduled at 48 kHz on the card. |
| `program_number` | integer | No | `null` | MPTS program filter (1-based). `null` selects the lowest program in the PAT. |
| `scte35_injection` | boolean | No | `false` | Translate inbound SCTE-35 cues into SCTE-104 VANC on playout. |
| `audio_offset_ms` | integer | No | `0` | Operator A/V-sync trim for embedded audio, `-1000`..`1000` ms. Positive delays audio; negative advances it. |

Two SDI ports are not co-clocked unless the card is genlocked. Full reference: `bilbycast-edge/docs/sdi.md`.

### Bonded Output

Sends a media flow over the bilbycast multi-path bonding stack — the bonded transport that replaces appliances like Peplink/SpeedFusion with a media-aware multi-path egress. Multiple network paths are aggregated for throughput and failover.

```json
{
  "type": "bonded",
  "id": "out-bonded",
  "name": "Bonded send",
  "bond_flow_id": 42,
  "scheduler": "adaptive",
  "encryption_key": "<64 hex characters>",
  "path_mtu": 1000,
  "paths": [
    { "id": 0, "name": "lte-0", "weight_hint": 1, "transport": { "type": "udp", "remote": "203.0.113.10:7100" } },
    { "id": 1, "name": "lte-1", "weight_hint": 1, "transport": { "type": "udp", "remote": "203.0.113.10:7102" } }
  ]
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `bond_flow_id` | integer | Yes | — | Bond identifier; must match the receiver's value. |
| `paths` | array | Yes | — | Send legs, each with a unique `id`, a `name`, a `weight_hint`, an optional `max_bitrate_bps` ceiling, an optional per-leg `fec`, and a `transport` block. **There is no top-level `remote_addr`** — endpoints are per-leg. |
| `scheduler` | string | No | `adaptive` | `round_robin`, `weighted_rtt`, `media_aware` or `adaptive`. |
| `congestion` | object | No | `null` | Tuning for the `adaptive` scheduler's per-leg capacity controller. |
| `fec` | object | No | `null` | Proactive FEC geometry; must match the receiver's. |
| `redundancy` | object | No | `null` | Duplicate-across-legs redundancy tier. |
| `encryption_key` | string | No | `null` | 64 hex characters — the 32-byte ChaCha20-Poly1305 AEAD key applied per datagram on UDP and relay legs (QUIC legs are already TLS). Both ends must share it. It cannot cover a RIST leg, so a keyed bond with one is refused on every write route and, held in a config already, does not start (Critical `bond_rist_leg_unencrypted`). |
| `retransmit_capacity` | integer | No | auto-derived | Sender retransmit ring capacity in packets. Set only to override the derivation. |
| `equalization` | string | No | `auto` | `auto` / `on` / `off`. Should match the receiver. |
| `max_bonding_latency_ms` | integer | No | derived | Equalization latency budget and loss-recovery deadline. |
| `keepalive_ms` | integer | No | `200` | Keepalive interval. |
| `program_number` | integer | No | `null` | MPTS → SPTS program filter. Must be `> 0` if set. |
| `pid_map` | object | No | `null` | Flat source-PID → target-PID rewrite. See [TS PID remapping](#ts-pid-remapping-pid_map-and-pid_overrides). |
| `priority` | object | No | `null` | Bond priority tier, used by the shared-leg capacity broker. |
| `path_mtu` | integer | No | `1500` | Smallest IP-layer path MTU (bytes) across this bond's legs. The bonded output re-chunks outbound MPEG-TS at 188-byte packet boundaries into datagrams that fit this MTU *after* every per-datagram overhead (IP/UDP, bond header, AEAD envelope, relay / native-UDP tunnel framing, FEC repair headroom), so no leg emits an IP-fragmented datagram. Range `[576, 9000]`. Default `1500` (standard ethernet) derives the classic 1316-byte (7 × 188) TS datagram; a measured ~1000 B cellular bearer derives 752 B (4 × 188). Sender-side only — the bonded input needs no change. See the cellular note below. |

Cellular CGNAT paths routinely drop IP fragments and black-hole PMTU discovery (no ICMP frag-needed returned), so an oversized datagram — a whole I-frame, say — is lost wholesale and unrecoverably even while the leg reports `state=alive` with healthy RTT. Setting `path_mtu` to the measured MTU of the constrained leg eliminates fragmentation; any residual loss is then per-small-datagram and recoverable by the bond's ARQ + FEC. Measure the constrained leg with a DF ping sweep: `ping -M do -s <n>`.

The full Bonded protocol — path adapters, link selection, latency budgets, FEC, and the `path_mtu` reference — is covered in [Bonding](/edge/bonding/). At the receiving end, use a matching [Bonded Input](#bonded-input).

---

## Recording (Flow Attribute)

Continuous flow recording to disk is a per-flow attribute (`recording`) rather than an output type — the writer is a sibling subscriber on the broadcast channel, not an egress. It can never block live outputs.

```json
"flows": [{
  "id": "record-flow",
  "name": "Record live SRT to disk",
  "enabled": true,
  "input_ids": ["live-srt-in"],
  "output_ids": [],
  "recording": {
    "enabled": true,
    "storage_id": "record-flow",
    "segment_seconds": 10,
    "retention_seconds": 86400,
    "max_bytes": 53687091200,
    "pre_buffer_seconds": null
  }
}]
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `enabled` | boolean | No | `true` | When `false`, the writer is built but doesn't subscribe — useful for cron-armed recording via routines. |
| `storage_id` | string | No | flow id | Subdirectory under the replay root. Alphanumeric + `._-`, ≤ 64 chars. |
| `segment_seconds` | integer | No | `10` | Wall-clock segment roll cadence. Range `[2, 60]`. |
| `retention_seconds` | integer | No | `86400` | Oldest-first prune by mtime. `0` = unlimited. |
| `max_bytes` | integer | No | `53687091200` | Oldest-first prune by total size. `0` = unlimited. |
| `pre_buffer_seconds` | integer | No | `null` | When set, the writer auto-arms in **pre-buffer** mode and rolls segments under the matching retention so an operator pressing Start later picks up the last `N` seconds of pre-roll. Range `[1, 300]`. |
| `filmstrip_seconds` | integer | No | `null` | When set, a sibling subscriber writes one 160×90 JPEG every N seconds to `<recording_dir>/thumbs/<pts_90khz>.jpg`, which the manager's Replay page renders as the scrubber filmstrip. Range `[1, 30]`; `null` disables it. Separate from the flow-level `thumbnail` flag — that streams to the manager over WebSocket, this writes to disk for later scrub. It carries real per-interval decode CPU plus disk growth, so size it when planning a compliance recorder, and it needs a build with `media-codecs` (default on). |

A flow with `output_ids: []` and `recording.enabled: true` is a **monitor-only** recorder — recommended for compliance recording.

Storage root resolution order: `BILBYCAST_REPLAY_DIR` → `$XDG_DATA_HOME/bilbycast/replay/` → `$HOME/.bilbycast/replay/` → `./replay/`. Per-recording cap via `max_bytes`; no global root cap.

Full reference, including playback as an input, error catalogue, and Phase 2 / 1.5 features: [Replay](/edge/replay/).

---

## Resource Limits

Optional top-level `resource_limits` block. When set, the edge samples CPU and RAM usage on a periodic tick and emits Warning / Critical events under category `system_resources` when thresholds are exceeded. Optionally gates new flow creation when resources are critical.

```json
{
  "version": 2,
  "resource_limits": {
    "cpu_warning_percent": 80,
    "cpu_critical_percent": 95,
    "ram_warning_percent": 80,
    "ram_critical_percent": 95,
    "critical_action": "alarm",
    "grace_period_secs": 10
  },
  "inputs": [],
  "outputs": [],
  "flows": []
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `cpu_warning_percent` | number | `80` | CPU usage warning threshold (0–100). |
| `cpu_critical_percent` | number | `95` | CPU usage critical threshold. |
| `ram_warning_percent` | number | `80` | RAM usage warning threshold (0–100). |
| `ram_critical_percent` | number | `95` | RAM usage critical threshold. |
| `critical_action` | string | `"alarm"` | What to do when any metric is critical. `"alarm"` — events only, flows continue. `"gate_flows"` — additionally reject new flow creation while any metric is critical. |
| `grace_period_secs` | integer | `10` | Seconds the metric must continuously exceed the threshold before the event fires (debounce). |

Omit the block to disable system-resource alarms entirely. The edge's resource-budget probe (advertised on `HealthPayload.resource_budget`) is independent — that's a one-shot hardware-capability snapshot at startup, not a runtime metric.

---

## Node Tuning

Optional top-level `tuning` block carrying node-wide defaults. Every field is optional, and an absent field means the built-in default — an absent block therefore changes nothing.

These knobs were environment variables until 2026-08, which meant the manager could neither show them nor set them: tuning a node meant editing a systemd unit and restarting, per node, with no audit trail and no way to tell one node's tuning from another's. They are ordinary config fields now and arrive over the same validated `UpdateConfig` path as everything else.

```json
{
  "version": 2,
  "tuning": {
    "ingress_dejitter_ms": 80,
    "ingress_residence_ms": 400,
    "probe_session_limits": true,
    "probe_4k": true,
    "media_player_controller": true,
    "media_player_pcr_deadlines": true
  }
}
```

| Field | Type | Range | Default | Description |
|-------|------|-------|---------|-------------|
| `ingress_dejitter_ms` | integer | 20–2000 | `null` — no node-wide de-jitter | Default ingress de-jitter setpoint. Setting it both **switches the buffer on** and sizes it, for every raw UDP and RTP input that does not carry its own `ingress_dejitter_ms`. A per-input value overrides it. |
| `ingress_residence_ms` | integer | `setpoint + 40` – 5000, where `setpoint` is `tuning.ingress_dejitter_ms` or the built-in 60 ms when that is unset | `max(4 × setpoint, 250)` | Default hard-shed residence cap for that buffer. A packet older than the cap is shed rather than released late, which is what bounds ingress latency when a burst or a source-rate offset outruns the servo's ±5 % authority. A per-input `ingress_residence_ms` overrides it. |
| `probe_session_limits` | boolean | - | `true` | Run the startup hardware encoder / decoder session-capacity probe. `false` trades the manager's "sessions used **of** max" denominator for a faster boot, and disables **both** probe tiers. |
| `probe_4k` | boolean | - | `true` | Run the second-tier 4K session-capacity probe. Ignored when `probe_session_limits` is `false`. |
| `media_player_controller` | boolean | - | `true` | Node-wide default for media-player operator transport control. `false` selects the legacy sequential playout loop **and** withdraws the `media-player-control-v1` capability, so the manager's **Next** button disappears from every media-player flow on this node rather than being offered and refused. A per-input `operator_control` overrides it. |
| `media_player_pcr_deadlines` | boolean | - | `true` | Node-wide default for PCR-anchored TS playout pacing. `false` selects the legacy byte-rate estimate. Use this layer when the *host* is the problem — a stalling disk, a clock step; use the per-input `pcr_deadlines` when one asset is. A per-input value overrides it. |

**`ingress_dejitter_ms` reaches raw UDP and RTP inputs only.** SRT already de-jitters at the transport layer (TSBPD), RTMP and RTSP synthesise their own clock, and a bonded input's reordering buffer would shed the bond's own bursts — those transports deliberately run ingress passthrough and the node-wide setpoint does not enrol them.

**The two probe switches are read once at node start.** Pushing a change to either takes effect at the node's next restart, and the edge says so with a Warning `tuning_requires_restart` event rather than leaving you to infer it from an unchanged Resources card. The two ingress knobs and the two media-player knobs apply on the push and are read when an input next starts, so **restarting the flow** is enough — no node restart.

Each field replaces an environment variable. The config field always wins — a legacy variable that is still read at all sits *below* this block, never above it, because an environment variable that outranked the UI would recreate the silent no-op the migration exists to close. A node that still sets one raises a Warning `deprecated_env_var` event naming the field that replaces it, so a stale unit file shows up on the manager's Events page instead of quietly doing nothing.

**UI:** Manager → node → **Configure** → **Tuning**. The tab is gated on the `node_tuning` capability advertised on `HealthPayload.capabilities`, so an edge too old to honour the block does not offer it.

The **Media Player** section of that tab is gated separately, on `media_player_tuning`. Those two fields landed after `node_tuning` shipped, so an edge from that release advertises `node_tuning`, accepts them on a push and ignores them — precisely the accept-and-ignore failure `node_tuning` exists to prevent, which reusing the bit would have recreated. The rest of the tab still renders on such an edge.

---

## Structured JSON Logging (`logging`)

Optional top-level `logging` block. When a `json_target` is configured, **every operational event the edge emits** — the same events that ride the manager WebSocket `event` channel and are catalogued in [Events and Alarms](/edge/events-and-alarms/) — is additionally written as one JSON line to the chosen sink. This is how a Splunk / Skyline DataMiner / Loki / generic syslog stack picks the edge up without polling the manager. It is purely additive: the manager push and the Prometheus `/metrics` surface are unaffected.

```json
{
  "logging": {
    "json_target": {
      "kind": "file",
      "path": "/var/log/bilbycast/events.jsonl",
      "format": "splunk",
      "max_size_mb": 64,
      "max_backups": 5
    }
  }
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `json_target` | object | No | `null` | The sink. Absent disables the shipper. |
| `json_target.kind` | string | Yes | - | Selects the variant: `"stdout"`, `"file"` or `"syslog"`. |
| `json_target.format` | string | No | `"raw"` | Envelope shape, on all three variants. `"raw"` — generic single-line JSON. `"splunk"` — wraps the envelope in a top-level `{"event": ...}` object so a Splunk HTTP Event Collector forwarder ingests the same line. `"dataminer"` — Skyline DataMiner field renames (`error_code` → `parameter_id`). |
| `json_target.path` | string | `file` only | - | Absolute path to the active log file. 1–4096 characters, no NUL bytes. The parent directory is created best-effort when the shipper starts, so a fresh `"/tmp/events.jsonl"` needs no `mkdir -p`; startup fails only if the open itself fails, which on a running host means a permissions problem rather than a missing directory. |
| `json_target.max_size_mb` | integer | No | `64` | `file` only. Rotate when the active file exceeds this size. Range 1–4096. Backups are `<path>.1` (most recent) … `<path>.N`. |
| `json_target.max_backups` | integer | No | `5` | `file` only. Rotated backups retained; the oldest beyond this is dropped. Range 0–100. `0` truncates on rotate and keeps no backups. |
| `json_target.addr` | string | `syslog` only | - | Syslog destination as `host:port`, e.g. `"127.0.0.1:514"`. RFC 5424 over **UDP**, fire-and-forget — a black-holed collector never blocks the edge. |

Validation rejects an empty or over-long `path`, a `path` containing a NUL byte, a `max_size_mb` outside 1–4096, a `max_backups` above 100, and a syslog `addr` that does not parse as a socket address. `stdout` takes no further fields — use it in a container where the runtime already forwards stdout.

An `update_config` push that omits `logging` preserves what the node already holds (the same treatment as `monitor`, `upgrades`, `resource_limits`, `nmos_registration` and `tuning`), so a push from a manager that does not manage this block cannot silently switch a SIEM feed off.

---

## Upgrade Configuration

Optional top-level `upgrades` block controlling manager-driven binary upgrades. **Off unless `enabled`** — even when the manager schedules one, a node with `enabled: false` rejects it with `error_code: "upgrade_disabled"` and downloads nothing. Operator workflow, rollout strategy and audit trail: [Remote Upgrade](/manager/remote-upgrade/).

```json
{
  "upgrades": {
    "enabled": true,
    "allowed_channels": ["stable"],
    "install_root": "/opt/bilbycast/edge",
    "boot_health_window_secs": 120,
    "max_boot_attempts": 3
  }
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `enabled` | boolean | No | `false` | Master switch. Operators opt in per node. |
| `allowed_channels` | array | No | `["stable"]` | Channels this node will install. `"nightly"` and `"beta"` are available for testbed nodes; a command carrying any other channel is rejected with `upgrade_channel_not_allowed`. |
| `min_version` | string | No | `null` | Minimum semver floor. Any manifest declaring a lower version is refused. |
| `rollback_grace` | integer | No | `1` | How many minor versions back from the installed version the node will still roll *forward* to. Anything older than `current_minor - rollback_grace` is rejected with `upgrade_version_too_old`, even when the manifest is newer than `min_version`. |
| `install_root` | string | No | `/opt/bilbycast/edge` | On-disk install root. The edge writes `versions/<v>/`, the `current` and `previous` symlinks, and `state.json` beneath it — so the service user must own it. See [Ubuntu service install](/edge/install-ubuntu-service/). |
| `boot_health_window_secs` | integer | No | `120` | Window after a respawn in which the new binary must produce healthy manager beats. Failing that, the boot watchdog rolls the symlink back to `previous` and emits `upgrade_rolled_back`. |
| `max_boot_attempts` | integer | No | `3` | Boot attempts on the new binary before automatic rollback. `state.json.boot_attempts` increments on every respawn into `pending_health`; the watchdog reverts on the next boot past this. |
| `manual_only` | boolean | No | `false` | When true the manager may **stage** an upgrade (download, verify, extract under `versions/<new>/`) but the symlink swap waits for a local `kill -SIGUSR1 <pid>`, so a human approves the switchover. |

---

## Flow Assembly (PID Bus — SPTS / MPTS from N inputs)

A flow can optionally carry an `assembly` block that tells the runtime to stop forwarding one input verbatim and instead **build a fresh MPEG-TS from elementary streams pulled off any of the flow's inputs**. Every output type (UDP, RTP, SRT, RIST, RTMP/RTMPS, HLS, CMAF / CMAF-LL, WebRTC) consumes the assembled TS unchanged — no output-type gate.

Three `kind` values:

| Kind | Programs | PCR |
|---|---|---|
| `passthrough` | must be empty | none — forwards the active input verbatim (same behaviour as `assembly = null`) |
| `spts` | exactly one | flow-level *or* program-level `pcr_source` |
| `mpts` | one to 42, unique `program_number` per program | every program needs an effective `pcr_source` |

A program carries at most 33 streams: the assembler sends the PAT and each PMT in one TS packet, and an assembly past either limit is refused `pid_bus_psi_too_large` ([Size limits](/edge/flow-assembly/#size-limits--42-programs-33-streams-a-program)).

Slot sources: **`pid`** (explicit PID off a named input), **`essence`** (first video / audio / subtitle / data ES off a named input, resolved against the input's live PSI catalogue), or **`hitless`** (primary-preference pre-bus merger with 200 ms stall timer — not 2022-7 seq-aware).

PCM / AES3 inputs (ST 2110-30, ST 2110-31, `rtp_audio`) become TS carriers by setting `audio_encode` on the **input** — `aac_lc` / `he_aac_v1` / `he_aac_v2` / `s302m` (ST 2110-31 must use `s302m`).

The plan is hot-swappable at runtime — `UpdateFlowAssembly` replaces the running plan, unchanged slots keep their bus fan-ins (no packet gap), PMT `version_number` bumps mod 32 for changed programs, PAT only when the program set changes, and PSI is re-emitted immediately so receivers see the new PMT before any packet lands on a new `out_pid`. Transitions across the passthrough boundary (passthrough ↔ spts/mpts) are rejected — use a full `UpdateFlow`.

Full reference, examples, validation rules, and monitoring: **[Flow Assembly (PID Bus)](/edge/flow-assembly/)**.

---

## MPTS → SPTS filtering

All outputs — and the thumbnail generator — accept an optional `program_number` selector for down-selecting an MPTS (Multi-Program Transport Stream) input to a single program. Whether the filter rewrites TS bytes or just picks which elementary streams to extract depends on the output type.

### Behaviour matrix

| Output | `program_number = null` (default) | `program_number = N` |
|--------|-----------------------------------|----------------------|
| **UDP / RTP / SRT / HLS** (TS-native) | full MPTS passthrough (current behaviour) | PAT rewritten to a single-program form; only program N's PMT, ES, and PCR PIDs survive. FEC (2022-1) and hitless redundancy (2022-7) operate on the filtered bytes. |
| **RTMP / WebRTC** (re-muxing) | lock onto the lowest `program_number` in the PAT (deterministic — replaces the old "first PMT seen" race) | extract elementary streams from program N's PMT only |
| **Thumbnail generator** (`thumbnail_program_number` on `FlowConfig`) | ffmpeg picks the first program it finds | TS is pre-filtered so ffmpeg only sees program N |

### Rules

- **`program_number` is per-output.** One flow can run three outputs in parallel — one forwarding full MPTS to an archive, one filtered to program 1, and another to program 2 — all sharing the same broadcast channel.
- **`program_number = 0` is rejected** at config load and on manager commands. Program number 0 is reserved for the NIT in the MPEG-TS specification and never identifies a real program.
- **Disappearing programs** (selected program not in the PAT, or a PAT version bump removes it): the output emits nothing until the program reappears. The filter automatically recovers on the next PAT that re-advertises the target.
- **A PMT of any length is read.** A PMT can take two or more TS packets: a dozen streams with language, AC-3, teletext or subtitle descriptors are enough. The filter collects it whole before it decides which PIDs pass. Through v0.119.0 it read the first packet only, so an audio, subtitle or SCTE-35 stream listed past it was dropped, with no alarm, while the forwarded PMT still named it.
- **SPTS inputs** are unaffected — there's only one program, so `program_number = 1` (or whatever it is) filters to the same stream that was already there.

### Example — 2-program MPTS fanning out to three destinations

```json
{
  "inputs": [
    { "id": "mpts-in", "name": "MPTS ingest", "type": "udp", "bind_addr": "0.0.0.0:5020" }
  ],
  "outputs": [
    {
      "type": "udp", "id": "archive", "name": "Archive full MPTS",
      "dest_addr": "10.0.0.5:6000"
    },
    {
      "type": "udp", "id": "prog1-viewer", "name": "Program 1 → ffplay",
      "dest_addr": "127.0.0.1:6001",
      "program_number": 1
    },
    {
      "type": "rtmp", "id": "prog2-rtmp", "name": "Program 2 → CDN",
      "dest_url": "rtmp://live.example.com/app",
      "stream_key": "my-key",
      "program_number": 2
    }
  ],
  "flows": [
    {
      "id": "mpts-flow",
      "name": "Dual-program feed",
      "thumbnail_program_number": 1,
      "input_ids": ["mpts-in"],
      "output_ids": ["archive", "prog1-viewer", "prog2-rtmp"]
    }
  ]
}
```

The archive receives the full MPTS. The `prog1-viewer` UDP output sends only program 1 as a rewritten SPTS (PAT lists one entry, program 1's PMT + ES PIDs). The RTMP output publishes program 2's elementary streams. The manager UI thumbnail shows a frame from program 1.

---

## TS PID remapping (`pid_map` and `pid_overrides`)

Two different knobs, on most TS-carrying inputs and outputs, that both change which PIDs land on the wire.

### `pid_map` — flat PID rewrite

A `{ source_pid: target_pid }` object applied to the emitted transport stream. At most 256 entries; both sides must sit in `0x0010`–`0x1FFE` (`0x0000`–`0x000F` and `0x1FFF` are reserved); an entry whose source equals its target is rejected as a no-op, and each target PID may be used only once.

### `pid_overrides` — per-program PID pinning

An object keyed by **`program_number`**, each value pinning the PIDs of that program's regenerated elementary streams so a downstream decoder stays locked across a switcher hop.

| Key | Description |
|-----|-------------|
| `pmt_pid` | PMT PID for this program. |
| `video_pid` | Video PES PID. |
| `audio_pid` | Audio PES PID. On the passthrough path with a multi-audio program this remaps only the *first* audio PID; use `audio_pids` for the rest. |
| `audio_pids` | `{ source_audio_pid: target_audio_pid }` remap for multi-language / multi-track programs. **Passthrough only** — ignored on the synthetic-TS path, which never carries more than one audio ES. Where it overlaps `audio_pid`, this map wins. |
| `pcr_pid` | PCR PID. Unset means PCR rides the video PID (or audio, if there is no video). It must point at an ES PID that really exists in the PMT — the muxer will not synthesise PCR on a standalone PID. |

Every PID must be in `0x0010`–`0x1FFE`. Within one program, `pmt_pid`, `video_pid` and `audio_pid` must differ; `pcr_pid` may alias video or audio (the standard pattern) but never the PMT PID. `program_number` `0` is rejected — it is reserved for the NIT.

The map behaves differently depending on where the TS comes from:

- **Synthetic-TS carriers** (RTMP, RTSP, WebRTC, ST 2110-20, `test_pattern`, `media_player`, `replay`) emit exactly one program, so the map must hold **exactly one entry, keyed `1`**. Anything else is rejected at config load, naming Flow Assembly as the route to multi-program output.
- **TS-source transcoders and passthrough rewriters** key the map by the **live `program_number`**. Programs not listed pass through untouched.

`audio_pids` is matched against the live PMT by literal source PID, so an upstream renumber silently inerts the entry rather than erroring — the manager surfaces that against the PSI catalogue.

`pid_overrides` is accepted and validated on the SDI input but **not applied**: the SDI capture path runs no ingress post-process stage.

---

## SMPTE 2022-1 FEC Configuration

Forward Error Correction parameters used by `fec_decode` (on RTP inputs) and `fec_encode` (on RTP outputs).

```json
{
  "columns": 8,
  "rows": 8
}
```

| Field | Type | Required | Range | Description |
|-------|------|----------|-------|-------------|
| `columns` | integer | Yes | 1-20 | L parameter: number of columns in the FEC matrix. |
| `rows` | integer | Yes | 4-20 | D parameter: number of rows in the FEC matrix. |

The FEC matrix protects `columns x rows` media packets with up to `columns + rows` parity packets: one per column (the XOR of its D packets) and one per row (the XOR of its L packets). A single lost packet is rebuilt from the parity of its column or its row, and a rebuilt packet can complete another column or row in turn. Larger matrices cost less bandwidth but take longer to repair a loss.

Common configurations:
- `5 x 5` -- 40 % overhead, short repair delay
- `8 x 8` -- 25 % overhead; the largest matrix every column and row of which carries FEC
- `4 x 8` (`columns: 4`, `rows: 8`) -- column FEC repairs a burst of up to 4 consecutive losses on a 2022-7 input with `path_differential_ms` (a single-leg input repairs only last-row losses; see below)

What the encoder protects, and what it does not:
- **The datagrams as sent.** FEC is computed over each RTP datagram the output puts on the wire — its sequence number and the bytes after its 12-byte RTP header — and a packet sits in the matrix at its sequence number minus the matrix's base, on the encoder exactly as on the decoder. Every RTP output now numbers what it sends itself ([The RTP header it sends](#rtp-output)), so the numbers it protects are contiguous. A sequence number that never went out leaves its column and row without FEC instead of shifting every later packet (up to and including v0.116.0 a 2022-7 output forwarding RTP from an upstream with losses hit this). One sent a second time with other bytes inside the open matrix (an upstream that restarts, or is switched onto a stream numbered nearby) leaves its column and row without further FEC in that matrix, since a receiver may hold either copy; a step back into a matrix whose every packet has already gone out sends no further FEC at all.
- **Only the first 8 columns and 8 rows.** The FEC header names its column or row in 3 bits, so with `columns` or `rows` above 8 a packet in column 8 or later is protected only by its row, one in row 8 or later only by its column, and one in both not at all. The output logs a warning at start when it is configured that way, except with `columns: 1`, which sends no row FEC and so loses nothing to the limit. `10 x 10` therefore sends 16 parity packets per 100, not 20.
- **`columns: 1` sends column FEC only.** A one-packet row's parity is a copy of that packet, which a receiver that has already closed the matrix would publish a second time.
- **A column or row of mixed packet sizes gets no FEC.** The parity is padded to its longest packet and carries no length recovery, so a shorter packet would be rebuilt with a trailing run of zero bytes. Every datagram the output builds from TS is 1316 bytes after its header: it re-cuts the flow's TS into seven-packet datagrams, raw TS and RTP alike, so a datagram `program_number`, `pid_map` or `pid_overrides` thinned, a Take's PSI and a slate's loop-splice remainder all go out inside full ones. Only an RTP payload that is not whole TS packets (an essence) goes out at its own size. Up to and including v0.116.0 RTP was re-wrapped as it arrived, and each of those went out short.
- **A late packet gets no FEC.** A datagram whose sequence number is behind the open matrix by less than a whole matrix goes out unprotected and leaves the open matrix as it was; up to and including v0.116.0 it started a new matrix at itself, leaving the open one without FEC. Since every RTP output numbers its datagrams itself, in the order it sends them, no output of this edge meets one.
- **Bilbycast's own framing.** FEC datagrams travel on the media port behind a `BCFE` magic and a 10-byte header with no length, timestamp or mask recovery. Only a bilbycast RTP input with `fec_decode` reads them; a third-party SMPTE 2022-1 decoder does not.

**A receiver that starts mid-stream.** An input with `fec_decode` (single-leg or a 2022-7 leg) that starts while its sender is already running — a node or flow restart, an upgrade, `add_input` — discards any FEC that arrives before its first media packet: a parity is sent right after the last packet it covers, so one received before any media covers only packets sent before the receiver started. The first matrix can therefore lose a packet without repair. Up to and including v0.116.0 such FEC was applied to the first matrix the receiver opened, publishing rebuilt packets with bytes never sent, or a real packet a second time, and counting them in `packets_recovered_fec`. The fix is on the receiver alone, so it works with old and new senders.

**A packet that arrives late.** A received datagram behind the open matrix by less than a whole matrix (`columns` × `rows` datagrams) is taken as reordered, not as the start of a new stream. It is published like any other received datagram (a single-leg input drops it, without reaching the decoder, when FEC already rebuilt and published it), and the open matrix keeps everything it holds. With `columns` of 3 or more, a matrix's own first datagram arriving shortly after its second is taken into it, provided no FEC for that matrix has arrived yet. A step back of a whole matrix or more still starts a new matrix. Up to and including v0.116.0 any datagram behind the open matrix started a new one there, dropping the open matrix's datagrams and the FEC still to come for them, so a reorder across a matrix boundary, or the late original of a datagram FEC had already rebuilt, cost the next matrix its repairs.

**A sender that restarts.** An RTP output picks a new random SSRC and sequence number each time it starts (a flow or node restart, an upgrade). A datagram under another SSRC than the decoder follows now starts a new matrix, keeping nothing of the old stream's, on single-leg inputs and 2022-7 legs alike. Once every datagram of a matrix has arrived or been rebuilt, the matrix takes nothing more until the next one opens: a duplicate, or a sender restarting a few numbers back, is published but filed nowhere. FEC naming another base inside the window drops the FEC held for the old base; a duplicated header-only datagram no longer counts twice towards completing a matrix; and a rebuilt datagram's RTP header comes from the newest datagram in the matrix. Up to and including v0.116.0 a restart whose new number landed within a matrix of the open one had its datagrams filed among the old stream's, and a loss could be rebuilt from both streams' bytes and published — with two columns, even with no loss at all. An FEC datagram carries no SSRC, so one of the old stream's that the link delivers after the restarted sender's first datagram is still applied; a restart takes far longer than a reorder lasts. Nothing changes on the wire.

**Where a repaired packet lands.** Column FEC follows the last row of its column, so a loss outside the last row is rebuilt up to (rows − 1) × columns datagrams after newer ones (about 60 ms at 8 x 8 and 10 Mbit/s). A **2022-7 RTP input with `path_differential_ms`** at least that long releases repairs in sequence order, so every repair reaches its outputs. A **single-leg RTP input** publishes a rebuilt packet only when it is ahead of every packet it has already published: a late one is withheld (it stays in the matrix, where it can still help rebuild others) and is not counted in `packets_recovered_fec`, because a datagram out of order — continuity errors, a PCR that steps back — is worse downstream than the loss it repairs. In practice a single-leg input therefore repairs a single loss in the last row of the matrix, and drops a received datagram FEC has already rebuilt and published (one under that sequence number with other bytes is new content, and is published). An RTP input with `fec_decode` used as a leg of a seq-aware Hitless slot in a [Flow Assembly](/edge/flow-assembly/) is a single-leg input too. A 2022-7 input without `path_differential_ms` publishes repairs as they come, late or not.

:::caution[Upgrade receivers before senders]
Up to and including v0.116.0 the encoder computed FEC over the flow's broadcast items — the input's sequence numbers and bytes — rather than the datagrams it sent, so `fec_encode` protected nothing except on a 2022-7 output fed RTP, and there only while upstream numbering had no gaps. Now that FEC repairs real losses, upgrade every edge receiving with `fec_decode` **before** the edges sending with `fec_encode`: an older single-leg receiver publishes every repair the moment it is rebuilt, out of order. An older sender feeding a new receiver behaves as before (its FEC rarely lines up and is mostly ignored).
:::

---

## SMPTE 2022-7 SRT Redundancy

Both SRT input and SRT output support SMPTE 2022-7 hitless redundancy via a second SRT leg. The parent SRT config defines leg 1; the `redundancy` block defines leg 2.

### Input: two legs, one merger

Packets from both legs are merged using RTP sequence numbers, providing seamless failover if one path fails. A raw-TS payload carries no sequence number the legs share, so it runs active-leg failover instead: the edge forwards one leg and switches to the other when the forwarded leg falls silent for 50 ms, and raises the Warning `redundancy_failover_mode` to say it is not hitless. On raw TS a packet the forwarded leg loses is not filled from the other leg, and a failover is not hitless either: the output is silent for at least the 50 ms, and the other leg's stream picks up wherever it has got to. For a hitless merge and per-packet gap fill, have the sender wrap the TS in RTP (SMPTE ST 2022-2). Which of the two the pair runs is settled once, from the first datagram either leg delivers that is not NULL packets alone (see [Payload format](#srt-input)), so a sender's idle keepalive arriving first does not put an RTP pair into failover.

Each input leg is accepted (listener) or dialled (caller / rendezvous) on its own from the start, so either leg alone carries the input — neither waits for the other. When a leg is lost (`Redundant leg {n} lost`) it is re-acquired about 1 s later, a listener leg re-accepting on its listener and a caller leg re-dialling with the usual back-off (up to 30 s between attempts), while the other leg carries on in the same merger. Only a loss that leaves neither leg connected raises the Critical `Both redundant legs lost` and starts the merger, the failover and format detection afresh. A listener leg that has had no caller 15 s into its first acquisition raises a Warning, `SRT input 2022-7 leg {n} did not connect within 15s; still trying`, and keeps waiting; a caller leg that cannot reach its peer latches `SRT input connection failed` after five attempts instead — a Warning while the other leg is connected, Critical otherwise. Each leg reports its own SRT stats: `srt_stats` is leg 1 and `srt_leg2_stats` leg 2, each present while its leg is connected.

A **listener** leg that has delivered nothing 3 s plus its TSBPD delay after the other leg first delivered since its accept — the other leg still delivering, which says the source is not silent — is taken for a stale accept: a caller that gave the connection up while it waited in the listener's queue, which keeps accepting (up to 16) while the leg is attached. It raises the Warning `SRT input 2022-7 leg {n} stale connection detected`, is dropped and accepts the next caller at once, with no `Redundant leg {n} lost`. Nothing is judged while the other leg is down or silent, so a healthy leg of a silent source is never dropped; a stale accept then breaks on the peer idle timeout as before. A queued connection libsrt has already given up is closed on accept with no event. Each leg's receive latency is read as libsrt negotiated it once the leg connects, so a sender asking for more latency than the edge does no longer makes the later leg look like a moved stream. When both legs are lost, the gaps the merger was still waiting for count as lost at once, so `packets_lost` can read slightly higher after an outage of both legs than it did. Up to and including v0.116.0 a stale accept held the leg until the peer idle timeout (30 s by default) while the caller's new connection waited behind it.

Up to and including v0.116.0 each connect cycle waited on leg 1 with no timeout before leg 2 was tried at all, gave leg 2 one 15 s attempt per cycle, and redialled a lost leg only once both were gone. A leg 1 down at start therefore kept the input off air on a healthy leg 2, and once leg 2 had blipped or missed its 15 s, a later loss of leg 1 alone took the input off air with a false Critical `Both redundant legs lost`.

:::caution[Without `path_differential_ms`, a leg that runs ahead with a hole is not hitless]
Unbuffered, the merger forwards each packet as it arrives, and each leg's TSBPD takes in its own path delay, so a leg with the shorter path, or the lower `recv_latency_ms`, delivers ahead of the other by that difference — and a freshly connected leg can sit a few milliseconds ahead on its new connection's own time base. When such a leg comes back while the trailing leg carries, or skips packets it could not recover in time (a fresh connection's first retransmissions can miss a short latency), the merger forwards past the gap at once and fills it from the trailing leg as those packets arrive. For about the lead the output then interleaves two stream positions — CC errors and a PCR step back — and a lead of 1024 packets or more (the merger's window) is skipped instead. Neither shows in `packets_lost` or raises an event beyond the leg's connected Info. With receive latencies set apart on purpose (say 120 ms and 1 500 ms), every return of the lower-latency leg repeats it, over about the latency difference. A trailing leg returning re-joins behind and is hitless. Set `path_differential_ms` above the lead (next section), or keep the legs' paths and receive latencies matched.
:::

### Input: holding the legs with `path_differential_ms`

Set on an SRT input's `redundancy` block (5–2000 ms, the same field as on the RTP input), `path_differential_ms` makes the pair's merger hold every packet that long from its first arrival on either leg and release in sequence order. The output runs that much later, constantly, and a leg that brings a sequence number late still fills the gap the other left, as long as it arrives within the hold and within 1024 sequence numbers of the newest packet. A returning leading leg, and the holes a fresh leg's too-late drops leave, are then filled from the trailing leg in order, and a returning leading leg brings the output forward by its lead in one in-order burst. Unset, the merger forwards each packet as it first arrives, as before. Size it against three limits:

- **Above the legs' lag** — the difference between their receive latencies (`recv_latency_ms`, else `latency_ms`) plus the difference between their paths' delays, with headroom. A shorter hold still releases in order, but the later leg's copies arrive after their packets have gone and fill nothing, so the later leg only covers the earlier one failing outright. Such copies count in `late_duplicates`, which is no loss, while they come within 2048 sequence numbers of the newest release; further back the merger cannot tell them from loss and counts them in `late_dropped`, as it does a gap fill that came too late. `gap_lost` is what the output actually missed. `max_observed_path_diff_us` measures the skew between a packet's two copies whether or not the first was still held, so a reading above the hold is the figure to raise it past.
- **Under 1024 packets of lag**, the merger's window. A copy further behind the newest packet fills nothing, and a returning leading leg whose lead is that long is skipped however long the hold. At a 1.38 s lag (legs at 120 ms and 1 500 ms) that is about 740 packets a second, some 8 Mbit/s of seven-packet RTP/TS; a re-attached leg's lead of a few milliseconds fits at any ordinary rate.
- **Under 12 000 packets held** — the packet rate times the hold: under about 63 Mbit/s at the 2000 ms maximum, 126 Mbit/s at 1000 ms. Past it the merger drops what arrives (`buffer_overflow_dropped`, and `packets_lost`) until its oldest packets release, a burst every hold.

A packet a leg brings only after the hold has released past its sequence number is lost, and counts in `packets_lost`. The merger's stats appear on the input as [`buffered_hitless`](/edge/api-reference/), as on the RTP input, from the first packet that shows the legs carry RTP until both legs are lost, with the counts carried across; the manager shows them on the input's **SMPTE 2022-7 Buffered Merger** card. With the hold set, the pair also checks that both legs carry one SSRC, as an RTP input does: legs that go on carrying RTP under different SSRCs for the merger's stale time, both delivering, raise `redundancy_ssrc_mismatch` once per episode. A source that changes its SSRC changes it on both legs and counts nothing. When both legs are lost, what the merger holds still goes out at its own release time, ahead of anything the legs bring back — or at once and in sequence order ahead of it, should the legs come back with raw TS, which passes no hold. On a raw-TS payload the field does nothing, and the `redundancy_failover_mode` Warning carries `details.path_differential_ms` to say so. An SRT output refuses the field.

Edges after v0.116.0 advertise the `srt-path-differential` capability. An older edge accepts the field and ignores it, merging unbuffered, which looks like success, so the manager's SRT input form shows **Path differential (ms)** in its 2022-7 Redundancy section only on an edge that advertises the bit, and the manager refuses an SRT input carrying the field for an edge that does not, with `422` and `error_code: "srt_path_differential_not_supported"`, on every route that sends an input or a whole configuration (see [Config Reconciliation](/manager/config-reconciliation/#version-gated-fields)).

Up to and including v0.116.0 `late_dropped` also counted the harmless late copies, and `max_observed_path_diff_us` measured only a copy that found its twin still held: with the legs further apart than the hold it read at or below the hold, or nothing, except after the leading leg lost a run of packets lasting longer than the skew less the hold, when the other leg's late gap fills kept the packets after the run held past their release and their copies read the full skew. Dashboards on `late_dropped` will see it fall. Manager releases after v0.91.0 show **Late Duplicates** beside **Late Dropped** on the Buffered Merger card, each tooltip saying which is loss, and flag "Hold shorter than the measured skew — raise Path differential" when the largest skew measured passes the hold; manager releases up to and including v0.91.0 threw on that card for every flow carrying the merger's stats, which stopped the node page's live update.

### Output: both legs, independently

Packets are duplicated and sent on both legs simultaneously. Each output leg is accepted or dialled on its own from the start too, and never gives up: a leg that has not connected 15 s into its first acquisition raises a Warning, `SRT output '{id}' 2022-7 leg {n} did not connect within 15s; still trying` (`details.other_leg` `carrying` / `down`), and keeps trying while the other leg carries. Each leg reports its own SRT stats — `srt_stats` is leg 1 and `srt_leg2_stats` leg 2, each present while its leg is connected — and each attach raises an Info event: `SRT output '{id}' connected` for leg 1, `SRT output '{id}' 2022-7 leg 2 connected` for leg 2.

When one leg's send fails the output raises a Warning `redundancy_output_leg_lost` (`SRT output '{id}' 2022-7 leg {n} lost; reconnecting`), that leg's stats disappear, and the leg is re-acquired about 1 s later (a caller leg then backs off up to 30 s between attempts) while the other leg carries on. `details.other_leg` says whether the other leg is `carrying` or `down`; a loss that leaves neither leg attached also raises `SRT output '{id}' disconnected`, and the output, still subscribed, discards what it receives without counting it as drops, so it reads `waiting`. `packets_sent` and `bytes_sent` count each packet once — by leg 1 while it is connected, else by leg 2 — so an output carried by leg 2 alone still reads `active`; around a handoff a few packets still queued can be counted twice or not at all (stats only).

A **caller** (or rendezvous) leg that cannot reach its peer raises `SRT output '{id}' 2022-7 leg {n} cannot reach its peer — {n} consecutive connection attempts failed, still retrying` (`error_code: srt_output_peer_unreachable`, as on a single-leg caller output) at its fifth consecutive failed attempt and every twentieth after, counted afresh on every acquisition: a Warning while the other leg is attached, a Critical otherwise. Leg 1's attempts drive the output's `connect_failed` state only while leg 2 is not attached, so an output leg 2 carries stays in service. A **listener** leg judges each caller it attaches by the ACKs to its own first datagrams: none within 3 s of the first one sent, and it raises `SRT output '{id}' 2022-7 leg {n} stale connection detected`, drops that caller and accepts the next at once, with no leg-lost Warning, while the other leg carries on. A queued connection libsrt has already given up is closed on accept with no event. Up to and including v0.116.0 a 2022-7 output's caller legs raised no failed-attempt event at all, and a listener leg sent into a stale caller unjudged until the peer idle timeout.

Up to and including v0.116.0 leg 1 was accepted or dialled first with no timeout, leg 2 got one 15 s attempt per connect cycle (raising `SRT output '{id}' 2022-7 leg 2 did not connect within 15s; running single-leg` when it missed it), and a lost leg stayed down until both legs had gone and the pair reconnected, so the output ran unprotected meanwhile. A leg 2 that missed its 15 s still counted as alive, so a later loss of leg 1 left the output down until it was restarted.

### Leg 2 fields

```json
{
  "redundancy": {
    "mode": "listener",
    "local_addr": "0.0.0.0:9001",
    "remote_addr": null,
    "latency_ms": 500,
    "passphrase": "encryption-key",
    "aes_key_len": 32
  }
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `mode` | string | Yes | - | SRT mode for leg 2: `"caller"`, `"listener"`, or `"rendezvous"`. |
| `local_addr` | string | Yes | - | Local bind address for leg 2. |
| `remote_addr` | string | Conditional | `null` | Remote address for leg 2 (required for caller/rendezvous). |
| `latency_ms` | integer | No | `120` | SRT latency for leg 2. |
| `passphrase` | string | No | `null` | AES encryption passphrase for leg 2 (10-79 characters). |
| `aes_key_len` | integer | No | `16` | AES key length for leg 2 (16, 24, or 32). |
| `crypto_mode` | string | No | `null` | Cipher mode for leg 2: `"aes-ctr"` or `"aes-gcm"`. |
| `path_differential_ms` | integer | No | `null` | **SRT input only** (refused on an SRT output). The pair's hold, 5–2000 ms: each packet is kept that long from its first arrival on either leg, then released in sequence order. Unset forwards each packet at once. Set it above the legs' receive-latency difference plus their path-delay difference; that lag must stay under 1024 packets, and the packet rate times the hold under 12 000 packets. Does nothing on a raw-TS payload. See [holding the legs](#input-holding-the-legs-with-path_differential_ms). |

Legs can use different SRT modes, different ports, different latency values, and even different encryption settings (though using the same settings is recommended for simplicity).

---

## Native libsrt SRT bonding (socket groups)

SRT inputs and outputs also support **native libsrt socket-group bonding** via an inline `bonding` block — not `redundancy`, which is the app-layer alternative and is refused alongside it. Where `redundancy` merges two independent SRT sessions inside the edge, bonding is the libsrt wire protocol: the peer sees a single bonded session and speaks the group handshake, so it interoperates with `srt-live-transmit grp:BROADCAST://` / `grp:BACKUP://`, Haivision socket groups, and any other libsrt peer.

This is unrelated to the [bilbycast bonding stack](/edge/bonding/), which is a proprietary multi-path transport needing a bilbycast node at both ends.

```json
{
  "type": "srt",
  "mode": "caller",
  "latency_ms": 200,
  "bonding": {
    "mode": "broadcast",
    "endpoints": [
      { "addr": "203.0.113.10:9000" },
      { "addr": "203.0.113.11:9000" }
    ]
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `mode` | string | Yes | `"broadcast"` (all members active, libsrt dedups) or `"backup"` (primary / failover). |
| `endpoints` | array | Yes | 2–8 member entries; duplicate addresses are rejected. |
| `endpoints[].addr` | string | Yes | Caller mode: remote peer address. Listener mode: the list is advisory — the parent `local_addr` is the single bind, because the libsrt group handshake is multiplexed on one listener. |
| `endpoints[].local_addr` | string | No | Caller-only: the source address this member binds (its IP, and its port when non-zero) — use it to pin each leg to a different NIC. Rejected in listener mode. **Wins over `interface_binding`.** `0.0.0.0:0` / `[::]:0` means unbound. A source of the other address family than `addr` is not applied: the member connects unbound and a one-shot Warning `srt_bond_source_not_applied` says so. Prefer port `0`: two members bound to the same fixed `ip:port` share one libsrt multiplexer. |
| `endpoints[].weight` | integer | No | Backup-mode priority; **lower is preferred**, and `0` (the default) is the most preferred value. Rejected with a non-zero value in broadcast mode. libsrt's own weight runs the other way (greater is preferred), so the edge hands libsrt each member's **rank**: the lowest configured weight gets the highest libsrt weight, and equal weights stay equal. |
| `endpoints[].interface_binding` | object | No | Caller mode, loose only: when `local_addr` is unset, the member binds the primary IPv4 address of this NIC as its source. **Resolved again on every connect and member re-add**, so a DHCP or cellular address change is followed. A NIC missing when the input or output starts aborts it (Critical, as on every SRT surface); one that disappears later leaves the member down and retried. Against an IPv6 peer the member connects unbound, with `srt_bond_source_not_applied`. |

**Rules:**
- `bonding` and `redundancy` are **mutually exclusive** on the same SRT input or output — bonding replaces the app-layer 2022-7 merge with the wire-native group handshake.
- `rendezvous` mode does not support bonding (libsrt's group handshake has no rendezvous variant); the combination is rejected at config load.
- Every SRT option on the parent — latency, encryption, `stream_id`, `packet_filter`, MSS, `payload_size`, retransmit algorithm — applies to **all** members uniformly.
- Bonded outputs compose with every other per-output stage: `program_number`, `audio_encode` (with its companion `transcode`), `video_encode`, output `delay`, and `transport_mode: "audio_302m"`.

**Member recovery (caller mode).** libsrt removes a member whose link breaks — after the peer idle timeout (`peer_idle_timeout_secs`, 30 s by default), which is therefore how long a dead link takes to be noticed — and never brings it back itself. The edge does: on its 1 s stats poll it re-adds any member that is missing or broken, with the same source and weight, backing off 1 s, 2 s, 4 s … up to 30 s, and back to immediate once the member is live again. A member that could not be reached when the group first connected is retried the same way, and a member whose NIC is missing is left out of a connect attempt rather than failing it (unless no member is left). The re-added member joins the running group in place, so the healthy members — and the media — are never interrupted.

Re-adding happens **only while at least one member is still Idle or Running**. When every member is down, the group is torn down and redialled whole: libsrt counts a member that is still handshaking as healthy, so a member added to a group with no live link would keep the dead group from ever being declared failed.

Redundancy loss is reported: a Warning `srt_bond_member_down` once the group has run below its configured member count for `max(connect timeout + 2 s, 5 s)` while at least one member is live, naming each down member with its source and last error, and an Info `srt_bond_member_restored` once every member is back — one pair per episode, carried across a whole-group reconnect. **Listener mode** cannot re-add a member (only the remote caller can, by re-connecting it into the same group), but raises the same pair when an accepted bonded session runs below the most members it has had. See [Events and Alarms](/edge/events-and-alarms/).

:::caution[Upgrading from v0.116.0 or earlier: member sources and weights are now applied]
Up to and including v0.116.0, `local_addr`, `interface_binding` and `weight` on bonding endpoints were accepted and silently ignored — every member left by the host's default route, and libsrt chose the backup-mode primary — and a bonded **caller** group was torn down before its first member finished the handshake, so it redialled in a loop without carrying media. Now:

- **Each member really binds its source.** This is loose binding: the kernel still routes by its table, not by the source address. On a multi-homed host **without source-based policy routing**, a member pinned to a NIC that is not the kernel's egress for its peer may never connect (an upstream that filters foreign source addresses drops it), and if **every** member is pinned that way the whole bond can fail to connect. Check each pinned member before upgrading with `ip route get <peer> from <source>`, and add a source rule where the egress is wrong (`ip rule add from <source> table <n>` plus a default route via that NIC's gateway in table `<n>`). Such a member's `last_error` reads *the handshake did not complete from source … (no answer, or the peer rejected it)* — in `srt_bond_member_down` while another member is live, and, when every member is affected (the group connects and then fails whole, again and again), in the `members` list of the whole-group disconnect Warning. A peer refusing the members (a passphrase or stream id it does not accept) reads the same.
- **An explicit `local_addr` must be an address of this host.** One that is not — a typo, or a static IP the DHCP server or carrier has since changed — leaves that member unable to open its socket. If every member is like that the bond does not connect at all: a bonded input raises `SRT input connection failed` naming the source, and a bonded caller output raises a Critical `srt_bond_connect_failed` with the same text in `details.error` and each member's source in `details.members`, and reads `connect_failed` (up to v0.118.0 the output raised nothing for it and only logged it). Check with `ip -br addr | grep <source-ip>`, and prefer `interface_binding` where the address can change.
- **In backup mode with distinct weights, the configured primary (lowest weight) is enforced**: once it is up libsrt switches to it, and a re-added higher-priority member takes over again when stable.
:::

Per-leg telemetry is surfaced as `srt_bonding_stats` on the input / output snapshot: an `aggregate` block plus one entry per member carrying `endpoint`, `socket_status`, `member_status` (`running` / `idle` / `pending` / `broken`), `weight` and the member's own SRT stats. On a **caller** group `weight` is the configured weight of the member's endpoint (lower is preferred); on a **listener** group it is the weight the remote caller sent in the group handshake, which is libsrt's (greater is preferred) — from a bilbycast caller, the rank described above, not its configured number.

---

## SRT Connection Modes

| Mode | Initiator | `remote_addr` required | Use case |
|------|-----------|----------------------|----------|
| `caller` | This endpoint connects to a remote listener | Yes | Sending to a known destination. Most common for outputs. |
| `listener` | This endpoint waits for incoming connections | No | Accepting streams from remote callers. Most common for inputs (ingest servers). |
| `rendezvous` | Both sides connect simultaneously | Yes | NAT traversal. Both sides must use rendezvous mode and know each other's address. |

---

## CLI Argument Overrides

Command-line arguments override values from the config file. This is useful for deployment automation and containerization.

```
bilbycast-edge [OPTIONS]

Options:
  -c, --config <PATH>          Path to configuration file [default: ./config.json]
  -p, --port <PORT>            Override API listen port
  -b, --bind <ADDRESS>         Override API listen address (legacy single-address)
      --bind-addrs <ADDRS>     Override API dual-stack listener addresses (comma-separated,
                               e.g. 0.0.0.0,[::]); takes precedence over --bind
      --monitor-port <PORT>    Override monitor dashboard port
  -l, --log-level <LEVEL>      Log level: trace, debug, info, warn, error [default: info]
      --print-setup-token      Print the one-shot setup-wizard bearer token and exit
      --print-capabilities     Print compiled-in features + advertised capabilities and exit
  -h, --help                   Print help
  -V, --version                Print version
```

| Argument | Config field overridden | Example |
|----------|----------------------|---------|
| `--port` | `server.listen_port` | `--port 9443` |
| `--bind` | `server.listen_addr` (legacy single address) | `--bind 127.0.0.1` |
| `--bind-addrs` | `server.listen_addrs`, which supersedes `server.listen_addr` — so it outranks `--bind` | `--bind-addrs 0.0.0.0,[::]` |
| `--monitor-port` | `monitor.listen_port` | `--monitor-port 9091` |
| `--log-level` | (runtime only, not in config) | `--log-level debug` |
| `--print-setup-token` | (none — prints the token from `secrets.json` and exits) | `--print-setup-token` |
| `--print-capabilities` | (none — prints and exits; loads no config, opens no socket, runs no hardware probe) | `--print-capabilities` |

The log level can also be set via the `RUST_LOG` environment variable, which takes precedence over the `--log-level` argument when set. Supports fine-grained filtering (e.g., `RUST_LOG=bilbycast_edge=debug,tower_http=info`).

**Examples:**

```bash
# Use a specific config file
bilbycast-edge --config /etc/bilbycast/production.json

# Override port for containerized deployment
bilbycast-edge --config config.json --port 443 --bind 0.0.0.0

# Debug logging
bilbycast-edge --config config.json --log-level debug

# Fine-grained logging via environment
RUST_LOG=bilbycast_edge=debug,tower_http=info bilbycast-edge --config config.json
```

---

## Config Persistence Behavior

bilbycast-edge automatically persists configuration changes to disk when flows are modified through the API. Flow configs (including user parameters like SRT passphrases, RTSP credentials, RTMP keys) go to `config.json`, infrastructure secrets go to `secrets.json`:

- **Create flow** (`POST /api/v1/flows`) -- Appends the new flow and saves (flow parameters stay in `config.json`).
- **Update flow** (`PUT /api/v1/flows/{id}`) -- Replaces the flow in-place and saves.
- **Delete flow** (`DELETE /api/v1/flows/{id}`) -- Removes the flow and saves.
- **Add output** (`POST /api/v1/flows/{id}/outputs`) -- Appends the output and saves.
- **Remove output** (`DELETE /api/v1/flows/{id}/outputs/{oid}`) -- Removes the output and saves.
- **Replace config** (`PUT /api/v1/config`) -- Replaces the entire config and saves. An infrastructure secret the body leaves out — as `GET /api/v1/config` returns it — keeps the node's own value, within a block the body keeps (leaving out the `manager` block, a tunnel or an uplink removes its secrets with it); one the body names `null` is removed — except that a tunnel the body adds or changes is validated as on `POST /api/v1/tunnels`, so a relay tunnel left without its `tunnel_encryption_key`, or a direct one without its `tunnel_psk`, is refused with 400. See [API reference → PUT /api/v1/config](/edge/api-reference/#put-apiv1config).
- **Get config** (`GET /api/v1/config`) -- Returns the config with infrastructure secrets stripped. Flow parameters (passphrases, credentials, keys) are included in the response.

### Atomic writes

All config saves use an atomic write strategy: both `config.json` and `secrets.json` are written to temporary files (`.json.tmp`), then atomically renamed to the target paths. This prevents corruption if the process is interrupted during a write. A save that fails — a full disk part way through the write, or a rename that is refused — removes its temporary file rather than leaving it beside the file it never replaced. `secrets.json` is written with `0600` permissions (owner-only) on Unix.

### Default config

If the config file does not exist when bilbycast-edge starts, an empty default configuration is used:

```json
{
  "version": 2,
  "server": {
    "listen_addr": "127.0.0.1",
    "listen_addrs": ["127.0.0.1", "[::1]"],
    "listen_port": 8080
  },
  "inputs": [],
  "outputs": [],
  "flows": []
}
```

A fresh config binds **loopback only**, by design: the edge's control plane is the outbound manager WebSocket, so it needs no inbound listener to be managed, and the local API ships with auth disabled. Widen it deliberately — `--bind-addrs 0.0.0.0,[::]` or `server.listen_addrs` — and enable `server.auth` when you do.

### Reloading from disk

Use `POST /api/v1/config/reload` to re-read both `config.json` and `secrets.json` from disk. This is useful after manual edits or after deploying new config files via external tooling (e.g., Ansible, Chef).

---

## Common Configuration Scenarios

### Minimal: RTP receive and forward (no auth)

```json
{
  "version": 2,
  "server": {
    "listen_addr": "0.0.0.0",
    "listen_port": 8080
  },
  "inputs": [
    {
      "id": "in-1",
      "name": "RTP Ingest",
      "type": "rtp",
      "bind_addr": "0.0.0.0:5000"
    }
  ],
  "outputs": [
    {
      "type": "rtp",
      "id": "out-1",
      "name": "Forwarded Output",
      "dest_addr": "192.168.1.50:5004"
    }
  ],
  "flows": [
    {
      "id": "passthrough",
      "name": "RTP Passthrough",
      "enabled": true,
      "input_ids": ["in-1"],
      "output_ids": ["out-1"]
    }
  ]
}
```

### Multicast receive with FEC and trust boundary filters

```json
{
  "version": 2,
  "server": {
    "listen_addr": "0.0.0.0",
    "listen_port": 8080
  },
  "inputs": [
    {
      "id": "mcast-in",
      "name": "Multicast Ingest",
      "type": "rtp",
      "bind_addr": "239.1.1.1:5000",
      "interface_addr": "10.0.0.100",
      "fec_decode": {
        "columns": 8,
        "rows": 8
      },
      "allowed_sources": ["10.0.0.1"],
      "allowed_payload_types": [33],
      "max_bitrate_mbps": 50.0,
      "tr07_mode": true
    }
  ],
  "outputs": [
    {
      "type": "rtp",
      "id": "local-out",
      "name": "Local Multicast Output",
      "dest_addr": "239.1.2.1:5004",
      "interface_addr": "10.0.0.100",
      "fec_encode": {
        "columns": 8,
        "rows": 8
      },
      "dscp": 46
    }
  ],
  "flows": [
    {
      "id": "multicast-feed",
      "name": "Multicast with FEC and Trust Boundary",
      "enabled": true,
      "input_ids": ["mcast-in"],
      "output_ids": ["local-out"]
    }
  ]
}
```

### SRT bidirectional with 2022-7 redundancy

```json
{
  "version": 2,
  "server": {
    "listen_addr": "0.0.0.0",
    "listen_port": 8080
  },
  "inputs": [
    {
      "id": "srt-in",
      "name": "SRT Redundant Ingest",
      "type": "srt",
      "mode": "listener",
      "local_addr": "0.0.0.0:9000",
      "latency_ms": 500,
      "passphrase": "my-secure-passphrase-1234",
      "aes_key_len": 32,
      "redundancy": {
        "mode": "listener",
        "local_addr": "0.0.0.0:9001",
        "latency_ms": 500,
        "passphrase": "my-secure-passphrase-1234",
        "aes_key_len": 32
      }
    }
  ],
  "outputs": [
    {
      "type": "srt",
      "id": "srt-out",
      "name": "SRT Redundant Output",
      "mode": "caller",
      "local_addr": "0.0.0.0:0",
      "remote_addr": "203.0.113.10:9000",
      "latency_ms": 500,
      "passphrase": "output-passphrase-1234567",
      "aes_key_len": 32,
      "redundancy": {
        "mode": "caller",
        "local_addr": "0.0.0.0:0",
        "remote_addr": "203.0.113.11:9000",
        "latency_ms": 500,
        "passphrase": "output-passphrase-1234567",
        "aes_key_len": 32
      }
    }
  ],
  "flows": [
    {
      "id": "srt-redundant",
      "name": "SRT with Hitless Redundancy",
      "enabled": true,
      "input_ids": ["srt-in"],
      "output_ids": ["srt-out"]
    }
  ]
}
```

### Multi-output: RTP to SRT, RTMP, and HLS simultaneously

```json
{
  "version": 2,
  "server": {
    "listen_addr": "0.0.0.0",
    "listen_port": 8080
  },
  "inputs": [
    {
      "id": "fanout-in",
      "name": "Program Ingest",
      "type": "rtp",
      "bind_addr": "239.1.1.1:5000",
      "interface_addr": "192.168.1.100"
    }
  ],
  "outputs": [
    {
      "type": "rtp",
      "id": "local",
      "name": "Local Playout",
      "dest_addr": "192.168.1.50:5004"
    },
    {
      "type": "srt",
      "id": "remote-srt",
      "name": "Remote Site SRT",
      "mode": "caller",
      "local_addr": "0.0.0.0:0",
      "remote_addr": "203.0.113.10:9000",
      "latency_ms": 300
    },
    {
      "type": "rtmp",
      "id": "twitch",
      "name": "Twitch",
      "dest_url": "rtmp://live.twitch.tv/app",
      "stream_key": "live_xxxxxxxxxxxx"
    },
    {
      "type": "hls",
      "id": "youtube-hls",
      "name": "YouTube HLS",
      "ingest_url": "https://a.upload.youtube.com/http_upload_hls?cid=xxxx",
      "segment_duration_secs": 2.0
    }
  ],
  "flows": [
    {
      "id": "multi-output",
      "name": "Multi-Output Fan-Out",
      "enabled": true,
      "input_ids": ["fanout-in"],
      "output_ids": ["local", "remote-srt", "twitch", "youtube-hls"]
    }
  ]
}
```

### Full production config with TLS + auth + monitoring

```json
{
  "version": 2,
  "server": {
    "listen_addr": "0.0.0.0",
    "listen_port": 8443,
    "tls": {
      "cert_path": "/etc/bilbycast/cert.pem",
      "key_path": "/etc/bilbycast/key.pem"
    },
    "auth": {
      "enabled": true,
      "jwt_secret": "K7nXp2qR8vF3mBwYd0hL5jZ1tA6gCeHsN9uIoP4xWkQrJfMaVbDcEiGyTlUwSzO",
      "token_lifetime_secs": 3600,
      "public_metrics": true,
      "clients": [
        {
          "client_id": "ops-admin",
          "client_secret": "admin-secret-change-me",
          "role": "admin"
        },
        {
          "client_id": "grafana",
          "client_secret": "grafana-read-secret",
          "role": "monitor"
        }
      ]
    }
  },
  "monitor": {
    "listen_addr": "0.0.0.0",
    "listen_port": 9090
  },
  "inputs": [
    {
      "id": "program-in",
      "name": "Program Ingest",
      "type": "rtp",
      "bind_addr": "239.1.1.1:5000",
      "interface_addr": "10.0.0.100",
      "fec_decode": {
        "columns": 8,
        "rows": 8
      }
    }
  ],
  "outputs": [
    {
      "type": "rtp",
      "id": "local-playout",
      "name": "Local Playout",
      "dest_addr": "10.0.0.50:5004",
      "dscp": 46
    },
    {
      "type": "srt",
      "id": "remote-site",
      "name": "Remote Site",
      "mode": "caller",
      "local_addr": "0.0.0.0:0",
      "remote_addr": "203.0.113.10:9000",
      "latency_ms": 500,
      "passphrase": "secure-transport-key-1234",
      "aes_key_len": 32
    }
  ],
  "flows": [
    {
      "id": "main-feed",
      "name": "Main Program Feed",
      "enabled": true,
      "input_ids": ["program-in"],
      "output_ids": ["local-playout", "remote-site"]
    }
  ]
}
```

### IPv6 multicast configuration

```json
{
  "version": 2,
  "server": {
    "listen_addr": "0.0.0.0",
    "listen_port": 8080
  },
  "inputs": [
    {
      "id": "ipv6-in",
      "name": "IPv6 Multicast Ingest",
      "type": "rtp",
      "bind_addr": "[ff7e::1]:5000",
      "interface_addr": "::1"
    }
  ],
  "outputs": [
    {
      "type": "rtp",
      "id": "ipv6-out",
      "name": "IPv6 Output",
      "dest_addr": "[ff7e::2]:5004",
      "interface_addr": "::1"
    }
  ],
  "flows": [
    {
      "id": "ipv6-mcast",
      "name": "IPv6 Multicast Flow",
      "enabled": true,
      "input_ids": ["ipv6-in"],
      "output_ids": ["ipv6-out"]
    }
  ]
}
```

## SMPTE ST 2110

bilbycast-edge supports SMPTE **ST 2110-20** (single-stream uncompressed
video, RFC 4175) and **ST 2110-23** (one video essence partitioned across
multiple -20 sub-streams) as both input and output, plus **ST 2110-30**
(linear PCM L16/L24), **ST 2110-31** (AES3 transparent for Dolby E and
similar), and **ST 2110-40** (RFC 8331 ancillary data including SCTE-104,
SMPTE 12M timecode, and CEA-608/708 captions). ST 2110-22 (JPEG XS
compressed video) is not yet implemented.

PTP integration is best-effort and reads from an external `ptp4l` daemon's
management Unix socket — no PTP daemon ships in the edge. SMPTE 2022-7
Red/Blue dual-network operation is opt-in via the `redundancy` block on
each ST 2110 input/output.

### Flow-level fields

Both fields are optional and backward-compatible — existing configs
deserialize unchanged.

| Field | Type | Purpose |
|-------|------|---------|
| `clock_domain` | u8 | IEEE 1588 PTP domain (0–127). Setting this on a flow makes the edge spawn a PTP state reporter and surface lock state through `FlowStats.ptp_state`. |
| `flow_group_id` | string | Logical bundle id; multiple essence flows on a single edge can share a group so the manager treats them as one unit. |

### ST 2110-30 / -31 audio input

```json
{
  "inputs": [
    {
      "id": "studio-a-stereo-in",
      "name": "Studio A — stereo",
      "type": "st2110_30",
      "bind_addr": "239.0.0.10:5000",
      "interface_addr": "10.0.0.5",
      "sample_rate": 48000,
      "bit_depth": 24,
      "channels": 2,
      "packet_time_us": 1000,
      "payload_type": 97,
      "redundancy": {
        "addr": "239.1.0.10:5000",
        "interface_addr": "10.1.0.5"
      }
    }
  ],
  "flows": [
    {
      "id": "studio-a-stereo",
      "name": "Studio A — stereo",
      "enabled": true,
      "clock_domain": 0,
      "input_ids": ["studio-a-stereo-in"],
      "output_ids": []
    }
  ]
}
```

`type: "st2110_31"` uses an identical struct — only the depacketizer
label changes. AES3 transparency preserves user bits, channel status,
validity, and parity bits.

### ST 2110-30 / -31 audio output

```json
{
  "type": "st2110_30",
  "id": "monitor-out",
  "name": "Loopback to monitor",
  "dest_addr": "239.2.0.10:5000",
  "dscp": 46,
  "sample_rate": 48000,
  "bit_depth": 24,
  "channels": 2,
  "packet_time_us": 1000,
  "payload_type": 97,
  "redundancy": {
    "addr": "239.3.0.10:5000",
    "interface_addr": "10.1.0.5"
  }
}
```

### ST 2110-40 ancillary input/output

```json
{
  "inputs": [
    {
      "id": "anc-in",
      "name": "ANC ingest",
      "type": "st2110_40",
      "bind_addr": "239.0.0.20:5000",
      "payload_type": 100
    }
  ],
  "outputs": [
    {
      "type": "st2110_40",
      "id": "anc-out",
      "name": "ANC loopback",
      "dest_addr": "239.2.0.20:5000",
      "dscp": 46,
      "payload_type": 100
    }
  ],
  "flows": [
    {
      "id": "anc-flow",
      "name": "ANC (timecode + SCTE-104)",
      "enabled": true,
      "clock_domain": 0,
      "input_ids": ["anc-in"],
      "output_ids": ["anc-out"]
    }
  ]
}
```

### ST 2110-20 uncompressed video input/output

Uncompressed 4:2:2 video over RFC 4175. On **input**, RFC 4175 is
depacketized, the raw YUV is fed into an in-process H.264/HEVC encoder
(the mandatory `video_encode` block), and the result is muxed to MPEG-TS
on the flow's broadcast channel. On **output**, the flow's H.264/HEVC is
decoded, converted to planar 4:2:2 at the configured bit depth, and RFC
4175 packetized onto the wire.

```json
{
  "inputs": [
    {
      "id": "studio-a-video-in",
      "name": "Studio A — video",
      "type": "st2110_20",
      "bind_addr": "239.0.0.30:5000",
      "interface_addr": "10.0.0.5",
      "width": 1920,
      "height": 1080,
      "frame_rate_num": 30000,
      "frame_rate_den": 1001,
      "pixel_format": "yuv422_10bit",
      "payload_type": 96,
      "video_encode": { "codec": "x264", "bitrate_kbps": 20000, "preset": "fast" }
    }
  ],
  "outputs": [
    {
      "type": "st2110_20",
      "id": "video-out",
      "name": "Video egress",
      "dest_addr": "239.2.0.30:5000",
      "dscp": 46,
      "width": 1920,
      "height": 1080,
      "frame_rate_num": 30000,
      "frame_rate_den": 1001,
      "pixel_format": "yuv422_10bit",
      "payload_type": 96
    }
  ],
  "flows": [
    {
      "id": "studio-a-video",
      "name": "Studio A — video",
      "enabled": true,
      "clock_domain": 0,
      "input_ids": ["studio-a-video-in"],
      "output_ids": ["video-out"]
    }
  ]
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `bind_addr` / `dest_addr` | string | Yes | Multicast (or unicast) socket address for the essence. |
| `width` / `height` | integer | Yes | Active raster dimensions. |
| `frame_rate_num` / `frame_rate_den` | integer | Yes | Frame-rate fraction (e.g. `30000` / `1001` for 29.97 fps, `60` / `1` for 60 fps). |
| `pixel_format` | string | Yes | Wire pgroup format. Only `"yuv422_8bit"` and `"yuv422_10bit"` are accepted. |
| `payload_type` | integer | No (`96`) | Dynamic RTP payload type, `96`–`127`. |
| `source_addr` | string | No | SSM (S,G) source filter for the input's primary leg. See [Multicast reception](#multicast-reception-ssm-asm-and-socket-binding). |
| `video_encode` | object | Yes (input only) | Mandatory H.264/HEVC encoder block for the ingress encode stage. A `video-encoder-*` backend must be compiled in. Backend / chroma / bit-depth support: [Codec matrix](/edge/codec-matrix/). |
| `redundancy` | object | No | SMPTE 2022-7 Red/Blue dual-network operation. Each leg carries its own `source_addr`, so Red and Blue plants with different source IPs filter independently. |
| `wire_pacing` | object | No (output only) | **Deprecated and ignored at runtime** — pacing is automatic via the wire emitter. Retained so stored configs round-trip; the edge warns when it is set. See [Wire pacing](/edge/wire-pacing/). |

### ST 2110-23 partitioned video input/output

A single video essence carried across N ST 2110-20 sub-streams. Same
encode/decode path as -20; the `sub_streams` array replaces the single
`bind_addr` / `dest_addr`, and `partition_mode` describes how the frame
is split across them.

```json
{
  "type": "st2110_23",
  "id": "uhd-video",
  "name": "UHD 2SI",
  "sub_streams": [
    { "dest_addr": "239.4.0.1:5000" },
    { "dest_addr": "239.4.0.2:5000" },
    { "dest_addr": "239.4.0.3:5000" },
    { "dest_addr": "239.4.0.4:5000" }
  ],
  "partition_mode": "two_sample_interleave",
  "width": 3840,
  "height": 2160,
  "frame_rate_num": 60,
  "frame_rate_den": 1,
  "pixel_format": "yuv422_10bit"
}
```

`sub_streams` takes **2–16 entries**. On an input each is `{ bind_addr, interface_addr?, source_addr?, redundancy?, payload_type? }`; on an output each is `{ dest_addr, bind_addr?, interface_addr?, redundancy?, payload_type?, ssrc? }`. Every entry validates on its own — address, SSM source, RTP payload type (`96`–`127`) and its own 2022-7 Red/Blue block — so one sub-stream can sit on a different NIC or a different source from its siblings. The raster, frame-rate fraction, `pixel_format`, `clock_domain` and (on an input) the mandatory `video_encode` are parent-level and cover the whole essence. `wire_pacing` is accepted on the -23 **output** too, and is likewise deprecated and ignored.

### Validation limits

| Field | Allowed values |
|-------|----------------|
| `sample_rate` | `48000`, `96000` |
| `bit_depth` | `16`, `24` |
| `channels` | `1`, `2`, `4`, `8`, `16` |
| `packet_time_us` | `125` (AM), `1000` (PM) |
| `payload_type` | `96`–`127` |
| `clock_domain` | `0`–`127` |
| `dscp` | `0`–`63` (default `46` / EF) |

Combining `allowed_sources` with `redundancy` is rejected by validation —
the merger path doesn't expose per-packet `src` and the dual-leg path
won't silently bypass the source filter.

### Audio gateway extensions

Every audio output (`st2110_30`, `st2110_31`, `rtp_audio`) accepts an optional `transcode` block for sample-rate / bit-depth / channel-routing conversion via the `rubato` SRC. IS-08 channel maps hot-reload without a flow restart. Full field reference, presets, and worked examples live in [Audio Gateway](/edge/audio-gateway/).

The `rtp_audio` input/output type is wire-identical to ST 2110-30 (same RFC 3551 RTP + L16/L24 PCM payload) with relaxed constraints — sample rates 32 / 44.1 / 48 / 88.2 / 96 kHz, **no PTP requirement**, no `clock_domain`. Use it for WAN contribution, talkback, and ffmpeg/OBS interop.

`srt`, `udp`, and `rtp_audio` outputs accept `transport_mode: "audio_302m"` to ship 48 kHz LPCM as SMPTE 302M-in-MPEG-TS. Mutually exclusive with `packet_filter` (SRT), `program_number`, and SRT `redundancy`.

**Phase A compressed-audio ingress:** when a flow input carries AAC in MPEG-TS (RTMP / RTSP / SRT / UDP / RTP), the in-process `engine::audio_decode::AacDecoder` turns it into PCM so ST 2110-30/-31, `rtp_audio`, and the SMPTE 302M outputs can consume it without ffmpeg. Default FDK AAC backend supports AAC-LC, HE-AAC v1/v2, and multichannel up to 7.1; the symphonia fallback, built with the opt-in `aac-symphonia` feature in place of `fdk-aac`, supports AAC-LC mono/stereo only.

**Phase B `audio_encode` block on RTMP / HLS / WebRTC outputs:**

```json
{
  "type": "rtmp",
  "id": "yt-rtmp",
  "dest_url": "rtmps://a.rtmps.youtube.com/live2",
  "stream_key": "...",
  "audio_encode": {
    "codec": "aac_lc",
    "bitrate_kbps": 96
  }
}
```

| Field | Allowed values |
|---|---|
| `audio_encode.codec` (RTMP) | `aac_lc`, `he_aac_v1`, `he_aac_v2` |
| `audio_encode.codec` (HLS)  | `aac_lc`, `he_aac_v1`, `he_aac_v2`, `mp2`, `ac3` |
| `audio_encode.codec` (WebRTC) | `opus` |
| `audio_encode.bitrate_kbps` | `16`..=`512` |
| `audio_encode.sample_rate` | `8000`, `16000`, `22050`, `24000`, `32000`, `44100`, `48000` |
| `audio_encode.channels` | `1`–`8` for `aac_lc`; `1`–`6` for `ac3`; `1`–`2` for `mp2` / `he_aac_v1`; exactly `2` for `he_aac_v2` (Parametric Stereo — libfdk_aac hard-rejects mono) |
| `audio_encode.source_audio_pid` | `0x0010`–`0x1FFE` — pin which audio ES of a multi-track program is used. Unset, RTMP and WebRTC take the program's first audio stream they can publish and HLS the last one it can decode; a pin they cannot use falls back to that with the Warning `audio_source_pid_not_found`. See [Audio Gateway](/edge/audio-gateway/#other-audio_encode-fields) |
| `audio_encode.silent_fallback` | boolean, default `false` — inject a continuous silent PCM track when the source carries no audio PID, or stops delivering audio mid-stream |
| `audio_encode.opus_vbr_mode` | `"vbr"` or `"cbr"` |
| `audio_encode.opus_fec` | boolean |
| `audio_encode.opus_dtx` | boolean |
| `audio_encode.opus_frame_duration_ms` | `5`, `10`, `20`, `40` or `60` |
| `audio_encode` on WebRTC + `video_only=true` | rejected (audio MID required in SDP) |

Any `opus_*` field on a non-Opus codec is **rejected at config load** rather than ignored, so a misplaced knob shows up as an error instead of silently running Opus defaults.

Encoding runs **in-process on any default build** — the AAC family (`aac_lc` / `he_aac_v1` / `he_aac_v2`) through the `fdk-aac` feature, and Opus / MP2 / AC-3 through `media-codecs` (libavcodec + libopus). No ffmpeg binary is required. The ffmpeg subprocess survives only as the fall-through when those default features are compiled out.

### Flow groups (essence bundles)

A flow group binds multiple per-essence flows into a single logical unit
sharing a PTP `clock_domain`. The schema lives at the top level of the
config:

```json
{
  "version": 2,
  "flow_groups": [
    {
      "id": "studio-a-program",
      "name": "Studio A program",
      "clock_domain": 0,
      "flow_ids": ["studio-a-stereo", "anc-flow"]
    }
  ]
}
```
