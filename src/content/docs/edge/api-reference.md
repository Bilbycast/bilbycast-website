---
title: API Reference
description: Complete REST API reference for bilbycast-edge.
sidebar:
  order: 4
---

Complete REST API reference for bilbycast-edge. The API server binds the addresses configured in `server.listen_addrs` (dual-stack, precedence over the legacy single `server.listen_addr`) on port `server.listen_port` (default `8080`). New installs bind **loopback only** — `127.0.0.1` and `[::1]` — so the API is not reachable off-box out of the box. LAN exposure requires launching with `--bind-addrs 0.0.0.0,[::]` (or setting `server.listen_addrs` accordingly) **and** enabling authentication.

**Inputs, outputs, and flows are independent first-class entities.** Inputs and outputs are top-level, individually CRUDable resources; a flow references them by ID via its `input_ids` and `output_ids` arrays rather than embedding their definitions. Internally the edge resolves those IDs into a `ResolvedFlow` (dereferencing every input/output) before the engine runs the flow.

All successful responses use a standard envelope:

```json
{
  "success": true,
  "data": { ... }
}
```

All error responses use the same envelope without `data`:

```json
{
  "success": false,
  "error": "Human-readable error message"
}
```

---

## Table of Contents

- [Health](#health)
- [Setup Wizard](#setup-wizard)
- [Authentication](#authentication)
- [Inputs](#inputs)
- [Flows](#flows)
- [Flow Actions](#flow-actions)
- [Outputs](#outputs)
- [PTP](#ptp)
- [Statistics](#statistics)
- [Configuration](#configuration)
- [Tunnels](#tunnels)
- [Prometheus Metrics](#prometheus-metrics)
- [WebSocket](#websocket)
- [Error Codes](#error-codes)

---

## Health

### GET /health

Lightweight health check suitable for load balancers, orchestrators, and monitoring probes. This endpoint is always public (no authentication required).

**Response:**

```json
{
  "status": "ok",
  "version": "0.1.0",
  "uptime_secs": 3661,
  "active_flows": 2,
  "total_flows": 3,
  "manager": {
    "enabled": true,
    "connected": true,
    "reconnecting": false
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `status` | string | Always `"ok"` when the server is responsive. It reflects the edge's **own** health — it is deliberately not flipped to an error state when the manager link is down |
| `version` | string | Application version from Cargo.toml |
| `uptime_secs` | integer | Seconds since the application started |
| `active_flows` | integer | Number of flows currently running |
| `total_flows` | integer | Total flows defined in configuration |
| `manager` | object | Device-local view of the manager link, so an operator standing at the box can see a lost link without reading logs |

The `manager` sub-object:

| Field | Type | Description |
|-------|------|-------------|
| `enabled` | boolean | Whether a manager client is configured on this node at all. `false` means "not managed", not "disconnected" |
| `connected` | boolean | Whether an authenticated WebSocket session to the manager is currently live |
| `reconnecting` | boolean | `true` when a manager is enabled but the link is down — the client loop is always retrying in that state |
| `disconnected_secs` | integer | Seconds since the link went down. **Omitted** while connected, and also before the first successful connection (boot — render that as "connecting") |

**curl example:**

```bash
curl http://localhost:8080/health
```

---

## Setup Wizard

Browser-based initial provisioning for edge nodes deployed on COTS hardware. All setup endpoints are public (no authentication required). Access is controlled by the `setup_enabled` config flag (default: `true`).

### GET /setup

Serves the setup wizard HTML page. Returns the wizard form when `setup_enabled` is true, or a "Setup Disabled" page when false.

### GET /setup/status

Returns the current setup-relevant configuration as JSON for pre-filling the form. The `registration_token` is always `null` in responses — secrets are never exposed via this endpoint.

**Response:**

```json
{
  "listen_addr": "0.0.0.0",
  "listen_port": 8080,
  "manager_url": null,
  "accept_self_signed_cert": false,
  "registration_token": null,
  "device_name": null,
  "setup_enabled": true
}
```

### POST /setup

Validates and saves setup configuration. Returns 403 if `setup_enabled` is false.

**Request body:**

```json
{
  "listen_addr": "0.0.0.0",
  "listen_port": 8080,
  "manager_url": "wss://manager.example.com:8443/ws/node",
  "accept_self_signed_cert": false,
  "registration_token": "token-from-manager",
  "device_name": "Studio-A Encoder"
}
```

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `listen_addr` | `string` | No | API server bind address |
| `listen_port` | `u16` | No | 1-65535 |
| `manager_url` | `string` | Yes | Must start with `wss://`, max 2048 chars |
| `accept_self_signed_cert` | `bool` | No | Default: false |
| `registration_token` | `string` | No | Max 4096 chars |
| `device_name` | `string` | No | Max 256 chars |

**Success response (200):**

```json
{
  "success": true,
  "message": "Configuration saved. Restart the bilbycast-edge service to apply the new settings."
}
```

**Error response (400/403):**

```json
{
  "success": false,
  "error": "Manager URL must start with wss:// (TLS required)"
}
```

---

## Authentication

### POST /oauth/token

OAuth 2.0 Client Credentials token endpoint. Always public (no Bearer token required). Returns a signed JWT that must be included as a Bearer token in subsequent requests to protected endpoints.

Accepts both `application/x-www-form-urlencoded` and `application/json` request bodies.

**Request body (JSON):**

```json
{
  "grant_type": "client_credentials",
  "client_id": "admin-client",
  "client_secret": "super-secret-admin-password-here"
}
```

**Request body (form-urlencoded):**

```
grant_type=client_credentials&client_id=admin-client&client_secret=super-secret-admin-password-here
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `grant_type` | string | Yes | Must be `"client_credentials"` |
| `client_id` | string | Yes | Registered client identifier |
| `client_secret` | string | Yes | Client secret |

**Success response (200):**

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJhZG1pbi1jbGllbnQiLCJyb2xlIjoiYWRtaW4iLCJpYXQiOjE3MDk4MjAwMDAsImV4cCI6MTcwOTgyMzYwMCwiaXNzIjoiYmlsYnljYXN0LWVkZ2UifQ.signature",
  "token_type": "bearer",
  "expires_in": 3600,
  "role": "admin"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `access_token` | string | Signed HS256 JWT token |
| `token_type` | string | Always `"bearer"` |
| `expires_in` | integer | Token lifetime in seconds |
| `role` | string | Role granted: `"admin"` or `"monitor"` |

**Error responses:**

| Status | Condition |
|--------|-----------|
| 400 | Auth not enabled, unsupported grant_type, invalid credentials, unparseable body |

**curl examples:**

```bash
# JSON body
curl -X POST http://localhost:8080/oauth/token \
  -H "Content-Type: application/json" \
  -d '{"grant_type":"client_credentials","client_id":"admin-client","client_secret":"super-secret-admin-password-here"}'

# Form-urlencoded body
curl -X POST http://localhost:8080/oauth/token \
  -d "grant_type=client_credentials&client_id=admin-client&client_secret=super-secret-admin-password-here"
```

**JWT Claims structure:**

The returned JWT contains these claims:

| Claim | Type | Description |
|-------|------|-------------|
| `sub` | string | The `client_id` |
| `role` | string | `"admin"` or `"monitor"` |
| `iat` | integer | Issued-at timestamp (Unix epoch seconds) |
| `exp` | integer | Expiration timestamp (Unix epoch seconds) |
| `iss` | string | Always `"bilbycast-edge"` |

---

## Inputs

Inputs are top-level, first-class entities, independent of any flow. A flow references inputs by ID via its `input_ids` array; the same input can be referenced by more than one flow. Create/read/update/delete them here, then wire them into flows.

The request/response body is an `InputDefinition` whose `type` field selects the variant. `type` is a free-form string: `rtp`, `udp`, `rtp_audio`, `srt`, `rist`, `rtmp`, `rtsp`, `webrtc`, `whep`, `bonded`, `media_player`, `test_pattern`, `replay`, `st2110_20`, `st2110_23`, `st2110_30`, `st2110_31`, `st2110_40` (plus `mosaic` under the `multiviewer` feature, which every published release artefact carries — see [Multiviewer](/edge/multiviewer/) — `mxl_video` / `mxl_audio` / `mxl_anc` under the `mxl` feature, and `sdi` under `sdi-decklink`). See the [Configuration Guide](/edge/configuration/) for per-type fields.

### GET /api/v1/inputs

List all configured inputs.

**Auth:** Requires valid JWT (any role).

### POST /api/v1/inputs

Create a new input. The definition is validated and persisted.

**Auth:** Requires `admin` role.

**Request body:**

```json
{
  "type": "rtp",
  "id": "rtp-in-1",
  "name": "Main RTP Input",
  "bind_addr": "239.1.1.1:5000",
  "interface_addr": "192.168.1.100",
  "fec_decode": { "columns": 8, "rows": 8 }
}
```

**Error responses:**

| Status | Condition |
|--------|-----------|
| 400 | Validation failure (invalid addresses, empty ID/name, bad FEC params), or an input that a seq-aware Hitless slot already names as a leg (a flow can be created naming a leg not yet defined) but that would reach the PID bus without the upstream sequence number that slot merges on (`hitless_seq_aware_leg_unsequenced`, as on an update). Up to and including v0.116.0 such an input was created, and only the merger's run-time fallback to primary preference caught it |
| 409 | An input with the same ID already exists |
| 500 | Failed to persist config to disk |

### GET /api/v1/inputs/{input_id}

Retrieve a single input definition.

**Auth:** Requires valid JWT (any role). Returns 404 if not found.

### PUT /api/v1/inputs/{input_id}

Replace an input definition. Flows referencing this input pick up the change on their next (re)start; hot-swappable changes are applied surgically without stopping running outputs where possible.

**Auth:** Requires `admin` role.

### DELETE /api/v1/inputs/{input_id}

Delete an input. Fails if the input is still referenced by a flow.

**Auth:** Requires `admin` role.

**Error responses:**

| Status | Condition |
|--------|-----------|
| 404 | Input not found |
| 409 | Input is still referenced by one or more flows |
| 500 | Failed to persist config to disk |

---

## Flows

### GET /api/v1/flows

List all configured flows. Returns a summary for each flow without full input/output details.

**Auth:** Requires valid JWT (any role: admin or monitor).

**Response (200):**

```json
{
  "success": true,
  "data": {
    "flows": [
      {
        "id": "main-feed",
        "name": "Main Program Feed",
        "enabled": true,
        "input_type": "rtp",
        "output_count": 3
      },
      {
        "id": "backup-srt",
        "name": "SRT Backup Path",
        "enabled": true,
        "input_type": "srt",
        "output_count": 1
      }
    ]
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `flows[].id` | string | Unique flow identifier |
| `flows[].name` | string | Human-readable display name |
| `flows[].enabled` | boolean | Whether the flow is enabled in config |
| `flows[].input_type` | string | Type of the flow's first referenced input. A free-form string — one of `rtp`, `udp`, `rtp_audio`, `srt`, `rist`, `rtmp`, `rtsp`, `webrtc`, `whep`, `bonded`, `media_player`, `test_pattern`, `replay`, `st2110_20`, `st2110_23`, `st2110_30`, `st2110_31`, `st2110_40` (plus `mosaic` under the `multiviewer` feature, `mxl_video` / `mxl_audio` / `mxl_anc` under the `mxl` feature, and `sdi` under `sdi-decklink`). |
| `flows[].output_count` | integer | Number of outputs referenced by the flow |

**curl example:**

```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/v1/flows
```

---

### GET /api/v1/flows/{flow_id}

Retrieve the full configuration of a single flow. A flow references its input(s) and output(s) by ID — the returned object carries `input_ids` and `output_ids`, not embedded definitions. Fetch the referenced entities from `GET /api/v1/inputs/{id}` and `GET /api/v1/outputs/{id}`.

**Auth:** Requires valid JWT (any role).

**Path parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `flow_id` | string | Unique identifier of the flow |

**Response (200):**

```json
{
  "success": true,
  "data": {
    "id": "main-feed",
    "name": "Main Program Feed",
    "enabled": true,
    "input_ids": ["rtp-in-1"],
    "output_ids": ["rtp-out-1", "srt-out-1"]
  }
}
```

`input_ids` is normally a single-element array; it carries multiple IDs for redundancy (SMPTE 2022-7 hitless) and switcher flows. `output_ids` lists every output the flow fans out to. The engine dereferences these into a `ResolvedFlow` (pulling each `InputDefinition` / `OutputConfig` from the top-level entity tables) before starting the flow.

**Error responses:**

| Status | Condition |
|--------|-----------|
| 404 | Flow not found |

**curl example:**

```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/v1/flows/main-feed
```

---

### POST /api/v1/flows

Create a new flow. The flow is validated, persisted to the config file, and (if `enabled: true`) started immediately. The `input_ids` and `output_ids` must reference inputs/outputs that already exist as top-level entities — create them first via `POST /api/v1/inputs` and `POST /api/v1/outputs`.

An enabled flow naming an input that another enabled or running flow already holds is refused 400 (`input '…' is already assigned to another flow ('…')`), on this route and on `PUT /api/v1/flows/{flow_id}`, before anything starts or is saved. A flow that runs while saved disabled (one that `POST /api/v1/flows/{flow_id}/start` or the WS `create_flow` started) holds its inputs too. Up to and including v0.116.0 both routes saved such a flow, and the next load refused the whole config.

**Auth:** Requires `admin` role.

**Request body:**

```json
{
  "id": "new-flow",
  "name": "New Feed",
  "enabled": true,
  "input_ids": ["rtp-in-1"],
  "output_ids": ["out-1"]
}
```

**Response (200):**

Returns the created flow configuration in the standard envelope.

**Error responses:**

| Status | Condition |
|--------|-----------|
| 400 | Validation failure (invalid addresses, empty ID/name, bad FEC params), an input another enabled or running flow already holds, or an `assembly` past what one TS packet of PAT or PMT holds — 42 programs, 33 streams a program — with `pid_bus_psi_too_large` in the message; after v0.119.0 also a Hitless slot with an `essence` leg (`pid_bus_hitless_leg_not_pid`), a Switch slot with two legs on one input (`pid_bus_switch_legs_share_input`) and a `pcr_source` only a Hitless slot's leg reads (`pid_bus_pcr_source_unresolved`), each with its code in the message ([Validation rules](/edge/flow-assembly/#validation-rules)) |
| 409 | A flow with the same ID already exists |
| 500 | Failed to persist config to disk |

**curl example:**

```bash
curl -X POST http://localhost:8080/api/v1/flows \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "new-flow",
    "name": "New Feed",
    "enabled": true,
    "input_ids": ["rtp-in-1"],
    "output_ids": ["out-1"]
  }'
```

---

### PUT /api/v1/flows/{flow_id}

Replace an existing flow's configuration. The flow ID in the path takes precedence over the `id` field in the body. If the flow is running, it is stopped, updated, and restarted (if enabled).

**Auth:** Requires `admin` role.

**Path parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `flow_id` | string | Unique identifier of the flow to update |

**Request body:**

Full `FlowConfig` JSON (same structure as POST /api/v1/flows).

**Response (200):**

Returns the updated flow configuration.

**Error responses:**

| Status | Condition |
|--------|-----------|
| 400 | Validation failure, or an `assembly` past 42 programs or 33 streams a program that the update brings or changes (`pid_bus_psi_too_large` in the message); after v0.119.0 also a Hitless slot with an `essence` leg (`pid_bus_hitless_leg_not_pid`), a Switch slot with two legs on one input (`pid_bus_switch_legs_share_input`) and a `pcr_source` only a Hitless slot's leg reads (`pid_bus_pcr_source_unresolved`), each with its code in the message ([Validation rules](/edge/flow-assembly/#validation-rules)). One the flow already holds, left as it is, is taken, so such a flow can be renamed or disabled without being fixed first; it is refused at its start, save a Switch slot with two legs on one input, which starts and sends the first. A Switch slot the flow holds with the same legs is not refused when another part of the plan changes |
| 404 | Flow not found |
| 500 | Failed to persist config to disk |

**curl example:**

```bash
curl -X PUT http://localhost:8080/api/v1/flows/main-feed \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "main-feed",
    "name": "Main Feed (Updated)",
    "enabled": true,
    "input_ids": ["rtp-in-1"],
    "output_ids": ["out-1"]
  }'
```

---

### DELETE /api/v1/flows/{flow_id}

Delete a flow. Stops the flow if running, removes it from configuration, and persists the change.

**Auth:** Requires `admin` role.

**Path parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `flow_id` | string | Unique identifier of the flow to delete |

**Response (200):**

```json
{
  "success": true,
  "data": null
}
```

**Error responses:**

| Status | Condition |
|--------|-----------|
| 404 | Flow not found |
| 500 | Failed to persist config to disk |

**curl example:**

```bash
curl -X DELETE http://localhost:8080/api/v1/flows/old-flow \
  -H "Authorization: Bearer $TOKEN"
```

---

## Flow Actions

### POST /api/v1/flows/{flow_id}/start

Start a stopped flow. Reads the flow configuration and starts it in the engine, whatever its `enabled` says (the flow stays saved as it was). It is judged as running, so it is refused 400 while another enabled or running flow holds one of its inputs. Up to and including v0.116.0 nothing was checked, and a second runtime of an input another flow ran could start — two SRT callers to one peer, say.

**Auth:** Requires `admin` role.

**Path parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `flow_id` | string | Unique identifier of the flow to start |

**Response (200):**

```json
{
  "success": true,
  "data": null
}
```

**Error responses:**

| Status | Condition |
|--------|-----------|
| 400 | Another enabled or running flow holds one of its inputs |
| 404 | Flow not found in configuration |
| 409 | Flow is already running |
| 500 | Engine failed to start the flow |

**curl example:**

```bash
curl -X POST http://localhost:8080/api/v1/flows/main-feed/start \
  -H "Authorization: Bearer $TOKEN"
```

---

### POST /api/v1/flows/{flow_id}/stop

Stop a running flow. The flow configuration is preserved; only the runtime instance is torn down. The flow can be restarted later.

**Auth:** Requires `admin` role.

**Path parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `flow_id` | string | Unique identifier of the flow to stop |

**Response (200):**

```json
{
  "success": true,
  "data": null
}
```

**Error responses:**

| Status | Condition |
|--------|-----------|
| 404 | Flow not found in configuration |
| 409 | Flow is not currently running |
| 500 | Engine failed to stop the flow |

**curl example:**

```bash
curl -X POST http://localhost:8080/api/v1/flows/main-feed/stop \
  -H "Authorization: Bearer $TOKEN"
```

---

### POST /api/v1/flows/{flow_id}/restart

Restart a flow (stop + start). Destroys the running instance (if any) and creates a fresh one from the configuration as it stands once the old instance has gone, so a PID-bus plan swap saved while the restart runs is either the plan the flow restarts on or refused (`pid_bus_assembly_swap_superseded`), never saved beside a flow running another plan. A flow missing from the configuration answers 404 and one that does not resolve 400, both before anything stops. Up to and including v0.116.0 the configuration was read before the stop. Useful for picking up config changes or recovering from transient errors.

**Auth:** Requires `admin` role.

**Path parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `flow_id` | string | Unique identifier of the flow to restart |

**Response (200):**

```json
{
  "success": true,
  "data": null
}
```

**Error responses:**

| Status | Condition |
|--------|-----------|
| 400 | The flow does not resolve (checked before anything stops) |
| 404 | Flow not found in configuration |
| 500 | Engine failed to create the new flow instance |

**curl example:**

```bash
curl -X POST http://localhost:8080/api/v1/flows/main-feed/restart \
  -H "Authorization: Bearer $TOKEN"
```

---

### POST /api/v1/flows/{flow_id}/activate-input

Switch the live input of a multi-input flow (switcher / redundancy). Selects which of the flow's `input_ids` is on-air without restarting the flow.

**Auth:** Requires `admin` role.

**Request body:**

```json
{
  "input_id": "backup-srt-in"
}
```

A flow that is not running is not refused: the input's `active` flag is saved and takes effect at the flow's next start. On a running flow, an edge after v0.119.0 makes the switch first and saves the flags only once it is made, so a Take the flow refuses leaves them as they were; up to v0.119.0 the flags were saved before the switch.

**Error responses:**

| Status | Condition |
|--------|-----------|
| 400 | The named input is not one of the flow's `input_ids`, or the config with the flags moved fails validation |
| 404 | Flow not found |
| 409 | After v0.119.0: the Take is refused because a Switch slot's leg on the input carries another codec than the slot's PMT names; nothing switched. The `error` text ends `(pid_bus_take_stream_type_mismatch)`. See [Flow Assembly — A Take of another codec is refused](/edge/flow-assembly/#a-take-of-another-codec-is-refused) |
| 500 | The running flow did not make the switch — after v0.119.0 an assembled flow's assembler that did not answer the Take within 3 s, the text ending `(pid_bus_assembler_unresponsive)` — or the config could not be saved |

---

### PUT /api/v1/flows/{flow_id}/assembly

Hot-swap the PID-bus assembly plan of an assembled (PID-bus / MPTS) flow in place, without tearing the flow down. Used to re-program the ES-to-program mapping of a running assembled flow.

**Auth:** Requires `admin` role.

**Request body:** A flow-assembly plan object (see the [Configuration Guide](/edge/configuration/)).

**Error responses:**

| Status | Condition |
|--------|-----------|
| 400 | Assembly plan validation failure. An assembly past 42 programs or 33 streams a program (the PAT and each PMT go out in one TS packet) carries `pid_bus_psi_too_large` in the message and is refused before the running plan is touched; after v0.119.0 also a Hitless slot with an `essence` leg (`pid_bus_hitless_leg_not_pid`), a Switch slot with two legs on one input (`pid_bus_switch_legs_share_input`) and a `pcr_source` only a Hitless slot's leg reads (`pid_bus_pcr_source_unresolved`), each with its code in the message ([Validation rules](/edge/flow-assembly/#validation-rules)). A Switch slot the flow's saved plan holds with the same legs in the same order on the same program and `out_pid` is not refused |
| 404 | Flow not found |
| 409 | Flow is not an assembled flow |

---

## Outputs

Like inputs, outputs are top-level, first-class entities; a flow references them by ID via its `output_ids` array. The body is an `OutputConfig` whose `type` field selects the variant — a free-form string: `udp`, `rtp`, `rtp_audio`, `srt`, `rist`, `rtmp`, `webrtc`, `hls`, `cmaf`, `bonded`, `display`, `st2110_20`, `st2110_23`, `st2110_30`, `st2110_31`, `st2110_40` (plus `mxl_video` / `mxl_audio` / `mxl_anc` under the `mxl` feature, and `sdi` under `sdi-decklink`). See the [Configuration Guide](/edge/configuration/) for per-type fields.

Two types an operator often looks for are not on that list. **WHIP is not an output type** — to push to a WHIP endpoint use `type: "webrtc"` with `mode: "whip_client"` and a `whip_url` (`mode: "whep_server"` is the other half of that variant). **RTSP is ingress-only** and has no output form at all. Both are rejected at deserialization, since `type` selects an enum variant.

### GET /api/v1/outputs

List all configured outputs.

**Auth:** Requires valid JWT (any role).

### POST /api/v1/outputs

Create a new top-level output. Validated and persisted.

**Auth:** Requires `admin` role.

**Error responses:**

| Status | Condition |
|--------|-----------|
| 400 | Output validation failure |
| 409 | An output with the same ID already exists |
| 500 | Failed to persist config to disk |

### GET /api/v1/outputs/{output_id}

Retrieve a single output definition. Returns 404 if not found.

**Auth:** Requires valid JWT (any role).

### PUT /api/v1/outputs/{output_id}

Replace an output definition. The stored `active` flag stands whatever the body says: an edit to a passive output only persists, and it starts on the edited definition when it is switched on. After v0.117.0.

**Auth:** Requires `admin` role.

### DELETE /api/v1/outputs/{output_id}

Delete an output. Fails if the output is still referenced by a flow.

**Auth:** Requires `admin` role.

**Error responses:**

| Status | Condition |
|--------|-----------|
| 404 | Output not found |
| 409 | Output is still referenced by one or more flows |
| 500 | Failed to persist config to disk |

### POST /api/v1/outputs/{output_id}/active

Toggle an output on or off at runtime without removing it from the flow. A disabled output stops emitting but stays configured. After v0.117.0 this and the manager's `activate_output` are the only routes that change `active` on an output that exists.

A socket failure is not reported here: an output opens its socket on its own task, after the answer, so a port held by another process answers success with nothing sending. Pressing on again retries the start.

**Auth:** Requires `admin` role.

**Request body:**

```json
{
  "active": false
}
```

**Error responses:**

| Status | Condition |
|--------|-----------|
| 404 | Output not found |
| 500 | The engine refused the start (`output_activate_failed`): this build does not carry the output type, or an MXL host's libmxl probe failed. The flag stays as it was. After v0.117.0 |

---

### POST /api/v1/flows/{flow_id}/outputs

Add a new output to an existing flow. The output is validated, appended to the flow's output list, and persisted. If the flow is currently running, the output is hot-added without stopping the flow.

**Auth:** Requires `admin` role.

**Path parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `flow_id` | string | Flow to add the output to |

**Request body:**

An `OutputConfig` object. The `type` field determines the output kind. See the [Configuration Guide](/edge/configuration/) for all output types and their fields.

```json
{
  "type": "srt",
  "id": "srt-backup",
  "name": "SRT Backup Output",
  "mode": "caller",
  "local_addr": "0.0.0.0:0",
  "remote_addr": "203.0.113.20:9000",
  "latency_ms": 300
}
```

**Response (200):**

Returns the created output configuration.

**Error responses:**

| Status | Condition |
|--------|-----------|
| 400 | Output validation failure |
| 404 | Flow not found |
| 409 | An output with the same ID already exists in the flow |
| 500 | Failed to persist config to disk |

**curl example:**

```bash
curl -X POST http://localhost:8080/api/v1/flows/main-feed/outputs \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "srt",
    "id": "srt-backup",
    "name": "SRT Backup Output",
    "mode": "caller",
    "local_addr": "0.0.0.0:0",
    "remote_addr": "203.0.113.20:9000",
    "latency_ms": 300
  }'
```

---

### DELETE /api/v1/flows/{flow_id}/outputs/{output_id}

Remove an output from a flow. If the flow is running, the output is hot-removed from the engine first, then removed from config and persisted.

**Auth:** Requires `admin` role.

**Path parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `flow_id` | string | Flow containing the output |
| `output_id` | string | Output to remove |

**Response (200):**

```json
{
  "success": true,
  "data": null
}
```

**Error responses:**

| Status | Condition |
|--------|-----------|
| 404 | Flow not found, or output not found within the flow |
| 500 | Failed to persist config to disk |

**curl example:**

```bash
curl -X DELETE http://localhost:8080/api/v1/flows/main-feed/outputs/srt-backup \
  -H "Authorization: Bearer $TOKEN"
```

---

## PTP

Read and update the node's PTP (Precision Time Protocol) settings, used by the master-clock discipline for ST 2110 / MXL and PTP-locked flows. The edge reports the live lock/offset view separately via `FlowStats.ptp_state`.

### GET /api/v1/ptp

Retrieve the current PTP configuration and status.

**Auth:** Requires valid JWT (any role).

### PUT /api/v1/ptp

Update the PTP configuration (e.g. clock domain, interface). The settings are persisted to the file `bilbycast-ptp-helper` polls at 1 Hz, so a new mode is picked up within about a second.

**Auth:** Requires `admin` role. A `monitor` token is refused 403 (`admin role required`) before the body is read. Up to and including v0.116.0 this route accepted any valid JWT.

**Request body:**

```json
{
  "mode": "slave-only",
  "iface": "eno1",
  "domain": 127,
  "offset_warn_ns": 100000
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `mode` | string | Yes | `auto`, `grandmaster`, `slave-only` or `off`. Case-insensitive; `gm` / `master` alias grandmaster, `slave` aliases slave-only, and `disabled` / `none` alias off. Any other value returns 400 |
| `iface` | string | No | Interface `ptp4l` binds. 1–15 bytes, alphanumeric plus `._-` (Linux `IFNAMSIZ`); empty means unset |
| `domain` | integer | No | IEEE 1588 domain, `0`–`127` |
| `priority1` | integer | No | Grandmaster `priority1`. Ignored in `slave-only`, which is pinned to `255` before the settings are persisted |
| `scan_timeout` | integer | No | Seconds the `auto` mode scans for an existing grandmaster, `1`–`60` |
| `offset_warn_ns` | integer | No | Master-offset warning threshold in ns, `0`–`1000000000`. `0` is treated as disabled |
| `path_delay_warn_ns` | integer | No | Mean-path-delay warning threshold in ns, same range and `0` handling |

The response echoes the normalised settings plus `config_path`, the file the helper reads.

---

## Statistics

### GET /api/v1/stats

Retrieve aggregated system-wide and per-flow statistics. Running flows include live counters; configured-but-stopped flows are included with zeroed counters.

**Auth:** Requires valid JWT (any role).

**Response (200):**

```json
{
  "success": true,
  "data": {
    "system": {
      "uptime_secs": 86400,
      "total_flows": 3,
      "active_flows": 2,
      "version": "0.1.0"
    },
    "flows": [
      {
        "flow_id": "main-feed",
        "flow_name": "Main Program Feed",
        "state": "Running",
        "health": "Healthy",
        "uptime_secs": 86350,
        "input": {
          "input_type": "udp",
          "state": "receiving",
          "packets_received": 15234567,
          "bytes_received": 20113628844,
          "bitrate_bps": 50000000,
          "packets_lost": 12,
          "packets_filtered": 0,
          "packets_recovered_fec": 8,
          "redundancy_switches": 0,
          "srt_stats": null,
          "srt_leg2_stats": null
        },
        "outputs": [
          {
            "output_id": "rtp-out-1",
            "output_name": "Local Playout",
            "output_type": "udp",
            "state": "active",
            "packets_sent": 15234555,
            "bytes_sent": 20113612680,
            "bitrate_bps": 50000000,
            "packets_dropped": 0,
            "fec_packets_sent": 3046911,
            "srt_stats": null,
            "srt_leg2_stats": null
          }
        ],
        "tr101290": {
          "ts_packets_analyzed": 106641969,
          "pat_count": 17280,
          "pmt_count": 17280,
          "sync_loss_count": 0,
          "sync_byte_errors": 0,
          "cc_errors": 0,
          "pat_errors": 0,
          "pmt_errors": 0,
          "tei_errors": 0,
          "pcr_discontinuity_errors": 0,
          "pcr_accuracy_errors": 0,
          "priority1_ok": true,
          "priority2_ok": true,
          "tr07_compliant": false,
          "jpeg_xs_pid": null
        },
        "media_analysis": {
          "protocol": "srt",
          "payload_format": "raw_ts",
          "fec": null,
          "redundancy": null,
          "program_count": 1,
          "video_streams": [
            {
              "pid": 256,
              "codec": "H.264/AVC",
              "stream_type": 27,
              "resolution": "1920x1080",
              "frame_rate": 29.97,
              "profile": "High",
              "level": "4.0",
              "bitrate_bps": 5000000
            }
          ],
          "audio_streams": [
            {
              "pid": 257,
              "codec": "AAC-LC",
              "stream_type": 15,
              "sample_rate_hz": 48000,
              "channels": 2,
              "language": "eng",
              "bitrate_bps": 128000
            }
          ],
          "total_bitrate_bps": 5200000
        },
        "iat": {
          "min_us": 120.5,
          "max_us": 180.3,
          "avg_us": 142.7
        },
        "pdv_jitter_us": 15.2
      }
    ]
  }
}
```

**System stats fields:**

| Field | Type | Description |
|-------|------|-------------|
| `uptime_secs` | integer | Application uptime in seconds |
| `total_flows` | integer | Total configured flows |
| `active_flows` | integer | Currently running flows |
| `version` | string | Application version |

**Per-flow fields:**

| Field | Type | Description |
|-------|------|-------------|
| `flow_id` | string | Flow identifier |
| `flow_name` | string | Display name |
| `state` | string | `"Idle"`, `"Starting"`, `"Running"`, `"Error"`, or `"Stopped"` |
| `health` | string | `"Healthy"`, `"Warning"`, `"Error"`, or `"Critical"` (RP 2129 M6) |
| `uptime_secs` | integer | Seconds since the flow was started |
| `input` | object | Input leg statistics (see below) |
| `outputs` | array | Per-output statistics (see below) |
| `tr101290` | object/null | TR-101290 analysis (present when running) |
| `media_analysis` | object/null | Media content analysis — codec, resolution, frame rate, audio format, per-PID bitrate (present when running and `media_analysis` config is `true`) |
| `iat` | object/null | Inter-arrival time stats in microseconds |
| `pdv_jitter_us` | float/null | Packet delivery variation (jitter) in microseconds |
| `bandwidth_exceeded` | boolean | `true` if the flow's input bitrate currently exceeds the configured `bandwidth_limit`. Omitted when `false`. |
| `bandwidth_blocked` | boolean | `true` if the flow is currently gated (packets dropped) due to bandwidth limit enforcement. Omitted when `false`. |
| `bandwidth_limit_mbps` | float/null | Configured bandwidth limit in Mbps (for display). Absent if no limit configured. |
| `pcr_trust_flow` | object/absent | Flow-wide PCR-accuracy rollup — percentiles over the union of every output's PCR trust reservoir, so a multi-output flow still has one summary number. This is what broadcast quality gate 4 reads. Absent until an output has collected enough samples |
| `master_clock` | object/absent | Master-clock telemetry: which clock the flow is paced against, whether it is locked, and recovered jitter / rate offset for PLL masters — `{ kind, locked, rate_offset_ppm, jitter_us, lipsync_offset_90k, configured_kind?, fallback_active, fallback_reason?, active_input_id?, rate_source? }`. Every running flow has one. `rate_source` names what last fed the source-PCR PLL (`sender_timestamp`, `pcr` or `none`) while the PLL is the clock and no fallback has fired; `configured_kind` is not a fallback signal — an `auto`, `sender_timestamp` or `contribution` flow always carries it — so read `fallback_active` for that. See [Clocking](/edge/clocking/#telemetry) |
| `av_skew` | object/absent | Edge-added A/V skew — the lip-sync error this edge's PTS-touching stages introduce, measured on the active input's path |
| `av_interleave_flow` | object/absent | Flow-wide A/V **mux-interleave** rollup (worst-case p95 across outputs). This is interleave, not lip-sync — `av_skew` is the lip-sync number |
| `content_analysis` | object/absent | In-depth content-analysis snapshot; present when the flow enables `content_analysis` at the `lite`, `audio_full` or `video_full` tier. Each sub-field is independently optional, so a Lite-only selection returns a minimal payload |
| `recording` | object/absent | Replay-server recording counters (`armed`, `current_pts_90khz`, `segments_written`, `bytes_written`, `packets_dropped`, `segments_pruned`, `index_entries`). Present only with a `recording` block configured and the `replay` feature compiled in — see [Replay](/edge/replay/) |
| `health_reasons` | array | Why `health` is what it is: one entry per triggered condition, most-severe first, each with a stable `code`, its own `severity` and an operator-facing `detail`. `health` equals the maximum severity across these. Omitted when empty (a healthy flow) |
| `assembly_health` | object/absent | Per-slot liveness rollup for assembled (PID-bus) flows: total slot count plus the subset currently stalled. Absent on passthrough flows — see [Flow Assembly](/edge/flow-assembly/) |
| `per_es` | array/absent | Per-elementary-stream counters off the PID bus, one entry per `(input_id, source_pid)`; entries also carry `out_pid` while an assembler runs. Populated only for flows with an active assembly — passthrough flows use `media_analysis.program_bitrates` instead |
| `inputs_live` | array/absent | Per-input liveness snapshot, one entry per configured input including passive / non-switched ones, so a UI can render "NO SIGNAL" per input rather than per flow |
| `active_input_id` | string/absent | Which input is currently publishing to the broadcast channel. Absent when the flow has no inputs or is idle |
| `ptp_state` | object/absent | PTP clock state. Populated by ST 2110 flows whose `clock_domain` is set; absent otherwise |
| `network_legs` | object/absent | Per-leg counters for SMPTE 2022-7 Red/Blue dual-network operation. Present only when the flow's input sets `redundancy` |
| `essence_flows` | array/absent | Per-essence breakdown when the flow is part of a multi-essence ST 2110 flow group |
| `thumbnail` | object/absent | Thumbnail-generation statistics |

**Input stats fields:**

| Field | Type | Description |
|-------|------|-------------|
| `input_type` | string | Input variant — a free-form string such as `rtp`, `udp`, `rtp_audio`, `srt`, `rist`, `rtmp`, `rtsp`, `webrtc`, `whep`, `bonded`, `media_player`, `test_pattern`, `replay`, or `st2110_20` / `st2110_23` / `st2110_30` / `st2110_31` / `st2110_40` (plus `mosaic` / `mxl_*` / `sdi` under their features) |
| `state` | string | Connection state (e.g., `"receiving"`, `"connecting"`) |
| `packets_received` | integer | Total RTP packets received |
| `bytes_received` | integer | Total bytes received |
| `bitrate_bps` | integer | Current bitrate in bits/sec |
| `packets_lost` | integer | Packets that never reached the flow: sequence gaps on RTP-framed inputs, plus libsrt's too-late drops on an SRT input while it is on air. On a SMPTE 2022-7 RTP input, what the pair lost — a sequence number that leaves the merger's 1024-number window with neither leg having delivered it, and with `path_differential_ms` one a leg delivered only after the hold had released past it — not either leg's gaps; a jump of a whole window or more counts nothing. Up to and including v0.116.0 a 2022-7 RTP input counted nothing here, and `buffered_hitless.gap_lost` was the only place its loss showed |
| `packets_filtered` | integer | Packets dropped by ingress filters |
| `packets_recovered_fec` | integer | Packets rebuilt by SMPTE 2022-1 FEC. On a single-leg RTP input, only those published: a rebuilt packet ahead of every packet already published (a late repair is withheld and not counted). On a 2022-7 RTP input, every packet an FEC datagram on either leg rebuilds, whether or not the other leg delivered it, and not those rebuilt as a media packet arrives |
| `srt_stats` | object/null | The active input's SRT stats when it is a single-socket SRT input, or its leg 1's when it is a SMPTE 2022-7 one. Present while that socket is connected, absent while it reconnects |
| `srt_leg2_stats` | object/null | Leg 2's (the `redundancy` leg's) SRT stats, when the active input is a SMPTE 2022-7 SRT input whose leg 2 is connected. Each leg is acquired and re-acquired on its own, so either block can be present without the other |
| `redundancy_switches` | integer | SMPTE 2022-7 leg switch count |
| `buffered_hitless` | object/absent | Buffered SMPTE 2022-7 merger stats, on an RTP or SRT 2022-7 input whose `redundancy.path_differential_ms` is set — on SRT only while its legs carry RTP, from the first packet that shows it until both legs are lost, and never on raw TS. `{ max_path_diff_ms, current_path_diff_us, max_observed_path_diff_us, packets_emitted, packets_via_both_legs, packets_via_leg1_only, packets_via_leg2_only, dups_dropped, gap_lost, late_dropped, buffer_overflow_dropped, stream_resets, failovers, current_buffer_depth, ssrc_mismatch, leg1_packets_received, leg2_packets_received, leg1_health, leg2_health, late_duplicates }`. `dups_dropped` counts copies that met their twin within the hold; `late_duplicates` copies that came after their twin was released, which is no loss; `late_dropped` packets that came after the hold passed them and that the merger cannot place as a released packet's copy — a gap fill too late (real loss, its number also in `gap_lost`), or a copy more than 2048 sequence numbers back, too far for the merger to remember and usually a harmless duplicate; `gap_lost` is what the output actually missed. Up to and including v0.116.0 `late_dropped` counted the late duplicates too. The flow's **active** input's merger only, read live: absent while the active input has none or is off air (a passive 2022-7 input's merger shows under no other input), and on a PID-bus assembled flow only while the assembly plays from that input. Up to and including v0.116.0 a passive RTP input's merger showed under whichever input was active, and one removed or edited in place left its last values on the flow. Leg health is 0 unknown, 1 up, 3 down (no packet on that leg for 1 s). `current_path_diff_us` / `max_observed_path_diff_us` are the time between a packet's two copies, measured whether the second found the first still held or already released (as far back as 2048 sequence numbers), so a maximum above `max_path_diff_ms` is a hold shorter than the legs' skew; up to and including v0.116.0 only a copy that found its twin still held was measured, so with the legs further apart than the hold it read at or below the hold, or nothing, except after the leading leg lost a run of packets longer than the skew less the hold, when the copies after the run read the full skew. `ssrc_mismatch` counts each episode of the legs carrying different SSRCs for the merger's stale time with both delivering, on an SRT pair as on an RTP input (up to and including v0.116.0 an SRT input checked no SSRC, and an RTP input counted a source changing its SSRC as one) |

**Output stats fields:**

| Field | Type | Description |
|-------|------|-------------|
| `output_id` | string | Output identifier |
| `output_name` | string | Display name |
| `output_type` | string | Output variant — a free-form string such as `udp`, `rtp`, `rtp_audio`, `srt`, `rist`, `rtmp`, `webrtc`, `hls`, `cmaf`, `bonded`, `display`, or `st2110_20` / `st2110_23` / `st2110_30` / `st2110_31` / `st2110_40` (plus `mxl_*` / `sdi` under their features). A WHIP push reports as `webrtc`; there is no `rtsp` or `whip` output |
| `state` | string | Connection state |
| `packets_sent` | integer | Total packets sent. On a SMPTE 2022-7 SRT output, which sends every packet on both legs, each is counted once: by leg 1 while it is connected, else by leg 2, so a pair carried by leg 2 alone still counts. Around a handoff a few packets can be counted twice or not at all, bounded by the legs' queues (stats only) |
| `bytes_sent` | integer | Total bytes sent, counted as `packets_sent` is |
| `bitrate_bps` | integer | Current bitrate in bits/sec |
| `packets_dropped` | integer | Packets the output dropped rather than sent: broadcast-channel lag, a full send queue, what an output `delay` buffer drops past its 64 MiB bound (Warning `output_delay_overflow`, see [Output delay](/edge/supported-protocols/#output-delay-path-synchronisation)), and causes particular to the output type |
| `fec_packets_sent` | integer | FEC packets generated: one per column and per row of the matrix (columns and rows 0-7 only, no row FEC when `columns` is 1, and none for a column or row holding a sequence number never sent or datagrams of mixed sizes) |
| `wire_pacing_tier` | string | Active wire-pacing release tier — `"so_txtime"`, `"clock_nanosleep_fifo"`, or `"clock_nanosleep"`. Set once at output startup. Default is `"clock_nanosleep_fifo"`; the SO_TXTIME tier activates only when `BILBYCAST_ENABLE_TXTIME=1` is set on the edge process AND the kernel accepts the setsockopt (requires `CAP_NET_ADMIN`). See [Wire-Time Precision](/edge/wire-pacing/). Absent on outputs that don't own a UDP socket directly (SRT, RIST, RTMP, HLS, CMAF, WebRTC). |
| `wire_pacing_late` | integer | Datagrams the kernel rejected as late on the SO_TXTIME path (target tx time landed in the past — `EOVERFLOW`). Always 0 on userspace-sleep release paths (no errqueue). |
| `srt_stats` | object/null | SRT stats of a single-socket SRT output, or of leg 1 of a SMPTE 2022-7 one. Present while the socket is connected; absent while it reconnects, and on a 2022-7 output from the moment leg 1 is lost until that leg reconnects |
| `srt_leg2_stats` | object/null | Leg 2's (the `redundancy` leg's) SRT stats on a SMPTE 2022-7 SRT output. Present while leg 2 is connected; absent before it connects, and from the moment it is lost until that leg reconnects |

**SRT leg stats fields:**

| Field | Type | Description |
|-------|------|-------------|
| `state` | string | SRT socket state (e.g., `"connected"`, `"broken"`) |
| `rtt_ms` | float | Round-trip time in milliseconds |
| `send_rate_mbps` | float | Estimated send rate in Mbps |
| `recv_rate_mbps` | float | Estimated receive rate in Mbps |
| `pkt_loss_total` | integer | Total packets lost |
| `pkt_retransmit_total` | integer | Total retransmitted packets |
| `uptime_ms` | integer | Socket uptime in milliseconds |

**curl example:**

```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/v1/stats
```

---

### GET /api/v1/stats/{flow_id}

Retrieve statistics for a single flow. Returns live stats if running, or zeroed stats if the flow is configured but stopped.

**Auth:** Requires valid JWT (any role).

**Path parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `flow_id` | string | Flow to retrieve stats for |

**Response (200):**

Returns a single `FlowStats` object (same structure as entries in the `flows` array above).

**Error responses:**

| Status | Condition |
|--------|-----------|
| 404 | Flow not found in engine or configuration |

**curl example:**

```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/v1/stats/main-feed
```

---

## Configuration

### GET /api/v1/config

Retrieve the running application configuration with infrastructure secrets stripped. Returns the operational config including flow definitions with all user-configured parameters (SRT passphrases, RTSP credentials, RTMP stream keys, bearer tokens). Infrastructure secrets (`node_secret`, tunnel encryption keys, JWT secrets, client credentials, TLS config) are never included.

**Auth:** Requires valid JWT (any role).

**Response (200):**

```json
{
  "success": true,
  "data": {
    "version": 2,
    "server": {
      "listen_addrs": ["127.0.0.1", "[::1]"],
      "listen_port": 8080
    },
    "monitor": {
      "listen_addr": "0.0.0.0",
      "listen_port": 9090
    },
    "flows": [ ... ]
  }
}
```

**curl example:**

```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/v1/config
```

---

### PUT /api/v1/config

Replace the entire application configuration atomically. Stops all running flows, replaces the in-memory config, persists to disk (flow configs including user parameters to `config.json`, infrastructure secrets to `secrets.json`), and starts all flows with `enabled: true`.

**Auth:** Requires `admin` role.

**Request body:**

A complete `AppConfig` JSON object (see [Configuration Guide](/edge/configuration/)). Flow parameters (SRT passphrases, RTSP credentials, RTMP keys, etc.) are stored in `config.json`. Infrastructure secrets (auth config, TLS) are stored in `secrets.json`.

**Infrastructure secrets: left out is kept, `null` is removed.** A secret the body leaves out keeps the node's current value — which is what makes the body [`GET /api/v1/config`](#get-apiv1config) returns, with every one of them left out, safe to edit and put back. (It used to replace them with nothing: the node kept running, but the next save with any secret in it wrote `secrets.json` without the node secret, and after a restart the node could not authenticate to its manager.)

A secret is kept only **within a block the body keeps**: `server.tls` and `server.auth` (every body carries `server`), the node secret and registration token in the `manager` block, the bearer token in `nmos_registration`, a tunnel's keys in the tunnel of that `id`, and a router password in the cellular uplink of that `interface`. A body without the block, or with it `null`, removes the block and its secrets with it: a body with no `manager` block drops the node's manager credentials. A body that names a different `manager.node_id` but leaves the secret out keeps the running node ID: the secret brings the ID it was issued for.

A secret the body **names** is set, validated like any field — `server.auth` and `server.tls` included, which a manager `update_config` push can never set. A secret the body names **`null`** is removed:

| To remove | Send |
|-----------|------|
| The API's TLS (plain HTTP from the next restart) | `"server": { …, "tls": null }` |
| The API's auth (the API is open from the next restart) | `"server": { …, "auth": null }`, or keep the block with `"enabled": false` |
| The node's registration, to register again at the next restart | `"manager": { …, "node_id": null, "registration_token": "<new token>" }` — a `null` `node_id` removes the node secret with it, since a secret is only good with its own ID. `"node_secret": null` removes the secret alone. |
| A spare registration token | `"manager": { …, "registration_token": null }` |
| The NMOS registry bearer token | `"nmos_registration": { …, "bearer_token": null }` |
| A tunnel key | `null` on `tunnel_bind_secret`, `tls_cert_pem` or `tls_key_pem` in that tunnel, or on `tunnel_encryption_key` in a direct tunnel. A relay tunnel's `tunnel_encryption_key` (its end-to-end encryption) and a direct tunnel's `tunnel_psk` cannot be removed while the tunnel stays: a body that does so is refused with 400. Remove the tunnel, or change its mode, instead. |
| A cellular router's password | `"password": null` in that uplink |

`server.auth` and `server.tls` take effect at the next restart, since the router reads them once. A body that names `setup_token` — a value or `null` — is refused: the node mints that token itself (set `setup_enabled: true` to re-open the setup wizard).

A tunnel the body adds or changes is validated as [`POST /api/v1/tunnels`](#post-apiv1tunnels) validates it, a direct tunnel without its `tunnel_psk` included. A tunnel the body leaves as it runs is not checked again.

**Response (200):**

Returns the new configuration with infrastructure secrets stripped (flow parameters preserved).

**Error responses:**

| Status | Condition |
|--------|-----------|
| 400 | The body is not a config, config validation failure (duplicate flow IDs, invalid addresses, etc.), a tunnel it adds or changes is invalid (a relay tunnel without its `tunnel_encryption_key`, a direct tunnel without its `tunnel_psk`), a flow `assembly` it adds or changes is past 42 programs or 33 streams a program (`pid_bus_psi_too_large` in the message; one held unchanged is taken, and refused at its start) or, after v0.119.0, a Hitless slot with an `essence` leg (`pid_bus_hitless_leg_not_pid`), a Switch slot with two legs on one input (`pid_bus_switch_legs_share_input`) or a `pcr_source` only a Hitless slot's leg reads (`pid_bus_pcr_source_unresolved`), each with its code in the message ([Validation rules](/edge/flow-assembly/#validation-rules)), or the body names `setup_token` |
| 500 | Failed to persist config or individual flows failed to start |

**curl example:**

```bash
curl -X PUT http://localhost:8080/api/v1/config \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @config.json
```

---

### POST /api/v1/config/reload

Reload configuration from disk (`config.json` + `secrets.json`). Stops all running flows, reads and validates both files, merges secrets into the config, replaces the in-memory state, and starts all enabled flows. Useful after manual edits to the config files.

**Auth:** Requires `admin` role.

**Request body:** None.

**Response (200):**

Returns the reloaded configuration with secrets stripped.

**Error responses:**

| Status | Condition |
|--------|-----------|
| 400 | Loaded config fails validation |
| 500 | Config file cannot be read or parsed |

**curl example:**

```bash
curl -X POST http://localhost:8080/api/v1/config/reload \
  -H "Authorization: Bearer $TOKEN"
```

---

## Prometheus Metrics

### GET /metrics

Prometheus-compatible metrics endpoint. Returns metrics in the Prometheus text exposition format (`text/plain; version=0.0.4`).

**Auth:** Public by default when `public_metrics: true` (the default). When `public_metrics: false`, requires a valid JWT (any role).

**Metric families:**

**Application-level gauges:**

| Metric | Type | Description |
|--------|------|-------------|
| `bilbycast_edge_info{version="..."}` | gauge | Application version (always 1) |
| `bilbycast_edge_uptime_seconds` | gauge | Seconds since startup |
| `bilbycast_edge_flows_total` | gauge | Total configured flows |
| `bilbycast_edge_flows_active` | gauge | Currently running flows |

**Per-flow input metrics** (labeled by `flow_id`):

| Metric | Type | Description |
|--------|------|-------------|
| `bilbycast_edge_flow_input_packets_total` | counter | RTP packets received |
| `bilbycast_edge_flow_input_bytes_total` | counter | Bytes received |
| `bilbycast_edge_flow_input_bitrate_bps` | gauge | Input bitrate (bits/sec) |
| `bilbycast_edge_flow_input_packets_lost` | counter | Packets lost |
| `bilbycast_edge_flow_input_fec_recovered_total` | counter | Packets rebuilt by SMPTE 2022-1 FEC, counted as `packets_recovered_fec` is (a single-leg RTP input counts only the repairs it publishes) |
| `bilbycast_edge_flow_input_redundancy_switches_total` | counter | SMPTE 2022-7 leg switches |
| `bilbycast_edge_flow_input_packets_filtered` | counter | Packets dropped by ingress filters |
| `bilbycast_edge_flow_pdv_jitter_us` | gauge | PDV jitter in microseconds |
| `bilbycast_edge_flow_iat_avg_us` | gauge | Average inter-arrival time in microseconds |

**Per-output metrics** (labeled by `flow_id`, `output_id`):

| Metric | Type | Description |
|--------|------|-------------|
| `bilbycast_edge_flow_output_packets_total` | counter | Packets sent |
| `bilbycast_edge_flow_output_bytes_total` | counter | Bytes sent |
| `bilbycast_edge_flow_output_bitrate_bps` | gauge | Output bitrate (bits/sec) |
| `bilbycast_edge_flow_output_packets_dropped` | counter | Packets dropped |
| `bilbycast_edge_flow_output_fec_sent_total` | counter | FEC packets sent |
| `bilbycast_edge_flow_output_latency_us` | gauge | End-to-end output latency in microseconds. Carries an extra `stat` label — `min`, `avg` or `max` — and is emitted only for outputs that report latency |
| `bilbycast_edge_flow_output_latency_frames` | gauge | The same latency expressed in video frames, when a frame rate is known |

**SRT metrics** (labeled by `flow_id`, optionally `output_id` and `leg`):

| Metric | Type | Description |
|--------|------|-------------|
| `bilbycast_edge_srt_rtt_ms` | gauge | SRT round-trip time in ms |
| `bilbycast_edge_srt_loss_total` | counter | SRT total packet loss |

**RIST metrics** (labeled by `flow_id`, `leg_role` = `input` or `output`, `output_id` on output legs, and `leg` = `leg1` or `leg2`):

| Metric | Type | Description |
|--------|------|-------------|
| `bilbycast_edge_rist_rtt_ms` | gauge | RIST round-trip time in ms |
| `bilbycast_edge_rist_nack_sent_total` | counter | NACK messages sent by the receiver |
| `bilbycast_edge_rist_nack_received_total` | counter | NACK messages received by the sender |
| `bilbycast_edge_rist_retransmit_total` | counter | Packets retransmitted by the sender |
| `bilbycast_edge_rist_packets_lost_total` | counter | Packets not recovered by ARQ |
| `bilbycast_edge_rist_packets_recovered_total` | counter | Packets recovered via retransmit |

**Bond metrics.** The per-bond series are labeled by `flow_id`, `leg_role` (`input` or `output`) and `output_id` on output legs; the per-path series add `path_id`, `path_name` and `transport`. See [Bonding](/edge/bonding/).

| Metric | Type | Description |
|--------|------|-------------|
| `bilbycast_edge_bond_gaps_recovered` | counter | Sequence gaps recovered by ARQ |
| `bilbycast_edge_bond_gaps_lost` | counter | Sequence gaps not recovered |
| `bilbycast_edge_bond_packets_duplicated` | counter | Packets duplicated across paths (sender side) |
| `bilbycast_edge_bond_throughput_bps` | gauge | Aggregate bond bandwidth in bits/sec (sum of per-path) |
| `bilbycast_edge_bond_rtt_ms` | gauge | Per-path round-trip time in ms |
| `bilbycast_edge_bond_loss_fraction` | gauge | Per-path loss rate, 0.0–1.0 |
| `bilbycast_edge_bond_path_throughput_bps` | gauge | Per-path bandwidth in bits/sec |
| `bilbycast_edge_bond_path_packets_sent` | counter | Packets sent on the path |
| `bilbycast_edge_bond_path_packets_received` | counter | Packets received on the path |
| `bilbycast_edge_bond_path_retransmits_sent` | counter | Retransmits emitted on the path (sender side) |
| `bilbycast_edge_bond_path_nacks_sent` | counter | NACKs sent on the path (receiver side) |
| `bilbycast_edge_bond_path_nacks_received` | counter | NACKs received on the path (sender side) |
| `bilbycast_edge_bond_path_keepalives_sent` | counter | Keepalives sent on the path |
| `bilbycast_edge_bond_path_dead` | gauge | Path liveness — `1` when dead, `0` when alive (there is no `path_alive`) |

**TR-101290 metrics** (labeled by `flow_id`):

| Metric | Type | Description |
|--------|------|-------------|
| `bilbycast_edge_tr101290_ts_packets_total` | counter | TS packets analyzed |
| `bilbycast_edge_tr101290_sync_byte_errors_total` | counter | Sync byte errors |
| `bilbycast_edge_tr101290_cc_errors_total` | counter | Continuity counter errors. A break signalled by `discontinuity_indicator` (on the packet, or on an adaptation-field-only packet just ahead of it) is not counted, nor is a duplicate packet; up to and including v0.116.0 a signalled break was |
| `bilbycast_edge_tr101290_pat_errors_total` | counter | PAT timeout errors |
| `bilbycast_edge_tr101290_pmt_errors_total` | counter | PMT timeout errors |
| `bilbycast_edge_tr101290_tei_errors_total` | counter | Transport error indicator errors |
| `bilbycast_edge_tr101290_pcr_discontinuity_errors_total` | counter | PCR discontinuity errors |
| `bilbycast_edge_tr101290_pcr_accuracy_errors_total` | counter | PCR accuracy errors |
| `bilbycast_edge_tr101290_pid_errors_total` | counter | PID errors (ES PIDs missing) |
| `bilbycast_edge_tr101290_crc_errors_total` | counter | CRC-32 errors on PAT/PMT sections |

**Media analysis metrics** (labeled by `flow_id` and `pid`):

| Metric | Type | Description |
|--------|------|-------------|
| `bilbycast_edge_media_video_info` | info | Video stream info (labels: `codec`, `resolution`, `profile`, `level`) |
| `bilbycast_edge_media_video_framerate` | gauge | Video frame rate in fps |
| `bilbycast_edge_media_audio_info` | info | Audio stream info (labels: `codec`, `sample_rate`, `channels`, `language`) |
| `bilbycast_edge_media_pid_bitrate_bps` | gauge | Per-PID bitrate in bits/sec (label: `type` = `video` or `audio`) |
| `bilbycast_edge_media_total_bitrate_bps` | gauge | Total TS bitrate in bits/sec |

Only metrics for currently running flows are emitted.

The families below are node-level rather than per-flow, so they are emitted whether or not a flow is running.

**PTP metrics** (labeled by `domain`):

| Metric | Type | Description |
|--------|------|-------------|
| `bilbycast_edge_ptp_locked` | gauge | `1` when the clock is locked or acting as master, `0` otherwise |
| `bilbycast_edge_ptp_state` | gauge | Lock state as a label — the active `state` label (`unavailable`, `acquiring`, `locked`, `holdover`, `master`, `unknown`) carries value 1 |
| `bilbycast_edge_ptp_offset_ns` | gauge | Offset from master in nanoseconds. Emitted only while slaved (`locked` or `holdover`) |
| `bilbycast_edge_ptp_mean_path_delay_ns` | gauge | Mean path delay in nanoseconds. Slaved only |
| `bilbycast_edge_ptp_steps_removed` | gauge | Steps removed from the grandmaster. Slaved only |

**Replay metrics** (no labels; present only on a binary built with the `replay` feature):

| Metric | Type | Description |
|--------|------|-------------|
| `bilbycast_edge_replay_recordings_count` | gauge | On-disk replay recordings |
| `bilbycast_edge_replay_recordings_bytes` | gauge | Bytes consumed by on-disk replay segments |
| `bilbycast_edge_replay_orphan_recordings_count` | gauge | Recordings with no flow currently armed against them |
| `bilbycast_edge_replay_orphan_bytes` | gauge | Bytes consumed by orphan recordings — watch this for storage creep |
| `bilbycast_edge_replay_root_free_bytes` | gauge | Free bytes on the replay-root filesystem. Omitted when the filesystem cannot be stat'd |
| `bilbycast_edge_replay_root_total_bytes` | gauge | Total bytes on the replay-root filesystem. Same omission rule |

**Host resource metrics** (no labels):

| Metric | Type | Description |
|--------|------|-------------|
| `bilbycast_edge_system_cpu_percent` | gauge | System CPU usage percentage |
| `bilbycast_edge_system_ram_percent` | gauge | System RAM usage percentage |
| `bilbycast_edge_system_ram_used_bytes` | gauge | System RAM used in bytes |
| `bilbycast_edge_system_ram_total_bytes` | gauge | System RAM total in bytes |
| `bilbycast_edge_system_resources_critical` | gauge | `1` when the node is in a critical resource state. Note the plural `resources` |

**curl example:**

```bash
curl http://localhost:8080/metrics
```

---

## Tunnels

### GET /api/v1/tunnels

List all active IP tunnels.

**Auth:** Requires valid JWT (any role) when auth is enabled.

**Response (200 OK):**

```json
{
  "tunnels": [
    {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "name": "Stadium to Studio",
      "protocol": "udp",
      "mode": "relay",
      "direction": "egress",
      "state": "Connected",
      "local_addr": "0.0.0.0:9000",
      "relay_addrs": [
        "relay-primary.example.com:4433",
        "relay-backup.example.com:4433"
      ],
      "active_relay_idx": 0,
      "active_relay_addr": "relay-primary.example.com:4433",
      "stats": { "packets_sent": 0, "packets_received": 0, "bytes_sent": 0, "bytes_received": 0 }
    }
  ]
}
```

`active_relay_idx` and `active_relay_addr` only appear for running relay-mode tunnels and reflect which relay is currently carrying traffic (0 = primary). When the primary is unreachable and failover occurs, or the peer is found on the backup, these flip to `1` / the backup address. A tunnel that is not `ready` shows the relay it waits on or tries. What it has bound on its other relay meanwhile, or before a failback, does not show.

### GET /api/v1/tunnels/{id}

Get status of a specific tunnel.

**Auth:** Requires valid JWT (any role) when auth is enabled.

**Response (200 OK):**

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "name": "Stadium to Studio",
  "protocol": "udp",
  "mode": "relay",
  "direction": "egress",
  "state": "Connected",
  "local_addr": "0.0.0.0:9000",
  "relay_addrs": [
    "relay-primary.example.com:4433",
    "relay-backup.example.com:4433"
  ],
  "active_relay_idx": 1,
  "active_relay_addr": "relay-backup.example.com:4433",
  "stats": { "packets_sent": 0, "packets_received": 0, "bytes_sent": 0, "bytes_received": 0 }
}
```

**Response (404 Not Found):**

```json
{
  "error": "Tunnel not found"
}
```

### POST /api/v1/tunnels

Create a new IP tunnel. The tunnel configuration is validated before creation.

**Auth:** Requires `admin` role; a `monitor` token is refused 403. Up to and including v0.116.0 this route accepted any valid JWT. The result is persisted to `config.json` (secrets to `secrets.json`), so it survives a restart.

**Request body:** A `TunnelConfig` JSON object. See [Tunnel Configuration](/edge/configuration/#tunnel-configuration) for all fields.

**Example — relay mode UDP tunnel:**

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "name": "Stadium to Studio",
  "enabled": true,
  "protocol": "udp",
  "mode": "relay",
  "direction": "egress",
  "local_addr": "0.0.0.0:9000",
  "relay_addrs": [
    "relay-primary.example.com:4433",
    "relay-backup.example.com:4433"
  ],
  "tunnel_encryption_key": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
}
```

`relay_addrs` is an ordered list (primary first, optional backup second). A single-relay tunnel uses a one-element list. The legacy single-field `"relay_addr": "host:port"` form is still accepted and migrated automatically.

**Replacing a tunnel.** A body whose `id` names a tunnel the node holds replaces it: the running tunnel is torn down and the new definition started. Each of that tunnel's secrets — `tunnel_encryption_key`, `tunnel_bind_secret`, `tunnel_psk`, `tls_cert_pem`, `tls_key_pem` — that the body leaves out, as `GET /api/v1/config` does, or sends `null`, is kept, so a tunnel taken from `GET`, edited and posted back runs with the secrets it had. To remove one, use `PUT /api/v1/config` with that key `null`, or delete the tunnel and create it again.

The body is validated after that, before the running tunnel is touched: a relay tunnel with no `tunnel_encryption_key`, or a direct tunnel left with no `tunnel_psk` (a new one, or one replacing a tunnel that holds none, such as a relay tunnel), is refused 400 (`Tunnel '<id>': tunnel_psk is required for direct mode`). The manager's `create_tunnel` command does the same, acking the refusal with `error_code: "validation_error"`. Up to v0.118.0 the PSK was checked only when the tunnel started, after the running one had been torn down, so such a request left the tunnel down (and `config.json` naming the old definition) until the next restart.

**Response (201 Created):**

```json
{
  "status": "created"
}
```

**Response (400 Bad Request):**

```json
{
  "error": "tunnel_encryption_key is required for relay mode"
}
```

### DELETE /api/v1/tunnels/{id}

Destroy a tunnel and clean up its connections.

**Auth:** Requires `admin` role; a `monitor` token is refused 403. Up to and including v0.116.0 this route accepted any valid JWT. The removal is reconciled out of `config.json`, so it is not resurrected on the next restart.

**Response (200 OK):**

```json
{
  "status": "deleted"
}
```

**Response (404 Not Found):**

```json
{
  "error": "Tunnel not found"
}
```

---

## WebSocket

### GET /api/v1/ws/stats

WebSocket endpoint for real-time statistics streaming. Upgrades the HTTP connection to a WebSocket and pushes JSON stats messages at approximately 1-second intervals.

**Auth:** Requires valid JWT (any role) when auth is enabled. The token must be sent as an `Authorization: Bearer` header on the upgrade request — **there is no query-parameter fallback**. A browser `WebSocket` cannot set request headers, so reaching this endpoint from a page needs either a reverse proxy that injects the header or an auth-disabled node. See [Auth Configuration](/edge/configuration/#auth-configuration).

**Protocol:** This is a server-push channel. The server sends JSON text frames; client-to-server messages are ignored.

**Message format:**

Each WebSocket text frame contains a JSON array of per-flow stats snapshots:

```json
[
  {
    "flow_id": "main-feed",
    "flow_name": "Main Program Feed",
    "state": "Running",
    "health": "Healthy",
    "uptime_secs": 86350,
    "input": { ... },
    "outputs": [ ... ],
    "tr101290": { ... },
    "iat": { ... },
    "pdv_jitter_us": 15.2
  }
]
```

The structure of each flow stats object is identical to the entries in `GET /api/v1/stats`.

**Connection behavior:**

- Messages are broadcast on a shared channel. If a client falls behind, messages are skipped (lagged) rather than buffered.
- The connection closes when the client sends a `Close` frame, disconnects, or when the broadcast channel is closed.

**JavaScript example** (sends no credential, so it works only against an auth-disabled node or through a header-injecting proxy — see **Auth** above):

```javascript
const ws = new WebSocket("ws://localhost:8080/api/v1/ws/stats");

ws.onmessage = (event) => {
  const flows = JSON.parse(event.data);
  flows.forEach(flow => {
    console.log(`${flow.flow_id}: ${flow.input.bitrate_bps} bps, health=${flow.health}`);
  });
};

ws.onerror = (err) => console.error("WebSocket error:", err);
ws.onclose = () => console.log("WebSocket closed");
```

**curl example (wscat):**

```bash
wscat -c "ws://localhost:8080/api/v1/ws/stats" \
  -H "Authorization: Bearer $TOKEN"
```

---

## Error Codes

All API errors return a JSON body with `"success": false` and an `"error"` message string.

| HTTP Status | Error Type | Description |
|-------------|-----------|-------------|
| 400 | Bad Request | Request body failed validation, malformed JSON, unsupported grant type |
| 401 | Unauthorized | Missing or invalid Authorization header, expired token, bad signature |
| 403 | Forbidden | Valid token but insufficient role (admin required) |
| 404 | Not Found | Flow or output does not exist |
| 409 | Conflict | Resource already exists, flow already running/stopped |
| 500 | Internal Server Error | Disk I/O failure, engine error, JWT signing failure |

**Example error responses:**

```json
// 401 Unauthorized
{
  "success": false,
  "error": "missing Authorization header"
}

// 403 Forbidden
{
  "success": false,
  "error": "admin role required"
}

// 404 Not Found
{
  "success": false,
  "error": "Flow 'nonexistent' not found"
}

// 409 Conflict
{
  "success": false,
  "error": "Flow 'main-feed' is already running"
}
```

---

## Endpoint Summary

| Method | Path | Auth | Role | Description |
|--------|------|------|------|-------------|
| GET | `/health` | No | - | Health check |
| POST | `/oauth/token` | No | - | Get JWT token |
| GET | `/metrics` | Configurable | any | Prometheus metrics |
| GET | `/api/v1/inputs` | Yes | any | List all inputs |
| POST | `/api/v1/inputs` | Yes | admin | Create input |
| GET | `/api/v1/inputs/{input_id}` | Yes | any | Get input details |
| PUT | `/api/v1/inputs/{input_id}` | Yes | admin | Update input |
| DELETE | `/api/v1/inputs/{input_id}` | Yes | admin | Delete input |
| GET | `/api/v1/outputs` | Yes | any | List all outputs |
| POST | `/api/v1/outputs` | Yes | admin | Create output |
| GET | `/api/v1/outputs/{output_id}` | Yes | any | Get output details |
| PUT | `/api/v1/outputs/{output_id}` | Yes | admin | Update output |
| DELETE | `/api/v1/outputs/{output_id}` | Yes | admin | Delete output |
| POST | `/api/v1/outputs/{output_id}/active` | Yes | admin | Enable/disable output at runtime |
| GET | `/api/v1/flows` | Yes | any | List all flows |
| GET | `/api/v1/flows/{flow_id}` | Yes | any | Get flow details |
| POST | `/api/v1/flows` | Yes | admin | Create flow |
| PUT | `/api/v1/flows/{flow_id}` | Yes | admin | Update flow |
| DELETE | `/api/v1/flows/{flow_id}` | Yes | admin | Delete flow |
| POST | `/api/v1/flows/{flow_id}/start` | Yes | admin | Start flow |
| POST | `/api/v1/flows/{flow_id}/stop` | Yes | admin | Stop flow |
| POST | `/api/v1/flows/{flow_id}/restart` | Yes | admin | Restart flow |
| POST | `/api/v1/flows/{flow_id}/activate-input` | Yes | admin | Switch live input (switcher/redundancy) |
| PUT | `/api/v1/flows/{flow_id}/assembly` | Yes | admin | Hot-swap PID-bus assembly plan |
| POST | `/api/v1/flows/{flow_id}/outputs` | Yes | admin | Add output to flow |
| DELETE | `/api/v1/flows/{flow_id}/outputs/{output_id}` | Yes | admin | Remove output from flow |
| POST | `/api/v1/flows/{flow_id}/whip` | Per flow | any | WHIP: Accept WebRTC publisher (SDP offer → answer) |
| DELETE | `/api/v1/flows/{flow_id}/whip/{session_id}` | Per flow | any | WHIP: Disconnect publisher |
| POST | `/api/v1/flows/{flow_id}/whep` | Per flow | any | WHEP: Accept WebRTC viewer (SDP offer → answer) |
| DELETE | `/api/v1/flows/{flow_id}/whep/{session_id}` | Per flow | any | WHEP: Disconnect viewer |
| GET | `/api/v1/tunnels` | Yes | any | List all tunnels |
| GET | `/api/v1/tunnels/{id}` | Yes | any | Get tunnel status |
| POST | `/api/v1/tunnels` | Yes | admin | Create tunnel |
| DELETE | `/api/v1/tunnels/{id}` | Yes | admin | Delete tunnel |
| GET | `/api/v1/stats` | Yes | any | All statistics |
| GET | `/api/v1/stats/{flow_id}` | Yes | any | Single flow stats |
| GET | `/api/v1/config` | Yes | any | Get running config |
| PUT | `/api/v1/config` | Yes | admin | Replace entire config |
| POST | `/api/v1/config/reload` | Yes | admin | Reload config from disk |
| GET | `/api/v1/ptp` | Yes | any | Get PTP configuration + status |
| PUT | `/api/v1/ptp` | Yes | admin | Update PTP configuration |
| GET | `/api/v1/ws/stats` | Yes | any | WebSocket stats stream |
| GET | `/x-nmos/node/v1.3/` | No | - | NMOS IS-04: Node API root |
| GET | `/x-nmos/node/v1.3/self` | No | - | NMOS IS-04: Node resource |
| GET | `/x-nmos/node/v1.3/devices/` | No | - | NMOS IS-04: List devices |
| GET | `/x-nmos/node/v1.3/devices/{id}` | No | - | NMOS IS-04: Get device |
| GET | `/x-nmos/node/v1.3/sources/` | No | - | NMOS IS-04: List sources |
| GET | `/x-nmos/node/v1.3/sources/{id}` | No | - | NMOS IS-04: Get source |
| GET | `/x-nmos/node/v1.3/flows/` | No | - | NMOS IS-04: List flows |
| GET | `/x-nmos/node/v1.3/flows/{id}` | No | - | NMOS IS-04: Get flow |
| GET | `/x-nmos/node/v1.3/senders/` | No | - | NMOS IS-04: List senders |
| GET | `/x-nmos/node/v1.3/senders/{id}` | No | - | NMOS IS-04: Get sender |
| GET | `/x-nmos/node/v1.3/receivers/` | No | - | NMOS IS-04: List receivers |
| GET | `/x-nmos/node/v1.3/receivers/{id}` | No | - | NMOS IS-04: Get receiver |
| GET | `/x-nmos/connection/v1.1/single/senders/` | No | - | NMOS IS-05: List senders |
| GET | `/x-nmos/connection/v1.1/single/senders/{id}/staged` | No | - | NMOS IS-05: Get staged params |
| PATCH | `/x-nmos/connection/v1.1/single/senders/{id}/staged` | No | - | NMOS IS-05: Update staged + activate |
| GET | `/x-nmos/connection/v1.1/single/senders/{id}/active` | No | - | NMOS IS-05: Get active params |
| GET | `/x-nmos/connection/v1.1/single/senders/{id}/transporttype` | No | - | NMOS IS-05: Get transport type |
| GET | `/x-nmos/connection/v1.1/single/senders/{id}/constraints` | No | - | NMOS IS-05: Get constraints |
| GET | `/x-nmos/connection/v1.1/single/receivers/` | No | - | NMOS IS-05: List receivers |
| GET | `/x-nmos/connection/v1.1/single/receivers/{id}/staged` | No | - | NMOS IS-05: Get staged params |
| PATCH | `/x-nmos/connection/v1.1/single/receivers/{id}/staged` | No | - | NMOS IS-05: Update staged + activate |
| GET | `/x-nmos/connection/v1.1/single/receivers/{id}/active` | No | - | NMOS IS-05: Get active params |
| GET | `/x-nmos/connection/v1.1/single/receivers/{id}/transporttype` | No | - | NMOS IS-05: Get transport type |
| GET | `/x-nmos/connection/v1.1/single/receivers/{id}/constraints` | No | - | NMOS IS-05: Get constraints |
| GET | `/x-nmos/channelmapping/v1.0/` | No | - | NMOS IS-08: Channel mapping root |
| GET | `/x-nmos/channelmapping/v1.0/io` | No | - | NMOS IS-08: List inputs/outputs (ST 2110-30/-31 audio) |
| GET | `/x-nmos/channelmapping/v1.0/map/active` | No | - | NMOS IS-08: Active channel map (persisted to disk) |
| GET | `/x-nmos/channelmapping/v1.0/map/staged` | No | - | NMOS IS-08: Staged channel map (in-memory) |
| POST | `/x-nmos/channelmapping/v1.0/map/staged` | No | - | NMOS IS-08: Stage a new channel map (1024 outputs × 64 ch limit) |
| POST | `/x-nmos/channelmapping/v1.0/map/activate` | No | - | NMOS IS-08: Activate the staged map and persist |

The `admin` role is enforced twice on `/api/v1`: by a router layer that refuses every method other than `GET` / `HEAD` / `OPTIONS` to any other role, whichever route it reaches, and by the `RequireAdmin` extractor each write handler takes. NMOS and the WHIP/WHEP routes sit on routers of their own, outside that layer. A `monitor` token sending a method a path does not route gets 403 rather than 405. With auth off neither check applies, so the role distinction exists only on auth-enabled nodes. Up to and including v0.116.0 the extractor was the only check, and `POST /api/v1/tunnels`, `DELETE /api/v1/tunnels/{id}` and `PUT /api/v1/ptp` did not take it.

The four WHIP/WHEP rows exist only on a binary built with the default-on `webrtc` Cargo feature; on a `--no-default-features` build the routes are not registered at all. They enforce no role, and their auth is per flow. When the flow's WHIP input (for `/whip`) or WHEP output (for `/whep`) carries a `bearer_token`, the offer and the session `DELETE` alike take `Authorization: Bearer <that token>` and nothing else — no node JWT is needed beside it, and a JWT in its place is refused 401 with an empty body, whether `server.auth` is on or off. When it carries none, the node's rule applies: a valid JWT of any role with auth on, anyone with auth off. A `DELETE` on `/whip/{session_id}` ends only a WHIP session, and one on `/whep/{session_id}` only a WHEP session. Up to v0.118.0 the JWT was required whatever the flow carried, so a flow with its own token could not be used on an auth-enabled node, and the two `DELETE` routes checked no per-flow token.

## NMOS IS-04 / IS-05 / IS-08 (Phase 1)

### Multi-essence resources

ST 2110-30/-31 inputs are reported as `urn:x-nmos:format:audio` sources/flows/receivers; ST 2110-40 inputs are reported as `urn:x-nmos:format:data`. Older mux flows continue to report `urn:x-nmos:format:mux` so existing NMOS controllers see no behavioural change.

### BCP-004 receiver capabilities

Audio receivers (`InputConfig::St2110_30` / `St2110_31`) include a `caps` block with a `media_types` list and a `constraint_sets` list keyed by `urn:x-nmos:cap:format:*` URNs:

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

ST 2110-40 receivers advertise `media_types: ["video/smpte291"]`. Non-ST-2110 receivers continue to advertise the historical `video/MP2T` shape.

### PTP clock advertisement

When any flow on the node sets `clock_domain`, the IS-04 `/self` resource includes a single PTP clock entry (`name: "clk0"`, `ref_type: "ptp"`, `version: "IEEE1588-2008"`). Sources whose flow has `clock_domain` set reference this clock by name. The `locked` field is reported as `false` until live PTP integration lands; `FlowStats.ptp_state.lock_state` carries the real view.

### IS-08 audio channel mapping

The IS-08 endpoints expose every ST 2110-30/-31 audio input and output under `/io`. The active map is persisted to `<config_dir>/nmos_channel_map.json` (next to `config.json`) and reloaded on startup. The endpoints support the standard GET/POST-staged + POST-activate workflow (there is no PUT route). Bilbycast does not currently re-route channels internally — the map is a passthrough — but the endpoints exist so external NMOS controllers can stage and activate maps.

Bounds: at most 1024 outputs per map, at most 64 channels per output. A controller exceeding these limits receives a `413 PAYLOAD_TOO_LARGE` response.

### mDNS-SD discovery

On startup the edge registers `_nmos-node._tcp.local.` via the `mdns-sd` crate, naming the addresses the API server binds (`server.listen_addrs`, else `server.listen_addr`, after any `--bind` / `--bind-addrs` override): a `0.0.0.0` bind names every IPv4 address of every interface that is up, a `[::]` bind every IPv6 one except link-local, and any other address itself. A loopback bind, the default, keeps the record on loopback, where only this host sees it. See [mDNS-SD registration](/edge/nmos/#mdns-sd-registration). Failures (no multicast on the selected interface, daemon errors) are logged once and swallowed; flow startup is never blocked.
