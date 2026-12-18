---
title: Flow Assembly (PID Bus)
description: Build a fresh MPEG-TS — SPTS or MPTS — from elementary streams pulled off any of a flow's inputs. Per-PID routing, Essence selectors, pre-bus hitless, PCM/AES3 inputs via audio_encode, runtime hot-swap.
sidebar:
  order: 4
---

A bilbycast-edge flow normally forwards the bytes of its active input out to every output — a **passthrough** flow. Flow Assembly is the second mode: the flow **builds a fresh MPEG-TS from elementary streams pulled off any of its inputs** (video from input A, audio from input B, multi-program playout from N sources) and publishes that synthesised TS onto the same broadcast channel every output already consumes.

Every existing output type consumes the assembled TS unchanged — UDP, RTP (with or without 2022-1 FEC / 2022-7 hitless), SRT (incl. bonded / 2022-7), RIST (incl. ARQ), RTMP/RTMPS, HLS, CMAF / CMAF-LL, WebRTC WHIP/WHEP. There is no output-type gate: if a passthrough flow could reach it, an assembled flow can reach it.

Internally the mechanism is a per-flow **PID bus**: every referenced input demuxes its TS into `(input_id, source_pid) → ElementaryStream` entries on a lock-free bus, and an assembler subscribes to the slots named in the flow's `assembly` block.

## What problem it solves

| You want to… | Before | With Flow Assembly |
|---|---|---|
| Mix video from input A with audio from input B as one SPTS out | Required an external mux — the edge couldn't splice ES between inputs | `assembly.kind = spts` with two slots, one per input |
| Build an MPTS carrying Studio 1 + Studio 2 from different sources | Had to pre-mux upstream and ingest the finished MPTS | `assembly.kind = mpts`, two programs each with their own slots |
| Publish a single SPTS built from two redundant ingress legs | SMPTE 2022-7 at the transport layer only (RTP/SRT/RIST) | Pre-bus `Hitless` source — primary-preference with a 200 ms stall timer, or `mode: "seq_aware"` for wire-sequence dedup on RTP / RIST legs |
| Swap which PID / input feeds a given program's audio at runtime | Had to stop + restart the flow | `UpdateFlowAssembly` — unchanged slots keep running, PMT version bumps mod 32 |
| Operator-driven multi-cam switching with **unified output PIDs** — receivers don't re-tune | Switching meant new PMT versions and re-tuning at the receiver | `Switch` slot — N legs, one `out_pid`, the manager Switcher's Take flips legs and the assembler bumps PMT version + DI=1 so receivers stay locked |

Passthrough flows keep working exactly as before. `assembly = null` (or `assembly.kind = passthrough`) is the default, and existing configs are unaffected.

## Three operating modes — pick one per flow

A flow runs in one of three modes. All three coexist in the same edge build, all three reach every output type. Pick by the combination of `assembly.kind` and the slot source types you use.

| Mode | When to pick it | Output PIDs across an input switch | What the Switcher's `ActivateInput` does on the wire |
|---|---|---|---|
| **Passthrough** (`assembly = null` or `kind = "passthrough"`) | One input is "live" at a time and you want receivers to see whatever PIDs that input declared, byte-for-byte. | **Change** to whatever the new active input declared. Receivers see new PMT versions and re-tune. The edge's continuity fixer injects the new input's PSI with a bumped PMT version and sets DI to keep cutover seamless; the new input's CCs pass through, so the one CC jump per PID at the cut is left to the receiver and every later CC error is real loss. | Flips which input's bytes are forwarded. Classic broadcast switcher behaviour. |
| **Assembly without Switch slots** (`kind = "spts"`/`"mpts"`, slots use `pid` / `essence` / `hitless`) | You want a fresh PMT layout — unified output PIDs, e.g. always video on `0x100` — built from one input, or from a 2022-7-style redundant pair. Every input contributes ES simultaneously. | **Stay unified.** Each slot's `out_pid` is fixed by the assembly. | No-op for the data path. Every input contributes ES simultaneously regardless of which is "active". |
| **Assembly with Switch slots** (`kind = "spts"`/`"mpts"`, one or more slots use `switch`) | Operator-driven N-input switching with unified output PIDs — the Switcher's PGM/PVW/Take drives which input feeds the slot. All N legs, one an input, subscribe concurrently (warm), so cutover is instant. | **Stay unified.** The slot's `out_pid` is fixed; only the source leg flips. PMT version bumps mod 32 + DI=1 fires on the next PCR for the affected `out_pid` so receivers re-anchor STC without re-tuning. | Flips the active leg of every Switch slot whose leg list contains the named input. Slots without that input as a leg stay on their current leg. |

The three modes can be mixed within an MPTS — one program can carry explicit `pid` slots, another can use `hitless` for redundancy, a third can use `switch` for operator-driven multi-cam. PIDs always behave per the slot source type.

## Assembly kinds

| Kind | What it builds | Programs | PCR requirement |
|---|---|---|---|
| `passthrough` | No assembly. Forwards the active input's bytes. Runtime-equivalent to `assembly = null`. | Must be empty | None |
| `spts` | Single-program TS from selected ES slots. | Exactly one, of up to 33 streams ([Size limits](#size-limits--42-programs-33-streams-a-program)) | Flow-level *or* program-level `pcr_source` (program-level wins) |
| `mpts` | Multi-program TS, fresh PAT listing every program, one synthesised PMT per program. | One to 42, unique `program_number` per program, each of up to 33 streams ([Size limits](#size-limits--42-programs-33-streams-a-program)) | Every program needs an effective `pcr_source` (its own, or the flow-level fallback) |

## Minimal SPTS example — video from input A + audio from input B

```json
{
  "id": "mixed-feed",
  "name": "Mixed Feed",
  "input_ids": ["cam-a", "mic-b"],
  "output_ids": ["udp-out", "srt-out"],
  "assembly": {
    "kind": "spts",
    "pcr_source": { "input_id": "cam-a", "pid": 256 },
    "programs": [
      {
        "program_number": 1,
        "service_name": "Mixed",
        "pmt_pid": 4096,
        "streams": [
          { "source": { "type": "pid",     "input_id": "cam-a", "source_pid": 256 }, "out_pid": 256, "stream_type": 27, "label": "Video (cam A)" },
          { "source": { "type": "essence", "input_id": "mic-b", "kind": "audio"   }, "out_pid": 257, "stream_type": 15, "label": "Audio (mic B)" }
        ]
      }
    ]
  }
}
```

## Minimal MPTS example — two programs from three inputs

```json
"assembly": {
  "kind": "mpts",
  "pcr_source": { "input_id": "cam-a", "pid": 256 },
  "programs": [
    {
      "program_number": 1,
      "service_name": "Studio 1",
      "pmt_pid": 4096,
      "pcr_source": { "input_id": "cam-a", "pid": 256 },
      "streams": [
        { "source": { "type": "pid",     "input_id": "cam-a", "source_pid": 256 }, "out_pid": 256, "stream_type": 27 },
        { "source": { "type": "essence", "input_id": "mic-a", "kind": "audio" },   "out_pid": 257, "stream_type": 15 }
      ]
    },
    {
      "program_number": 2,
      "service_name": "Studio 2",
      "pmt_pid": 4112,
      "pcr_source": { "input_id": "cam-b", "pid": 256 },
      "streams": [
        { "source": { "type": "pid", "input_id": "cam-b", "source_pid": 256 }, "out_pid": 272, "stream_type": 36 },
        { "source": { "type": "pid", "input_id": "cam-b", "source_pid": 257 }, "out_pid": 273, "stream_type": 15 }
      ]
    }
  ]
}
```

## Slot sources — where the bytes come from

Every slot in a program's `streams[]` picks its source from one of four variants:

- **`"pid"`** — explicit PID off a named input: `{ "type": "pid", "input_id": "...", "source_pid": 256 }`. Use when the operator knows the exact upstream PID (from the input's live PSI catalogue, or a written spec).
- **`"essence"`** — first elementary stream of a given kind off a named input: `{ "type": "essence", "input_id": "...", "kind": "video" | "audio" | "subtitle" | "data" }`. Useful when the upstream is single-program and the operator just wants "its video" / "its audio" without binding to a specific PID. Resolves at flow start against the input's PSI catalogue, and re-resolves on every `UpdateFlowAssembly`.
- **`"hitless"`** — pre-bus merger of a redundant leg pair, primary-preference by default: `{ "type": "hitless", "primary": { <pid|essence> }, "backup": { <pid|essence> } }`. A merger task subscribes to both legs and forwards the primary verbatim; if no primary packet arrives for 200 ms it flips to the backup, and the first primary packet to arrive after that flips it straight back. Config validation accepts a `pid` or `essence` leg (and rejects a nested Hitless), but the runtime resolves `pid` legs only — an `essence` leg fails flow bring-up with a Critical `pid_bus_hitless_leg_not_pid`. An edge after v0.119.0 refuses an `essence` leg with that code on every route that writes an assembly ([Validation rules](#validation-rules)); a `config.json` that already holds one still loads, and that flow alone fails its start.
- **`"switch"`** — operator-driven N-input switch (1..=64 legs): `{ "type": "switch", "legs": [ { "type": "pid"|"essence", "input_id": "...", ... } ], "initial_input_id": "..." }`. Its legs subscribe concurrently (warm) so cutover is instant; the assembler forwards bytes only from the leg whose `input_id` matches the flow's currently-active input. A Take names an input, not a leg, so a slot has one leg an input. Of two or more legs on one input, an edge after v0.119.0 forwards only the first in `legs` and raises a Warning `pid_bus_switch_legs_share_input` at the flow's start and at a plan swap that brings such a slot; the routes that write an assembly refuse a slot that brings them, with that code ([Validation rules](#validation-rules)). Up to v0.119.0 every leg on that input went out on the slot's `out_pid` at once, two streams interleaved under one PID. The Switcher's `ActivateInput` (PGM/PVW/Take) flips every Switch slot whose leg list contains the named input — slots without that input as a leg are silent. **Output PIDs stay unified across switches** (the slot's fixed `out_pid`); PMT version bumps mod 32 and DI=1 fires on the next PCR for that `out_pid` so receivers stay locked without re-tuning. The active leg survives flow restart via `flow.active_input_id`; if the saved active input is no longer in the leg list, the slot silently falls back to `initial_input_id`.

The `hitless` slot source takes a `mode`. The default, `primary_preference`, is arrival-timing failover: forward the primary verbatim, flip to the backup once the stall timer expires. `seq_aware` is true SMPTE 2022-7 — the merger dedups and gap-fills against the upstream wire sequence number carried on each leg's packets, switching sub-frame instead of after a stall.

`seq_aware` needs both legs to resolve to inputs that stamp an upstream sequence number, and today that means **RTP and RIST inputs only** — SRT, UDP, bonded, WebRTC and the synthetic inputs carry none — with no ingress transcode, `program_number`, `pid_overrides` or `pid_map`, and either owned by an assembled flow or set `passthrough_clock: true`. Any other leg is refused (`hitless_seq_aware_leg_unsequenced`) on config save, on a hot swap, and on any flow create or update, input update or `add_input` that would leave one — and, after v0.116.0, on creating an input that a slot already names as a leg (a flow can name a leg not yet defined), which up to and including v0.116.0 was created and caught only by the merger's run-time fallback to primary preference. A whole config that carries such a slot has it switched to `primary_preference` with a Warning instead of being refused.

Each leg's receive hold (an RTP leg's de-jitter setpoint or `ingress_delay_ms`, plus its own `redundancy.path_differential_ms`; a RIST leg's `buffer_ms`) sets how far one leg may lag the other before the merger takes it for a moved stream. A running merger follows the hold each leg's input last started with, whichever flow owns it, so an edit to a hosted leg's input reaches the slot as soon as its host flow applies it, and a plan swap that leaves the slot alone keeps its merger. Up to and including v0.116.0 the holds were read from the config only when the slot's flow started or swapped its plan, so a hosted leg's edit waited for the next of those, and a plan swap after a `tuning.ingress_dejitter_ms` push — which running RTP inputs do not take until they restart — could restart the slot's merger on air. The edge advertises the `hitless_2022_7` capability when the mode is available, but no manager surface exposes it yet — today it is reachable only by editing the config JSON.

| Field | Applies to | Range | Default | What it does |
|---|---|---|---|---|
| `mode` | both | `primary_preference` \| `seq_aware` | `primary_preference` | Failover algorithm. |
| `stall_ms` | `primary_preference` | `20..=5000` ms | 200 | How long with no primary packet before the merger flips to the backup. Ignored in `seq_aware`. |
| `path_differential_ms` | `seq_aware` | `5..=2000` ms | **none** | Skew-accommodation buffer. Set it and the merger holds every packet this long after first arrival before releasing it in sequence order — the slower leg gets its full window and a single-leg loss inside it is filled hitlessly. Omit it and the merger runs dedup-only: lower latency, no asymmetric-path protection. |
| `reorder_window` | `seq_aware` | multiple of 64 in `64..=4096` | 1024 | Gap-fill window in sequence numbers: a datagram one leg lost is filled from the other while the gap is within this many of the newest. Refused on a `primary_preference` slot. |

For dual-leg dedup on legs the bus cannot sequence — SRT, UDP, bonded — use the input's own SMPTE 2022-7 `redundancy` block instead: RTP, SRT and RIST inputs each carry one, and assembly sits on top of that unchanged.

### Switch slot example — three-camera multi-cam bus on a single video PID

```json
{
  "out_pid": 256,
  "stream_type": 27,
  "source": {
    "type": "switch",
    "legs": [
      { "type": "essence", "input_id": "cam-a", "kind": "video" },
      { "type": "essence", "input_id": "cam-b", "kind": "video" },
      { "type": "essence", "input_id": "cam-c", "kind": "video" }
    ],
    "initial_input_id": "cam-a",
    "splice_mode": "pes_aligned",
    "splice_budget_ms": 2000
  }
}
```

To drive it from the [Live Switcher](/manager/switcher/), build a preset for each camera with a single `activate_input` action (target this flow + the camera's input id) and Take. Receivers stay locked through every cut — the output PID is always `0x100` regardless of which camera is live. Hitless and Switch slots can coexist in the same assembly (e.g. one Hitless slot for an auto-failover audio pair plus one Switch slot for the multi-cam video bus).

### A Take of another codec is refused

The slot's PMT names one `stream_type` whichever leg is on air, so every leg must carry that codec. An edge after v0.119.0 judges a Take before anything moves. Where a Switch slot the Take would move has a leg on the input whose stream, by that input's PMT, carries another codec than the slot's PMT names, the whole Take is refused: nothing switches, a pending PES-aligned splice goes on as it was, and a Warning `pid_bus_take_stream_type_mismatch` names the slot and both codecs. `activate_input` answers with that code on `command_ack.error_code`, and `POST /api/v1/flows/{flow_id}/activate-input` answers `409` with the text ending `(pid_bus_take_stream_type_mismatch)`. Give the slot legs of one codec, or Take an input whose leg carries the slot's.

- The `stream_type` is compared byte for byte, so MPEG-1 audio (`0x03`) and MPEG-2 audio (`0x04`) are two codecs, as are MPEG-1 and MPEG-2 video (`0x01`, `0x02`).
- A DVB private stream (`0x06`) is known by its descriptors: as a teletext or subtitling service where they name one, else as the audio codec they name. DVB AC-3, E-AC-3 and AAC-LATM under `0x06` match `0x81`, `0x87` and `0x11`. A text service never matches an audio codec.
- A leg whose input's PMT has not been read yet, and a private stream whose descriptors name no codec, are not judged. An input that joined the running flow is judged by its own PMT.

Up to v0.119.0 such a Take went through, and receivers were fed a codec the PMT did not name. A Take the flow's assembler does not answer within 3 s is refused too, with nothing switched: Warning `pid_bus_assembler_unresponsive` (`awaiting: "take"`), a `500` on REST. Up to v0.119.0 such a Take was acked as made, the flow's active input moved, and it was lost if the assembler's queue was full.

**`pid_bus_switch_slot` capability:** the manager UI's Switch source-type option in the Node Bus Matrix is gated on the edge advertising this capability. Older edges hide the option; the operator gets the same Pid / Essence / Hitless choices they always had.

### Splice strategy — `splice_mode`

Each Switch slot picks how `ActivateInput` lands on the wire:

| `splice_mode` | What happens on Take | When to pick it |
|---|---|---|
| `pmt_bump` *(default)* | PMT version bumps mod 32 and DI=1 is armed on the next PCR for the slot's `out_pid`. Receivers re-acquire if the two sources are independent encoders of the same content. Backwards-compatible default — every pre-PES-Switch flow gets this. | When the two legs are unrelated programs (different content) or when receivers are known-tolerant. |
| `pes_aligned` | Hold the outbound stream at the from-leg's last fully-emitted PES boundary, wait up to `splice_budget_ms` for the to-leg to produce a clean access-unit boundary, then concatenate. Audio splices wait for the next PUSI=1 PES with a monotonically-past PTS; video splices additionally require an H.264 / HEVC IDR. On budget exhaustion the path falls back to `pmt_bump` and emits `pes_splice_timeout`. | When both legs are coherent content (multi-cam program feeds, redundant encodes of the same source) and the receivers must stay glitch-free. The two inputs must run on [one clock](#clock-check-on-a-programs-inputs): between any others the Take is a `pmt_bump` cut. |

`splice_budget_ms` defaults to 200 ms for audio and 2000 ms for video (≈ one typical broadcast GoP). Range `20..=5000`.

While a splice waits on the slot that carries the program's PCR, the program stays on the clock of the leg on air. On an edge after v0.119.0 the PCRs in the packets of that leg the splice drops still go out, alone, as adaptation-field-only packets on the slot's `out_pid`, until the commit; from the commit the new leg's PCRs go out, the first with `discontinuity_indicator`. Up to v0.119.0 they were dropped with the rest, so where the leg carried its PCR on the slot's own PID the program's `PCR_PID` carried no PCR from the end of the old leg's last whole access unit to the commit, up to the splice budget. A PCR the edge carries from a PID of its own ([below](#a-pcr-on-a-pid-of-its-own)) went on throughout, on any release.

**Codec-parameter sentinels** (PES-aligned only): the edge snapshots the from-leg's codec parameters (AAC AudioSpecificConfig — profile / sample rate / channel config — for `stream_type` `0x0F` ADTS and `0x11` LATM; H.264 SPS — profile / level / chroma / bit-depth / resolution — for `0x1B`; HEVC SPS — same fields — for `0x24`) on each access-unit boundary, and parses the to-leg's first commit-eligible PES. On mismatch the splice **refuses** and the assembler falls back to `pmt_bump` with a structured Warning `pes_splice_codec_param_mismatch` event carrying both A and B's full parameter sets — instead of producing inaudible / undecodable output. Either side `None` (no parseable header) is fail-safe — the splice commits on PTS / IDR alone.

### Per-switch override — `splice_mode_override`

`POST /api/v1/flows/{flow_id}/activate-input` (and the manager-proxied `POST /api/v1/nodes/{id}/flows/{flow_id}/activate-input`) accepts an optional `splice_mode_override: "pmt_bump" | "pes_aligned"`. The override beats every Switch slot's config-time `splice_mode` for **this one switch only** — the persisted assembly is untouched. Useful for an emergency "force PMT-bump on a Take we don't care about hand-holding" or "force PES-aligned for the one shot that matters". The manager Switcher preset editor surfaces this as a `splice: default | force PMT-bump | force PES-aligned` dropdown per preset action.

## PCR rules

- **SPTS** — exactly one PCR reference is required. Either set `assembly.pcr_source` at the top of the assembly, or set `pcr_source` on the one program. If both are set, program-level wins. The referenced `(input_id, pid)` must resolve to a concrete slot (or an Essence slot's input) inside the program, otherwise the flow fails to start with `pid_bus_pcr_source_unresolved`. A source whose PCR rides a PID of its own needs no slot for that PID: name the slot that is to carry the program's PCR (the video, usually), and the PCR on the PID the input's PMT names goes out on that slot's `out_pid` ([below](#a-pcr-on-a-pid-of-its-own)).
- **MPTS** — every program needs an effective PCR, whether from its own `pcr_source` or from the flow-level fallback. Validation catches a program with neither at config-save time. Per-program PCR enforces the H.222.0 rule that a program's `PCR_PID` must be one of its own ES PIDs.
- The chosen PCR rides onto the assembled TS in its slot's packets; the synthesised PMT's `PCR_PID` field points at the corresponding slot's `out_pid`.
- A program whose ES goes out for 1 s with no PCR on its `PCR_PID` (judged across two 1 s scans, so a source coming back is not reported between its first ES and its first PCR) raises a Warning `pid_bus_program_no_pcr` once an episode, naming where its input's PMT has the PCR, cleared by Info `pid_bus_program_pcr_restored` at the next PCR there — not while a Take or a swap holds the program for its new leg's PCR, which have events of their own. Up to v0.118.0 such a program went out with no event.

### A PCR on a PID of its own

Many encoders and most broadcast muxes send the PCR on a PID no slot reads. Where the PMT of the input that lists the slot's PID names another PID as its PCR PID, an edge after v0.118.0 (capability `pid_bus_pcr_feed`) reads that PID as well and sends each PCR there, with its `discontinuity_indicator` and nothing else of the packet, as an adaptation-field-only packet on the `out_pid` of the slot that carries the program's PCR. The program's `PCR_PID` stays what it was, so the PAT and PMT do not change and the [size limits](#size-limits--42-programs-33-streams-a-program) are untouched. It does so for each leg of a Switch slot and sends the PCR of the leg on air, so a Take carries the new leg's clock with it, and a Take or a swap waits for that PCR as it would on the slot's own PID.

- Where the slot's own PID carries the PCR as well, that goes out as it always did, and the PID the PMT names only once the slot's own have stopped for 200 ms — not both (the first PCR after a swap onto such an input may be the PMT's PID's, the slot's own taking over from their first).
- The edge follows the input's PMT as it reads it: one first read after the flow's start or a swap, or one that moves the PCR, is followed within 100 ms. An input that starts again is read afresh. On an edge after v0.119.0 the assembled flow reads it from then on: another flow's input once that flow starts it again, and an input that joins the running flow (`add_input`, or an `update_flow` / `update_config` that adds it or swaps an edited one in place) as it joins, so the PCR on a PID of its own is carried ahead of a Take to it. Up to v0.119.0 the assembled flow went on from the PMT it had read before, none for an input that joined, until its next plan swap or restart.
- **An input-host flow's input that regenerates its clock** (no `passthrough_clock: true`) and carries PCRs on the slot's PID as well does not go out right: the host's clock rewriter regenerates the PCR only on the PID the PMT names and moves the timestamps of every PES onto its master clock, so the slot's own PCRs, which are the ones that go out, stay on the source clock under timestamps on another. Set `passthrough_clock: true` on that input. An input the assembled flow owns itself is not affected.

Up to v0.118.0 such a program went out with no PCR at all, and a swap to such an input did not wait for one; a slot on the PCR PID, of `stream_type` 6, named as the program's `pcr_source`, was the way round it, and still works.

## Input requirements — what can feed the bus

Every input referenced by any slot must either already produce MPEG-TS on the broadcast channel, or be configured so the runtime can wrap it into TS before publishing to the bus.

**Inputs that produce TS natively (always eligible):**
SRT, UDP, RTP (with `is_raw_ts: true`), RIST, RTMP (after the built-in FLV→TS muxer), RTSP, WebRTC WHIP/WHEP, ST 2110-20, ST 2110-23, Bonded, TestPattern, `media_player`, `replay`, `sdi`, `mxl_video`, and `mosaic` (the multiviewer wall canvas, on `multiviewer` builds).

**PCM / AES3 inputs that become TS when `audio_encode` is set on the input:**

| Input | Eligible `audio_encode.codec` |
|---|---|
| ST 2110-30 (L16 / L24 PCM) | `aac_lc`, `he_aac_v1`, `he_aac_v2`, `s302m` |
| `rtp_audio` (RFC 3551 PCM over RTP) | `aac_lc`, `he_aac_v1`, `he_aac_v2`, `s302m` |
| ST 2110-31 (AES3 transparent — Dolby E, etc.) | `s302m` only (the 337M sub-frames ride through the 302M wrap bit-for-bit) |

Without `audio_encode` set, an assembly referencing one of these three inputs fails bring-up with `pid_bus_spts_input_needs_audio_encode`.

`mxl_audio` (Float32 PCM) has the same shape — the eligibility gate counts it as a TS carrier only when `audio_encode` is set — with two caveats. The MXL audio ingest does not yet encode or republish. With `audio_encode` set the input is admitted onto the bus and then publishes nothing at all — no event, no error — so a slot pointed at one stays silent. (Without it the input task does raise a Warning `mxl_audio_no_encode_set` at startup, but by then the assembly has already been refused at bring-up.) And an `mxl_audio` input with no `audio_encode` reports `pid_bus_spts_non_ts_input`, not `pid_bus_spts_input_needs_audio_encode` — only the three inputs in the table above raise the latter.

**Inputs with no current path to TS:** ST 2110-40 and `mxl_anc` (both RFC 8331 ancillary data) — wrapping ANC into TS is deferred; referencing one emits `pid_bus_spts_non_ts_input`.

**Codec support on the decoded-ES cache:** `aac_lc`, `he_aac_v1`, `he_aac_v2`, `s302m`. `mp2` and `ac3` parse and validate successfully but fail loudly at flow bring-up with `pid_bus_audio_encode_codec_not_supported_on_input` until the matching muxer wrappers land.

## Runtime behaviour

- The assembler subscribes to the per-ES bus (`(input_id, source_pid) → EsPacket`), rewrites each 188-byte TS packet's PID to the configured `out_pid`, stamps a per-out-PID monotonic continuity counter, bundles 7 TS packets into MTU-safe 1316-byte RTP packets, and publishes them onto the flow's existing broadcast channel — exactly where a passthrough forwarder would.
- PAT and PMT are **synthesised on a 100 ms cadence**. When the PAT set changes, `PAT.version_number` bumps mod 32. When a program's slot composition, `pcr_source`, `program_number` or `pmt_pid` changes, that program's `PMT.version_number` bumps mod 32. Both counters advance monotonically across swaps to avoid phantom-version collisions, and a program that goes and comes back does not start over. The PAT and each PMT go out in one TS packet, which caps an assembly at 42 programs and a program at 33 streams ([Size limits](#size-limits--42-programs-33-streams-a-program)).
- Each slot's ES_info descriptor loop is **copied through** from its source PMT, re-resolved per input from the live PSI catalogue on every PSI tick. Only a whitelist survives — registration `0x05`, ISO-639 language `0x0A`, stream identifier `0x52`, teletext `0x56`, subtitling `0x59`, DVB AC-3 `0x6A`, E-AC-3 `0x7A`, DTS `0x7B`, AAC `0x7C`, extension `0x7F`; CA and network-private tags are stripped, because the assembled mux is not the source mux. A change to a slot's descriptor set bumps that program's `PMT.version_number`. The PMT is emitted as a single TS packet (`section_length` ≤ 180), so descriptor loops are admitted greedily in slot order and any slot whose loop would overflow emits `es_info_length = 0` rather than splitting the section.
- PCR rides onto the TS in the referenced slot's source packets. An output that has had one program since the flow started has it regenerated, together with the PES timestamps. One of several programs, and one that has had several since the flow started, has it as the source sent it.
- A 10 ms safety-net flush keeps partially-filled bundles shipping during sparse periods (audio-only idle, keyframe gaps) so downstream sockets never see multi-second silence.
- Backpressure: slot fan-ins are `broadcast::Receiver<EsPacket>`. Slow consumers drop rather than stall the demuxer — the same lock-free, never-block-the-data-path discipline used everywhere else in the edge.

## Hot-swap — `UpdateFlowAssembly`

The assembly plan is hot-swappable. A manager `UpdateFlowAssembly` WS command — or a direct `PUT /api/v1/flows/{flow_id}/assembly` REST call on the edge — replaces the running plan without tearing the flow down:

- What the swap does not edit plays on as it was, wherever the new plan has it. A slot is known by its `out_pid`, a program by its slots or its `program_number`. A program that only changes its place in the plan, or has programs dropped or added around it, keeps its PMT version; its Switch slots stay on the leg a Take put them on, a pending PES-aligned splice goes on, and its Hitless slots keep their merger. One that is only renumbered keeps all of that but the PMT version, which bumps. Up to v0.117.0 a swap that moved a program put its Switch slots back on their initial leg.
- A slot that keeps its source keeps its bus fan-in task: **no packet gap**, unless it is new to a program that waits for a PCR (below), from another program or on another `out_pid`. The fan-in of a source no slot reads any more is cancelled: the packets it had queued go out first, on the plan before, and nothing of it after.
- A Switch slot keeps the leg it is on as long as it has it. One that is new to its program starts where the program's other Switch slots are, if it has that leg, and otherwise on its initial one. One from another program is new to it too, unless the program has no Switch slot of its own from before the swap: there the Switch slots from one other program keep the legs they are on.
- Per-program `PMT.version_number` bumps for any program whose composition, PCR source, number or PMT PID changed. `PAT.version_number` bumps when the list of programs changed (added, removed, renumbered, reordered, or moved to another PMT PID).
- The next PCR of a slot that plays another source, and of one the program's PCR moves to, carries `discontinuity_indicator`. So does the next PCR of the program that was there when a swap first gives a one-program output a second one: the edge regenerates the clock of an output of one program, and from that swap until the flow restarts each program goes out on its source's clock.
- PSI is re-emitted immediately on swap so receivers see the new PMT before any packet lands on a new `out_pid`.
- **A program whose PCR the swap takes to another input waits for that input's first PCR** on the slot that carries the program's, normally for less than one PCR interval: what the swap takes to another clock, or adds to the program, goes out only from then on. A slot of the program that stays on its input, or goes to one known to share its clock, plays on without a gap (an audio slot while only the video moves). A Hitless slot stays with both legs on the inputs they were on; otherwise it is judged by the leg on air, and by its primary once the swap gives it another leg.
- **There is no such wait** between inputs known to share a clock, to another PID of the same input (an input counts as one clock), or when the slot that carries the PCR keeps its input and only others move, unless the program still waits for a PCR from a Take or an earlier swap. Another flow's input has no known clock, so every swap that takes the PCR to or from one waits, a Node Bus Swap included.
- **There is no wait for a PCR that is not to come.** Where the PMTs of the input that list the slot's PID name another PID as the PCR PID, an edge after v0.118.0 carries the PCR from there ([A PCR on a PID of its own](#a-pcr-on-a-pid-of-its-own)) and the swap waits for it as for one on the slot's own PID. Where they name no PCR PID, the program goes out without a PCR at once, with a Warning `pid_bus_swap_no_pcr`. Where the edge has not read the PMT, or the PCR does not come where the PMT puts it, what waits goes out 2 s after the first packet that was held, with the same Warning; on an edge after v0.119.0, a PMT first read after the swap to name no PCR PID (an input-host flow's input that started after the swap) ends the wait at the next PSI tick, within 100 ms, with the same Warning. Up to v0.118.0 a PCR on a PID the program did not carry was never waited for: the program went out without one, with that Warning.
- The new assembly is persisted to `config.json` only after the swap succeeds. A no-op swap (incoming plan deserialises byte-equal to current) is a silent short-circuit (a plan past the [size limits](#size-limits--42-programs-33-streams-a-program) is refused `pid_bus_psi_too_large` even then).
- **Transitions across the passthrough boundary (passthrough ↔ spts/mpts) are rejected.** Those require a full `UpdateFlow` round-trip because the plumbing on the flow changes (bus + assembler spawn vs. direct broadcast).
- **A cross-input `pcr_source` change is rejected while the flow's master clock is genlocked to it** (`source_pcr_pll` / `contribution`). The PLL sampler and the fallback watcher pin that input at flow start and cannot re-key in place, so the swap fails with Critical `pid_bus_pcr_source_change_requires_restart` (`details = { old_input_id, new_input_id, master_clock_kind }`). Re-issue the edit as a full `UpdateFlow` (restart), or set `master_clock.kind = "wallclock"` on the flow to make it hot-retargetable. Under wallclock / PTP / audio-master the re-point hot-swaps normally — the pinned `pcr_source` then only decides which slot *carries* PCR. Moving to a different PID **within the same input** always hot-swaps.

## Input-host flows — sharing an input across the node

A flow can declare `output_ids: []` (no consumers) so its only job is to **own an input and host it on the node's elementary-stream bus** for sibling flows to subscribe to. The pattern has no special config — the engine just notices that another flow's assembly references one of its inputs and shares the underlying demuxer via refcount.

When to use it:

- A single ingress feeds N downstream contribution / distribution flows on the same edge — host the ingress once, let the assembled outputs subscribe instead of opening N parallel decoders.
- A "compliance-only" recording stays on its own flow with no outputs but its input is the source of truth that a separate live-egress flow assembles from.
- Mixed bilbycast-edge installs running on cloud infra where the same upstream SRT contribution feeds a redaction pod, a public distribution pod, and a compliance recorder — only one decoder runs.

The shared-demuxer refcount is managed by the engine. The host, a passthrough flow, runs no demuxer of its own, so each assembled flow holds the input's demuxer while its plan reads the input: taken at the flow's start and by every plan swap that brings the input (a Node Bus Swap, a `bus_route`, an assembly edit over REST or WS), let go by the swap whose plan no longer reads it and by the flow's stop. On an edge after v0.119.0 it is also taken each time the host starts the input, as below. A Switch slot's legs and a Hitless slot's two legs are held alike. Up to v0.118.0 only a flow's start took it, and not for a Hitless slot's legs, so a plan swapped onto an input-host flow's input stayed dark.

When the host flow stops while sibling assemblies still reference its inputs, the node-wide ES bus keeps the channel armed (it is append-only) and the affected slots go quiet: each latches a Warning `pid_bus_slot_stalled` after ~5 s with no ES — structured `{ input_id, source_pid, program_number, out_pid, seconds_since_data }` — so the operator sees why the assembled output went silent, and an Info `pid_bus_slot_recovered` clears the latch when packets resume. (The scan runs only on continuous-media `stream_type`s, with a 10 s grace after assembler start, so sparse essences never raise a false alarm. `pid_bus_slot_source_closed` is not about the host: an input's bus channel stays open for the life of the node, so the event fires only where a Hitless slot's merger output closes under its slot, which a restart of the assembled flow itself brings back.)

On an edge after v0.119.0 the slots come back by themselves when the host runs the input again: the host's start ends the demuxer of the input's run before, which the siblings held, and every running flow whose plan still reads the input takes the new one, with the input's PSI catalogue, so the slots resume with no swap (`pid_bus_slot_recovered`). Starting the host helps only where it had stopped: a stall on a running host's input (a caller that never connected, a `source_pid` that matches nothing, a dead Switch leg) is not cured by restarting the host, which the `pid_bus_slot_stalled` text says: `(if the input is another flow's and that flow has stopped, once it starts again)`. At boot, and on `PUT /api/v1/config`, `POST /api/v1/config/reload` and WS `update_config`, a flow that owns an input another flow's assembly reads starts ahead of that flow (where flows read each other's inputs in a cycle, one of them starts first). An assembled flow started before its host fails its start on an Essence slot on the host's input, and where that input is its `pcr_source`, its PCR sampler reads the flow's own output instead. Up to v0.119.0 a passthrough host's restart left the siblings' slots dark, as did a boot that started a sibling listed in `config.json` ahead of its host (flows started in config order), until a plan swap that still read the input or a restart of the sibling. A host that is itself an assembled flow runs the input's demuxer again at its restart, and its siblings' slots recover with no step.

Cross-flow references are scoped to the same node. To share across nodes, use one of the IP transports (SRT, RIST, RTP, ST 2110) explicitly.

## Clock check on a program's inputs

A program that played two inputs on different clocks at the same time would carry time bases that drift apart. At flow start and on every plan swap the edge refuses a program in which two slots can: the flow does not start, or the swap does not apply, with a Critical `pid_bus_master_clock_mismatch` event. Its details name the two slots, the input and clock each would play, and in `take_input_id` the input whose Take would bring them together (`null` when they start together).

The legs of a Switch slot are alternatives, so they may be on different clocks. What counts is what a Take leaves on air: a Take to `x` moves every Switch slot with a leg on `x` and leaves the others. A program can switch between two encoders when all its slots are Switch slots with legs on both and start on the same one. It is refused when a slot stays behind: a slot pinned to one of the legs, a Hitless slot, a slot on another flow's input, or a Switch slot without that leg.

A Take between two clocks is a `pmt_bump` cut; `pes_aligned` on the slot or on the Take raises Warning `pes_splice_degraded` with reason `independent_clocks`. The program waits for the new input's first PCR on the slot that carries the program's PCR, normally one PCR interval: on that leg's PID or, after v0.118.0, on the PID the input's PMT names as its PCR PID where that is another, which goes out on the slot's `out_pid` ([A PCR on a PID of its own](#a-pcr-on-a-pid-of-its-own)). Up to v0.118.0 each leg of that slot had to be the PID its input sends its PCR on. An input that sends no PCR there leaves the program off air until the next Take, or a plan swap that takes the program's PCR to another input, and after 2 s raises Warning `pid_bus_take_no_pcr`. A plan swap that takes the program's PCR to an input not known to share a clock holds what it takes there the same way, for at most 2 s ([Hot-swap](#hot-swap--updateflowassembly)).

An input whose PMT names no PCR PID (`PCR_PID` `0x1FFF`) has no PCR to wait for. On an edge after v0.119.0 a Take to it holds nothing: the program goes out at once without a PCR, which Warning `pid_bus_program_no_pcr` (`pcr_pid: null`) reports a second or two later. A wait for a PCR ends the same way at the next PSI tick once the input's PMT is read to name none, and a wait the program already has ends when a Take puts such an input on air — for a `pes_aligned` splice at its commit, or at the cut it falls back to, the leg before staying on air, and held, until then. An input that joined the running flow (`add_input`, `update_flow`, `update_config`) is read by its PMT as it joins, so the same holds for it. Up to v0.119.0 a Take to such an input held the program off air until the next Take or plan swap.

The identity is the PTP domain for ST 2110 and MXL inputs, the host clock for WebRTC inputs, and the input itself for every other type, so two SRT inputs never match. Programs of one MPTS are judged apart from each other. Only the flow's own inputs have a known clock: a Hitless slot, and a slot or leg whose input belongs to another flow, is judged only beside a slot that would change clock while it stays. `add_input` of an input the running assembly already has a Switch leg on is refused the same way when a Take to it would mix clocks. So, on an edge after v0.119.0, is such an input that an `update_flow` or `update_config` adds to the running flow: the command applies and saves the rest of the edit, leaves that input out of the saved flow, and fails with `pid_bus_master_clock_mismatch` on `command_ack.error_code`. Up to v0.119.0 it saved the input as a member and acked success, the flow ran without it, and its next start refused the whole flow.

Up to v0.117.0 every leg of a Switch slot was compared as if all played at once, so a program switching between two ordinary inputs did not start.

## Interaction with output-level PID remap (`pid_map`)

The assembly owns the PID layout of the TS it produces — every slot's `out_pid`, every program's `pmt_pid`, whichever slot got selected as PCR. An output's `pid_map` applies **after** the assembly on the way out, so the same assembled PID layout can be published and then re-labelled per output if an external downstream has hard-coded PID expectations. Prefer picking the right `out_pid` in the assembly directly — `pid_map` is an escape hatch for downstream constraints you can't change.

## Monitoring

A running assembled flow exposes:

- **Flow-card badge** in the manager UI — `SPTS ASSEMBLED` / `MPTS ASSEMBLED` (cyan).
- **Assembled Output section** on the flow card — one sub-table per program listing each slot's `out_pid`, `stream_type`, resolved kind, source label (or `Hitless(A/B)`), live bitrate, packets, CC errors, PCR discontinuity counters from `FlowStats.per_es[]`.
- **Per-output PCR trust** — `p50 / p99` columns on the Outputs table, fed by `OutputStats.pcr_trust`. The sampler records `|ΔPCR_µs − Δwall_µs|` on successful sends of PCR-bearing TS packets into a rotating 4096-sample reservoir and exposes p50 / p95 / p99 / max.
- **Flow-rollup PCR trust** — `FlowStats.pcr_trust_flow` (Samples, p50 / p95 / p99 / Max, window-p95) rendered at the bottom of the flow card.
- **Events** — most `pid_bus_*` codes and the `pes_splice_*` ones ride as events at mixed severity (the rest are only on a `command_ack` or in a config check's message): Critical for bring-up and hot-swap refusals, Warning for runtime degradation and refused Takes (`pid_bus_slot_stalled`, `pid_bus_stream_type_mismatch`, `pid_bus_pid_cap_reached`, `pid_bus_switch_legs_share_input`, `pid_bus_take_stream_type_mismatch`, `pid_bus_take_no_pcr`, `pid_bus_swap_no_pcr`, `pid_bus_program_no_pcr`, `pes_splice_degraded`, `pes_splice_timeout`, `pes_splice_codec_param_mismatch`), Info for recovery (`pid_bus_slot_recovered`, `pid_bus_program_pcr_restored`, `pes_splice_completed`). Each carries structured `details` (`error_code`, `input_id`, `input_type`, `program_number`, …) so the manager UI can highlight the offending field on Create/Update modals without parsing the error string. See [Events & Alarms — PID bus / Flow Assembly](/edge/events-and-alarms/).

## Validation rules

All enforced at config-save time (plus belt-and-braces checks at flow bring-up). None of these can slip past to runtime through a route that writes the config. The last two are also refused only there: a `config.json` that already holds such a plan still loads, as each says:

- `passthrough` must have empty `programs` and no `pcr_source`.
- `spts` must have exactly one program.
- `mpts` must have at least one program; all `program_number` values unique, all `pmt_pid` values unique.
- Every referenced `input_id` must name an input in the node's top-level `inputs` array — **not** necessarily one of this flow's own `input_ids`. Cross-flow references are legal; that is exactly what the Node Bus Matrix authors. An id that exists nowhere on the node is rejected on a whole-config push, but the `UpdateFlowAssembly` / `PUT /api/v1/flows/{flow_id}/assembly` hot-swap path does not re-run that node-wide existence check. A `pid` slot pointed at an input that exists nowhere simply stays silent (and latches `pid_bus_slot_stalled` after 5 s); an `essence` slot fails the swap after the 3 s resolution window with Critical `pid_bus_essence_no_catalogue`.
- `program_number` must be `> 0` (0 is reserved for the NIT).
- `pmt_pid` and every `out_pid` must be in `0x0010..=0x1FFE` (reserved PIDs and the NULL PID are refused).
- Every `out_pid` must be unique in the transport stream, across its programs, and must not equal any program's `pmt_pid`.
- `service_name` ≤ 128 chars; slot `label` ≤ 256 chars.
- SPTS: flow-level `pcr_source` or the one program's `pcr_source` must be set.
- MPTS: every program's effective `pcr_source` (own or flow-level fallback) must be set.
- When `pcr_source` resolves concretely, it must hit one of that program's slots (Pid match) or one of its Essence-slot inputs.
- Hitless nested inside another Hitless is rejected.
- **Switch slot rules:** `legs.length` in `1..=64`; no two legs may share identity (`(input_id, source_pid)` for `pid` legs, `(input_id, kind)` for `essence` legs); `initial_input_id` must match at least one leg's `input_id`; when every leg is `essence`-typed, all `kind` values must agree; Switch nested inside Hitless is rejected; Switch nested inside Switch is type-system impossible.
- Non-TS inputs without a valid `audio_encode` are rejected at flow bring-up with a specific `pid_bus_*` error code.
- At most **42 programs** in an assembly and **33 streams** in a program, refused `pid_bus_psi_too_large` (below).
- **Three plans the engine cannot play**, refused by an edge after v0.119.0 with their codes, by the same routes and on the same terms as `pid_bus_psi_too_large` (below), the message ending with the code:
  - a Hitless slot with an `essence` leg (`pid_bus_hitless_leg_not_pid`);
  - a Switch slot with two or more legs on one input (`pid_bus_switch_legs_share_input`), since a Take names an input, not a leg. Judged slot by slot over the plan the flow holds: a slot it holds already, with the same legs in the same order on the same program and `out_pid`, is not refused, so a swap or an edit that re-points another slot goes through;
  - a program whose `pcr_source` names an input it reads only as a Hitless slot's leg (`pid_bus_pcr_source_unresolved`): a Hitless slot carries its merger's output, so the PCR source resolves to no slot.

  Up to v0.119.0 a create, an edit and a whole config saved all three; a plan swap took the second, and refused the first and third only once it built the plan, with a Critical event of that code and the flow left on its old plan. Config load still takes them: a flow `config.json` holds with one of the first and third is refused at its start with a Critical event of that code, and one with the second starts, sends only the first leg on that input and raises Warning `pid_bus_switch_legs_share_input`.

## Size limits — 42 programs, 33 streams a program

The assembler sends the PAT and each PMT in one TS packet, so a section must fit the 180 bytes that leaves (188 less the 4-byte header, the pointer field and the 3 bytes ahead of `section_length`):

- **42 programs** in an assembly (`kind = "mpts"`): the PAT holds 4 bytes a program.
- **33 streams** in a program: its PMT holds 5 bytes a stream. A descriptor a stream carries through from its source is kept only while the PMT still fits; the assembler writes none of its own.

An assembly past either is refused `pid_bus_psi_too_large`, naming the program count or the program and its stream count, before anything is saved, acked or started. `POST /api/v1/flows`, `PUT /api/v1/flows/{flow_id}/assembly` and the manager's `create_flow` and `update_flow_assembly` always judge it (on `command_ack.error_code` for the WS commands). `PUT /api/v1/flows/{flow_id}`, `PUT /api/v1/config` and the manager's `update_flow` and `update_config` judge only a plan the edit adds or changes: a flow they hold unchanged is taken, so such a flow can still be renamed or disabled without being fixed first. A `config.json` that already holds such a flow still loads and the node starts; that flow alone is refused at its start, with a Critical `pid_bus_psi_too_large` event, and every other flow starts. The manager refuses the same plans itself before sending them, in the edge's words ([Node Bus Matrix — Size limits](/manager/node-bus/#size-limits--42-programs-33-slots-a-program)).

Such a flow never sent a picture: up to v0.118.0 every route took the plan, the assembler's thread panicked writing past the packet, and the flow showed as running with nothing on its outputs. No upgrade order follows from the change.

## Related

- **[Node Bus Matrix](/manager/node-bus/)** — the manager-side three-pane authoring surface for the node-wide ES bus. Replaces the per-flow assembly form. Click-to-wire + drag-and-drop, pending-state diffing, salvo export to a Switcher preset.
- **[Live Switcher](/manager/switcher/)** — the PGM/PVW director console that drives `ActivateInput` across flows. Drives Switch-slot active legs in assembled flows in addition to its legacy passthrough behaviour.
- **[MPTS → SPTS filtering](/edge/configuration/#mpts--spts-filtering)** — the simpler story: forward an upstream MPTS verbatim and optionally down-select a single program per output. Complementary to Flow Assembly — assembly builds *fresh* TS from elementary streams; filtering re-packs an existing TS.
- **[Events & Alarms](/edge/events-and-alarms/)** — the `pid_bus_*` error code reference (including the Switch-slot codes and `pes_splice_*` events).
- **[Hot Input Switching](/edge/overview/)** — format-agnostic zero-gap cutover between a flow's inputs, via `TsContinuityFixer`, for passthrough flows.
