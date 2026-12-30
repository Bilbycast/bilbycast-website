---
title: Supported Protocols
description: Complete protocol reference for bilbycast-edge — all input and output protocols.
sidebar:
  order: 2
---

## Overview

bilbycast-edge is a media gateway supporting multiple transport protocols for professional broadcast and streaming workflows.

Optional audio and video codec paths ship as Cargo features. The default build enables `fdk-aac` (in-process AAC via Fraunhofer FDK AAC) and `media-codecs` (FFmpeg libavcodec/libswscale for in-process video decode + JPEG encode + Opus/MP2/AC-3 audio encode). H.264/HEVC video encoding requires a video-encoder feature — `video-encoder-x264` (GPL), `video-encoder-x265` (GPL), `video-encoder-nvenc` (NVIDIA), `video-encoder-qsv` (Intel), or `video-encoder-vaapi`; the `*-full` release channel bundles all five (plus the matching HW decoders). The full video-encode reference, per-codec defaults, and licence breakdown live in `bilbycast-edge/docs/transcoding.md` in the repo.

## Input Protocols

### RTP (SMPTE ST 2022-2)
- **Direction:** Input
- **Transport:** UDP unicast or multicast, IPv4 and IPv6
- **Payload:** MPEG-2 Transport Stream in RTP per SMPTE ST 2022-2
- **Features:**
  - SMPTE 2022-1 FEC decode (column + row parity); a single-leg input publishes only the repairs that arrive ahead of what it has already published, a 2022-7 input with `path_differential_ms` releases every repair in order
  - IGMP/MLD multicast group join with interface selection
  - Source IP allow-list filtering (RP 2129 C5)
  - RTP payload type filtering (RP 2129 U4)
  - Per-flow ingress rate limiting (RP 2129 C7)
  - DSCP/QoS marking on egress (RP 2129 C10)
  - VSF TR-07 mode: auto-detects JPEG XS streams

### UDP (Raw MPEG-TS)
- **Direction:** Input
- **Transport:** UDP unicast or multicast, IPv4 and IPv6
- **Payload:** Raw MPEG-TS datagrams (no RTP headers required)
- **Features:**
  - Accepts any UDP datagram (no RTP v2 header filtering)
  - IGMP/MLD multicast group join with interface selection
  - Compatible with OBS, ffmpeg `udp://` output, srt-live-transmit, VLC

### SRT (Secure Reliable Transport)
- **Direction:** Input
- **Transport:** UDP with ARQ retransmission
- **Modes:** Caller, Listener, Rendezvous
- **Features:**
  - AES-128/192/256 encryption (AES-CTR default, AES-GCM authenticated encryption selectable via `crypto_mode`)
  - Stream ID access control (`stream_id`, max 512 chars per SRT spec; supports `#!::r=name,m=mode,u=user` structured format)
  - FEC (Forward Error Correction) via `packet_filter` — XOR-based row/column parity, staircase layout, ARQ integration modes (`always`/`onreq`/`never`), wire-compatible with libsrt v1.5.7
  - Configurable latency buffer (symmetric or asymmetric receiver/sender latency)
  - Retransmission bandwidth capping (Token Bucket shaper via `max_rexmit_bw`)
  - SMPTE 2022-7 hitless redundancy merge (dual-leg input). Each leg is accepted or dialled on its own and re-acquired about 1 s after a loss while the other carries, so either leg alone keeps the input on air; the merger starts afresh only when both are down. Optional `redundancy.path_differential_ms` (5–2000 ms) holds each packet and releases in sequence order, as on the RTP input, so a leg running ahead with a hole is merged in order while its lead stays within the hold and under 1024 packets — see [SMPTE 2022-7 SRT Redundancy](/edge/configuration/#smpte-2022-7-srt-redundancy)
  - Automatic reconnection
  - **Payload format auto-detection** — RTP/TS (SMPTE ST 2022-2, an RTP version 2 header) or raw TS (at least 188 bytes starting with the 0x47 sync byte), settled once, on the first datagram that can tell, and kept across reconnects; a 2022-7 pair settles once for the pair, afresh only after both legs are lost. A datagram made only of NULL-PID (0x1FFF) packets — a sender's idle keepalive, raw TS whatever framing the media takes — cannot tell, so until the format is settled such datagrams are dropped, uncounted. Data that is neither RTP nor TS is taken for raw TS. A single-socket input (listener, caller or bonded) re-settles after 50 datagrams in a row clearly in the other framing, with the Warning `srt_payload_format_changed`, so it follows a sender that changes framing; a 2022-7 pair is not rechecked. Up to and including v0.116.0 the first settle held for the input's life, and a keepalive arriving first settled raw TS, so every RTP datagram after it was published with its RTP header inside the TS
  - **`transport_mode: "audio_302m"`** (deferred — see [Audio Gateway — Limitations](/edge/audio-gateway/#limitations-and-deferred-items)): demux SMPTE 302M LPCM-in-MPEG-TS from `ffmpeg -c:a s302m`, `srt-live-transmit`, or hardware encoders, and republish as RTP audio packets onto the broadcast channel

### RIST (VSF TR-06-1 Simple Profile)
- **Direction:** Input and Output
- **Transport:** UDP with RTCP NACK-driven retransmission
- **Implementation:** `bilbycast-rist`, a two-crate workspace (`rist-protocol` + `rist-transport`). Wire-verified against librist 0.2.11 `ristsender` / `ristreceiver`
- **Features:**
  - Reliable RTP over UDP with RTCP NACK retransmission, RTT echo, SDES, and NTP-aligned RTP timestamps
  - Dynamic RTCP source-address learning so receivers work through NAT
  - SMPTE 2022-7 bonding handled in the protocol layer (not just at the broadcast channel)
  - MPTS passthrough or per-output MPTS→SPTS filter via `program_number`
  - Optional `audio_encode` on the TS (same codec matrix as SRT / UDP / RTP)
  - Optional `video_encode` on the TS (same encoders as SRT / UDP / RTP)
  - Optional output `delay` block (`fixed`, `target_ms`, `target_frames`)

### `rtp_audio` (RFC 3551 PCM over RTP, no PTP)
- **Direction:** Input and Output
- **Transport:** UDP unicast or multicast, IPv4 and IPv6
- **Payload:** Big-endian L16 or L24 PCM in standard RFC 3551 RTP
- **Why it exists:** Wire-identical to SMPTE ST 2110-30 but with relaxed
  constraints — sample rates 32 / 44.1 / 48 / 88.2 / 96 kHz, no PTP
  requirement, no RFC 7273 timing reference, no NMOS `clock_domain`
  advertising. Use this for radio contribution feeds over the public
  internet, talkback between studios that don't share a PTP fabric, and
  ffmpeg / OBS / GStreamer interop where ST 2110-30's PTP assumption
  is overkill.
- **Features:**
  - Same `transcode` block as ST 2110-30 outputs (sample-rate / bit-depth
    / channel routing — see [Audio Gateway](/edge/audio-gateway/))
  - SMPTE 2022-7 dual-leg redundancy
  - Source IP allow-list filtering
  - **Output also supports** `transport_mode: "audio_302m"` to wrap the
    audio as SMPTE 302M-in-MPEG-TS inside RFC 2250 RTP/MP2T (PT 33)
    — useful for hardware decoders that consume MPEG-TS over RTP

### Bonded (multi-path aggregation)
- **Direction:** Input and Output
- **Transport:** N heterogeneous aggregation legs over UDP or QUIC
  (RFC 9221 DATAGRAM), chosen per-leg. (RIST is unidirectional at the
  bond layer, so it is not selectable as an aggregation leg.)
- **Payload:** Any bytes — MPEG-TS, RTP, or raw — framed inside a 12-byte
  bond header with a 32-bit sequence across all paths
- **Scheduler:** `adaptive` default (walks H.264/HEVC NAL units and
  duplicates IDR frames across the two best paths, *and* discovers each
  leg's usable capacity so the split tracks measured bandwidth),
  `media_aware` (legacy RTT-only split), `weighted_rtt`, or `round_robin`
- **Why it exists:** Carrier-grade path aggregation for broadcast — the
  capability typically sold as a dedicated bonded-cellular encoder or
  SD-WAN bonding appliance, built directly into the edge. Outperforms
  per-protocol bonding (SRT groups, RIST 2022-7) on mixed-link
  heterogeneous scenarios, with frame-accurate failover via IDR
  duplication rather than stream-wide doubling
- **Features:**
  - NACK-driven ARQ over a 32-bit sequence space with per-path retransmit
    targeting
  - Reassembly buffer with configurable `hold_ms` for late-arrival
    tolerance
  - Per-path keepalives → live RTT, jitter, loss, throughput stats
    exposed through the manager UI and Prometheus
  - QUIC paths negotiate ALPN `bilbycast-bond` (self-signed dev mode
    and production PEM mode both supported)
  - Output-side MTU-fit re-chunking via an optional `path_mtu` knob
    (default 1500, range 576–9000): the bonded output re-chunks
    outbound TS at 188-byte boundaries into datagrams that fit the
    smallest leg's IP path MTU after all per-datagram overhead, so no
    leg emits an IP-fragmented datagram. Essential on cellular CGNAT
    bearers that silently drop fragments and black-hole PMTU discovery
    — set it to the measured MTU (e.g. ~1000 B → 4 × 188 = 752 B
    datagrams). Sender-side only; the receiver reassembles regardless
    of datagram size. See [Multi-Path Bonding](/edge/bonding/)
  - `program_number` filter on the output side for MPTS → SPTS
    down-selection before bonding
- **When not to use it:** Use libsrt socket groups for two SRT legs to
  the same receiver, RIST SMPTE 2022-7 for two RIST legs. Bonded is
  the universal option for N ≥ 2 heterogeneous links carrying any
  inner protocol — see [Multi-Path Bonding](/edge/bonding/) for the
  full reference.

### Synthetic / local inputs (`test_pattern`, `media_player`, `replay`, `mosaic`)
- **Direction:** Input
- **`test_pattern`** — a synthetic colour-bar / test-raster generator (optional
  screen-ID text, tone/beep ident, A/V-sync sweep) muxed as a paced MPEG-TS.
  No external source needed — handy for standing up and validating a flow.
- **`media_player`** (default `media-codecs` build) — replays a playlist of
  local assets (TS / MP4 / MOV / still image) from the edge media
  library as a paced fresh MPEG-TS: `loop_playback`, `shuffle`, optional
  `paced_bitrate_bps` (TS only), and optional MPTS→SPTS `program_number`.
- **`replay`** (default-on `replay` feature) — plays a recorded clip or
  recording back into a flow as a fresh input, driven by the replay
  command channel (cue / play / scrub). See [Replay](/edge/replay/).
- **`mosaic`** (`multiviewer` feature — off in a plain `cargo build`, on in all
  three release artefacts) — the one input type that *consumes other
  node-local inputs*. It composites their video onto a single canvas
  (`width` / `height` / `fps` / `video_bitrate_kbps` / `codec` plus a `tiles`
  list) and republishes the result as a paced MPEG-TS, so a multiviewer wall
  is an ordinary flow source and reaches any output the edge already has.
  Because the flow bus carries TS, the canvas has to be encoded — a build
  without a `video-encoder-*` feature does not advertise `mv-compositor` and
  the manager hides the surface. See [Multiviewer](/edge/multiviewer/).

## Output Protocols

### RTP (SMPTE ST 2022-2)
- **Direction:** Output
- **Transport:** UDP unicast or multicast
- **Payload:** RTP-wrapped MPEG-TS packets, under the output's own SSRC and contiguous sequence numbers, seven TS packets (1328 bytes) to a datagram, single-leg and 2022-7 alike, whatever the flow's framing or datagram sizes, with the RTP timestamp kept on one timeline across a Take (a step back, or forward by more than 10 s, continues from the last timestamp sent); up to and including v0.116.0 an RTP-framed flow was re-wrapped datagram for datagram, so its short datagrams went out short with no FEC, and a 2022-7 output forwarded an RTP-framed flow's upstream headers, so a downstream 2022-7 merge of two edges' relays of one source could key on the upstream numbers; such a pair no longer merges — see [The RTP header it sends](/edge/configuration/#rtp-output)
- **Features:**
  - SMPTE 2022-1 FEC encode (column + row parity over the datagrams as sent; bilbycast `BCFE` framing on the media port, read by a bilbycast `fec_decode` input, not by third-party 2022-1 decoders; columns and rows 0-7 only, so at most `8 x 8` is fully protected — see [FEC configuration](/edge/configuration/#smpte-2022-1-fec-configuration))
  - DSCP/QoS marking (default: 46 Expedited Forwarding)
  - Multicast with interface selection
  - **MPTS passthrough** (default) or optional MPTS→SPTS program filter via `program_number`

### UDP (Raw MPEG-TS)
- **Direction:** Output
- **Transport:** UDP unicast or multicast
- **Payload:** Raw MPEG-TS datagrams (7×188 = 1316 bytes, no RTP headers)
- **Features:**
  - Strips RTP headers when input is RTP-wrapped
  - TS sync detection and packet alignment
  - DSCP/QoS marking
  - Compatible with ffplay, VLC, multicast distribution
  - **MPTS passthrough** (default) or optional MPTS→SPTS program filter via `program_number`
  - **`transport_mode: "audio_302m"`**: when the upstream input is an audio
    essence, run the per-output transcode + SMPTE 302M packetizer +
    TsMuxer pipeline and emit 7×188-byte MPEG-TS chunks containing
    48 kHz LPCM (16/20/24 bit, 2/4/6/8 channels) as plain UDP datagrams.
    Useful for legacy hardware decoders that consume raw MPEG-TS over
    UDP. Mutually exclusive with `program_number`. See
    [Audio Gateway](/edge/audio-gateway/) for the full pipeline.

### SRT (Secure Reliable Transport)
- **Direction:** Output
- **Modes:** Caller, Listener, Rendezvous
- **Features:**
  - AES encryption (AES-CTR or AES-GCM via `crypto_mode`)
  - Stream ID access control (`stream_id`, max 512 chars; callers send during handshake, listeners filter)
  - FEC (Forward Error Correction) via `packet_filter` — same capabilities as SRT input
  - Asymmetric latency support (independent receiver/sender latency)
  - Retransmission bandwidth capping (Token Bucket shaper)
  - SMPTE 2022-7 hitless redundancy duplication (dual-leg output); each leg is accepted or dialled on its own, never gives up, and is re-acquired about 1 s after a loss while the other carries
  - Non-blocking mpsc bridge prevents TCP backpressure from affecting other outputs
  - Automatic reconnection; an output that transcodes starts each new connection on the live programme, its transcode chain and CBR padder reset and its video encoder reopened, so a re-joining receiver gets no TS or PCR jump left over from the last connection
  - Sends each packet in the framing it reached the flow in (an RTP input's with its RTP header, raw TS as raw TS; raw TS whenever the output transcodes); a flow carries one framing whichever input is on air, so the output does too. An RTP datagram larger than one 1316-byte live message (an RTP/UDP sender's seven-packet, 1328-byte datagram) makes the output number the stream itself: from then on every RTP datagram goes out as datagrams of up to six TS packets under the output's own SSRC and contiguous numbers. Up to and including v0.116.0 such a datagram was cut into 1316 bytes and a 12-byte tail with no RTP header. The flow's idle keepalive — seven NULL-PID packets, raw TS, published while the active input is silent — goes out only once the last media datagram this output sent was raw TS: never into an RTP-framed stream, and not before the first media datagram. SRT keeps the connection up with its own transport keepalive meanwhile. Up to and including v0.116.0 the keepalive went out whatever the framing. See [Framing and the flow's keepalive](/edge/configuration/#srt-output)
  - **MPTS passthrough** (default) or optional MPTS→SPTS program filter via `program_number`
  - **`transport_mode: "audio_302m"`**: when the upstream input is an
    audio essence, run the per-output transcode (force 48 kHz, even
    channels, 16/20/24-bit) + SMPTE 302M packetizer + TsMuxer (BSSD
    registration descriptor in PMT) + 1316-byte chunk bundling
    pipeline. Interoperable with `ffmpeg -c:a s302m`,
    `srt-live-transmit`, and broadcast hardware decoders that expect
    302M LPCM in MPEG-TS over SRT. Mutually exclusive with
    `packet_filter`, `program_number`, and 2022-7 redundancy. See
    [Audio Gateway](/edge/audio-gateway/) for the full pipeline,
    interop tests, and worked use cases.

### RTMP/RTMPS
- **Direction:** Input (publish) and Output (publish)
- **Transport:** TCP (RTMP); TLS over TCP (RTMPS) on the output only
- **Use case:** Delivering to Twitch, YouTube Live, Facebook Live; ingesting from OBS, Wirecast, ffmpeg
- **Features:**
  - Native RTMP protocol implementation (handshake, chunking, AMF0)
  - Demuxes H.264 and AAC from MPEG-2 TS, muxes into FLV
  - Automatic AVC sequence header (SPS/PPS) and AAC config generation
  - Reconnection with configurable delay and max attempts
  - Non-blocking: uses mpsc bridge pattern, never blocks other outputs
  - **MPTS-aware:** on an MPTS input, selects program by `program_number` or (default) locks onto the lowest-numbered program in the PAT
  - **Audio track:** the program's first audio stream RTMP can publish — without `audio_encode`, the first AAC stream, which it passes through, ahead of one it would have to re-encode — unless `audio_encode.source_audio_pid` pins another. RTMP publishes AAC, and MP2 / AC-3 / E-AC-3 / AAC-LATM re-encoded through `audio_encode` — never AC-4 or Opus-in-TS, and on a build without `media-codecs` only AAC. A pin it cannot use falls back with the Warning `audio_source_pid_not_found`; a program with no audio stream RTMP can publish raises the Warning `audio_codec_unpublishable`. Up to and including v0.116.0 the output took the first audio stream whatever its codec and ignored the pin. See [Which audio track an RTMP, CMAF, WebRTC or HLS output takes](/edge/audio-gateway/#which-audio-track-an-rtmp-cmaf-webrtc-or-hls-output-takes)
  - **Optional `audio_encode` block (Phase B):** re-encodes audio so the operator can normalise bitrate / sample rate / channel count or upgrade to HE-AAC v1/v2 (`aac_lc`, `he_aac_v1`, `he_aac_v2`). With the default `fdk-aac` feature, AAC codecs encode in-process via FDK AAC (no ffmpeg needed). Same-codec passthrough fast path skips both decoder and encoder when the source is already AAC-LC and no overrides are set. Outputs without `audio_encode` keep working without ffmpeg installed. Re-encoded AAC, and `silent_fallback` silence, goes out as raw access units (AACPacketType 1), the encoder's ADTS header removed as a passed-through frame's is, and the sequence header names the format that header does — for HE-AAC its core (24 kHz for a 48 kHz output, and v2's mono core), SBR / PS signalled implicitly. Up to and including v0.116.0 every re-encoded tag carried its 7-byte ADTS header, which GStreamer's faad refused, and an HE-AAC sequence header named the output rate. The same-codec fast path now applies to an AAC-LC source only: an HE-AAC source, whose ADTS header names AAC-LC too, is re-encoded to the AAC-LC the block asks for (up to and including v0.116.0 it went out as HE-AAC). See [Audio Gateway — `audio_encode`](/edge/audio-gateway/#the-audio_encode-block--compressed-audio-egress-rtmp--hls--webrtc).
  - **AAC layouts and configuration changes:** a PCE-signalled source (channel configuration 0, ISDB-T 1seg) gets a sequence header carrying its program_config_element, copied from the first frame that has one, and its audio is held back until then (Warning `aac_channel_layout_missing` after 5 s without one); a 7.1 target is announced as channel configuration 0 with its layout; a source whose AAC configuration changes mid-connection gets a new sequence header with its first frame; and an AAC source wider than stereo is re-encoded through the channel stage. Up to and including v0.116.0 the header named channel configuration 0 with no layout (undecodable), the first configuration held for the whole connection, and a wider or PCE-signalled source was refused by a re-encode with only a log line. See [AAC layouts, wider sources and configuration changes](/edge/audio-gateway/#aac-layouts-wider-sources-and-configuration-changes)
  - **Optional `video_encode` block:** H.264 targets emit classic FLV; HEVC targets emit Enhanced RTMP v2 extended VideoTagHeader (`hvc1` FourCC, hvcC assembled from the encoder's extradata). RTMP HEVC passthrough (no `video_encode`) also rides the E-RTMP path, with hvcC built from the demuxer's cached VPS/SPS/PPS.
  - **Decode order on a B-frame source (passthrough):** each FLV tag goes out at its picture's decode time (the PES DTS) with its composition time (PTS − DTS) — in the AVC tag's SI24 field, and for HEVC as an Enhanced-RTMP `CodedFrames` tag (a picture presenting at its decode time goes out as `CodedFramesX`), as OBS / x264 and FFmpeg publish. Up to and including v0.116.0 every picture was tagged at its PTS with composition time 0, so the tags stepped back at each reordered picture. A re-encode (`video_encode`) runs without B-frames and writes composition time 0.
- **Limitations:**
  - RTMPS uses the `tls` feature (enabled by default). The server's certificate must be valid for the URL's host and come from a public certificate authority; the port is 443 unless the URL names one. A server that takes plain RTMP, another edge's RTMP input included, needs an `rtmp://` URL.
  - **Up to v0.119.0 an `rtmps://` output was not encrypted.** It opened a plain connection, on port 1935 by default. A server that takes RTMPS only refused it, and one that also takes plain RTMP on that port was sent the stream key and the media in clear. Replace a stream key that went out that way.
  - Single-program by spec — only one program can be published per output.

### HLS Egress
- **Direction:** Output only
- **Transport:** HTTP PUT/POST over TCP
- **Use case:** YouTube HLS ingest (supports HEVC/HDR content)
- **Features:**
  - Segments MPEG-2 TS data into time-bounded chunks
  - Generates rolling M3U8 playlist
  - Configurable segment duration (0.5-10 seconds)
  - Optional Bearer token authentication
  - Async HTTP upload, non-blocking to other outputs
  - **MPTS passthrough** (default) or optional MPTS→SPTS program filter via `program_number` — filtered segments carry a rewritten single-program TS
  - **Optional `audio_encode` block (Phase B):** each segment is re-encoded with the configured audio codec and re-muxed back into MPEG-TS in-process (video PIDs pass through unchanged). Allowed codecs: `aac_lc`, `he_aac_v1`, `he_aac_v2`, `mp2`, `ac3`. AAC codecs use the in-process FDK AAC encoder (default `fdk-aac` feature); MP2 / AC-3 use in-process libavcodec on the default `media-codecs` build, with an ffmpeg subprocess fallback when the feature is disabled. The remux re-encodes the last audio stream it can decode unless `audio_encode.source_audio_pid` pins another it can decode; a pin it cannot use falls back with the Warning `audio_source_pid_not_found`. Up to and including v0.116.0 it ignored the pin. The ffmpeg-subprocess fallback still takes ffmpeg's own choice of stream.
- **Limitations:**
  - Output only. Segment-based transport inherently adds 1-4 seconds of latency.
  - Uses a minimal built-in HTTP client (not a full HTTP/2 client).

### CMAF / CMAF-LL
- **Direction:** Output only
- **Transport:** HTTP(S) PUT to an ingest endpoint
- **Use case:** OTT distribution to CDNs that accept fragmented MP4 (CloudFront, Akamai, Fastly, bespoke origins) with simultaneous HLS (Apple) and MPEG-DASH (Widevine/PlayReady) player reach, low-latency live, and DRM-protected streams.
- **Implementation:** hand-rolled ISO-BMFF box writer (no MP4 crate dependency) in `engine/cmaf/`. Sibling of the HLS output with fragmented MP4 segments instead of TS.
- **Features:**
  - **Dual manifests:** emits `.m3u8` (HLS) and `.mpd` (DASH) off the same CMAF segment set — operators reach Apple and DASH players with a single push. `manifests` is a subset of `["hls", "dash"]` (default both).
  - **Standard CMAF:** whole-segment HTTP PUT — target `segment_duration_secs` (1.0-10.0, default 2.0), rolling playlist of `max_segments` (1-30, default 5).
  - **Time-based DVR window:** `dvr_window_secs` (float, >= 1.0) supersedes `max_segments` — the playlist length is derived as `ceil(dvr_window_secs / segment_duration_secs)`, so the window stays the duration you asked for if the segment length changes. Refused above 21600 derived entries (every viewer refetches the whole playlist each segment). The window slides: it advertises only what the origin still holds, so size origin retention to match or clients will seek to evicted segments.
  - **Low-latency CMAF (LL-CMAF):** `low_latency: true` enables chunked-transfer PUT + `#EXT-X-PART` in HLS and DASH `availabilityTimeOffset`. Chunk cadence set by `chunk_duration_ms` (100-2000, default 500). Sub-second end-to-end latency on a well-tuned CDN.
  - **Video passthrough or re-encode:** H.264 and HEVC source streams ride unchanged by default. Setting `video_encode` forces a `VideoDecoder` → `VideoEncoder` pipeline (x264/x265/NVENC, same schema as other outputs); segments still cut on IDR, and the re-encoder pins a 60-frame GoP unless you set `video_encode.gop_size` yourself — it is not derived from `segment_duration_secs`, so set both if you want them to line up. `video_encode.codec` must name an explicit backend (`x264`, `x265`, `h264_nvenc`, `hevc_nvenc`, `h264_qsv`, `hevc_qsv`, `h264_vaapi`, `hevc_vaapi`, `h264_rkmpp`, `hevc_rkmpp`) — the `*_auto` aliases every TS output accepts are refused at validation, because the CMAF re-encoder does not resolve them. HEVC output is DASH-only — HLS fMP4 HEVC (`hvc1`) playback support varies by client, so prefer `manifests: ["dash"]` when encoding to HEVC.
  - **HEVC `hvc1`/`hev1` signalling:** DASH MPD carries the codec FourCC in the `<Representation codecs="...">` attribute; iOS Safari compatibility drives `hvc1` by default.
  - **Audio passthrough or re-encode:** AAC sources ride unchanged by default. Setting `audio_encode` runs the decode → optional `transcode` → re-encode pipeline with the AAC family only (`aac_lc`, `he_aac_v1`, `he_aac_v2`). MP2, AC-3, and Opus are not valid for CMAF.
  - **Re-encoded AAC:** raw access units, the track's `esds` naming what the encoder's ADTS header does (for HE-AAC its core); a PCE-signalled source's track waits for its program_config_element, and a passthrough source whose AAC configuration changes raises `aac_config_changed` — see [Which paths carry audio](/edge/cmaf/#which-paths-carry-audio)
  - **Audio track:** chosen as on RTMP — the program's first audio stream CMAF can publish, unless `audio_encode.source_audio_pid` pins another. It cannot publish AC-4 or Opus-in-TS (or anything but AAC on a build without `media-codecs`); when the program carries nothing else, the output raises the Warning `audio_codec_unpublishable` once per episode. Up to and including v0.116.0 it took the first audio stream whatever its codec, ignored the pin, and published no audio without a word
  - **ClearKey CENC encryption** (ISO/IEC 23001-7 Common Encryption). Two schemes:
    - **`cenc`** — AES-CTR. Widevine and PlayReady standard. Pairs with DASH for the broadest DRM reach.
    - **`cbcs`** — AES-CBC with 1:9 pattern. FairPlay / Apple standard. Pairs with HLS for iOS / tvOS.
  - **DRM bring-your-own:** the edge emits a W3C EME ClearKey `pssh` box automatically; operators can additionally supply pre-built Widevine, PlayReady, and FairPlay `pssh` boxes via `encryption.pssh_boxes` and the edge copies them verbatim into the init segment's `moov`. Commercial DRM license servers are operator-managed (not part of bilbycast).
  - **Subsample encryption** keeps video NAL prefixes and parameter sets in the clear (first ~32 bytes per NAL), encrypts the rest. `senc`/`saio`/`saiz` boxes per segment.
  - **Optional Bearer auth** on uploads via `auth_token`.
  - **Scrub-preview thumbnail track:** an optional `thumbnails` block (`interval_secs` 1-30 default 2, `frames_per_sheet` 1-200 default 20, `width` 64-640 default 160, `height` 36-360 default 90) publishes sprite sheets plus a WebVTT index beside the media, so a browser player can show a picture while the operator drags the scrub bar. It rides the broadcast as a sibling subscriber and can never stall the output. Needs the default-on `replay` feature, which owns the frame capture — a build without it runs the output and warns rather than silently publishing nothing. Validation refuses a sheet over 4096 px on either axis, and refuses `interval_secs x frames_per_sheet` greater than or equal to the playlist window (`dvr_window_secs` when set, otherwise `max_segments x segment_duration_secs`): a sheet is only published once it is full, so a longer lag than the window means no sheet ever describes a segment the playlist still lists. Note what that implies for the defaults — 2 s x 20 frames is 40 s of lag against a 10 s default playlist, so a thumbnail track in practice comes with a `dvr_window_secs` long enough to cover it.
  - **MPTS filtering:** optional `program_number` selector filters an MPTS input to a single program before segmenting.
  - **Never blocks the broadcast subscriber:** all codec work runs in `tokio::task::block_in_place`; the LL-CMAF chunked upload uses a bounded `mpsc(8)` with drop-on-full semantics so a slow CDN can't back-pressure the rest of the flow.
- **Limitations:**
  - Output only — bilbycast-edge does not ingest its own CMAF output (the playback side is any compliant HLS or DASH player).
  - HLS fMP4 HEVC clients are inconsistent; re-encoding to HEVC → HLS typically fails on older Apple devices. Recommended: `manifests: ["dash"]` when re-encoding HEVC, or stick to H.264 when serving HLS.
  - `transcode` requires `audio_encode` to be set — it has no effect on passthrough audio and is rejected at validation.
  - On passthrough, segments start on the source's own random-access points: an IDR, an HEVC IRAP and, after v0.118.0, an H.264 intra picture carrying a recovery point of count 0 — an IDR-less DVB feed's, which up to v0.118.0 published `init.mp4` and no segment. The source must emit one at least every `segment_duration_secs`, and a passthrough output with none for max(10 s, three segments) raises Warning `cmaf_no_random_access`. A source with none at all (an intra-refresh encoder) needs `video_encode`. After v0.118.0 a segment no random-access point closes is closed at 60 s or 48 MiB and the source's video dropped until its next random-access point, and an input switch publishes nothing of the new source before its first one. See [CMAF segment boundaries](/edge/cmaf/#segment-boundaries-and-target-duration) and [After an input switch](/edge/cmaf/#after-an-input-switch).
  - `encryption` and `low_latency: true` are mutually exclusive. The chunked LL path writes no `senc` / `saiz` / `saio` and applies no CENC transform, so the media would go out in the clear under a config that says it is encrypted. Validation refuses the combination and the flow does not start, rather than warning — set `low_latency: false` for an encrypted output, or drop `encryption` if latency matters more (bilbycast-edge#135).
- **Reference:** see [Configuration — CMAF Output](/edge/configuration/#cmaf-output) for the field table and worked examples, and `bilbycast-edge/docs/cmaf.md` in the repo for the implementation deep-dive (threading model, segment boundary semantics, DASH manifest profile, CENC subsample algorithm).

### RTSP
- **Direction:** Input only
- **Transport:** TCP (interleaved) or UDP
- **Client library:** `retina`
- **Features:**
  - Pull H.264 or H.265/HEVC video and AAC audio from IP cameras and media servers
  - Digest and Basic authentication support
  - TCP interleaved (default, works through firewalls) or UDP transport
  - Automatic reconnection with configurable delay
  - Receive watchdog (after v0.118.0): a session that plays but delivers no video or audio frame for `timeout_secs` is given up and retried, reported once per episode as `rtsp_no_media` / `rtsp_media_restored`
  - Received media is muxed into MPEG-TS with proper PAT/PMT program tables
  - Audio-only streams supported (PAT/PMT emitted even without video)
- **Limitations:**
  - Input only (no RTSP server mode)
  - AAC audio is passed through as ADTS in MPEG-TS

### SMPTE ST 2110-20 / -23 (uncompressed video)
- **Direction:** Input and Output
- **Transport:** RFC 4175 RTP/UDP, multicast or unicast
- **Payload:** YCbCr 4:2:2 8-bit or 10-bit uncompressed. ST 2110-23 adds two partition modes on top of -20: **2SI** (two-sample interleave) for UHD over multiple 10 GbE pipes, and **sample-row** for higher framerates
- **PTP:** Best-effort PTP slave via external `ptp4l` — same wiring as the audio essences
- **Dual-network:** SMPTE 2022-7 Red/Blue bind on input and output
- **Egress pipeline:** The flow's MPEG-TS video ES is demuxed, decoded via `video-engine::VideoDecoder`, scaled into planar 4:2:2 8/10-bit via `VideoScaler`, then RFC 4175-packetised onto the wire (Red plus optional Blue). Outputs only need the default `media-codecs` feature
- **Ingress pipeline:** RFC 4175 depacketise to raw frames, feed through `video-engine::VideoEncoder` in a blocking worker, then `TsMuxer` into the flow. Inputs require a `video_encode` block and a compiled-in `video-encoder-*` feature (libx264, libx265, or NVENC)
- **Status:** Phase 2 shipped. ST 2110-22 (JPEG XS) is deferred pending a libjxs wrapper crate
- **NMOS:** Advertised as `urn:x-nmos:format:video` in IS-04, with BCP-004 receiver caps reflecting the configured width/height/framerate/sampling

### SMPTE ST 2110-30 / -31 (PCM / AES3 audio)
- **Direction:** Input and Output
- **Transport:** RFC 3551 RTP/UDP, multicast or unicast, with
  IGMP/MLD multicast group join and interface selection
- **Payload:** Big-endian L16/L24 PCM (-30) or AES3 sub-frames (-31,
  always 24-bit, transparent to Dolby E and AES3 user/channel-status
  bits)
- **Wire constraints:** sample_rate 48000 / 96000 Hz; bit_depth 16 or
  24; channels 1, 2, 4, 8, 16; packet_time 125 / 250 / 333 / 500 / 1000
  / 4000 µs; payload_type 96–127
- **PTP:** best-effort PTP slave via the external `ptp4l` daemon's
  management Unix socket. PTP state surfaces through stats; no
  in-process PTP daemon ships with the edge.
- **Features:**
  - SMPTE 2022-7 dual-network ("Red"/"Blue") bind on input and output,
    with hitless merge on input via `engine::st2110::redblue::RedBluePair`
  - Source IP allow-list filtering (single-leg only)
  - **Per-output PCM transcode** (`transcode` block): sample-rate / bit-depth
    / channel-routing conversion via the lock-free `engine::audio_transcode`
    stage. IS-08 channel-map activations propagate without flow restart
    via a `tokio::sync::watch` channel — see
    [Audio Gateway](/edge/audio-gateway/) for the full feature set,
    presets, and worked examples.
  - **Compressed-audio ingress (Phase A):** when the upstream flow input is AAC in MPEG-TS (carried over RTMP / RTSP / SRT / UDP / RTP), the in-process `engine::audio_decode::AacDecoder` turns it into f32 planar PCM so ST 2110-30 / -31 outputs — and the `srt` / `udp` / `rtp_audio` 302M output modes — can carry it without ffmpeg. Default FDK AAC backend supports AAC-LC, HE-AAC v1/v2, and multichannel up to 7.1; the symphonia fallback, built with the opt-in `aac-symphonia` feature in place of `fdk-aac`, supports AAC-LC mono/stereo only.
- **NMOS:** advertised as `urn:x-nmos:format:audio` in IS-04, with
  BCP-004 receiver caps reflecting the configured sample rate, channel
  count, and sample depth

### SMPTE ST 2110-40 (ancillary data)
- **Direction:** Input and Output
- **Transport:** RFC 8331 RTP/UDP
- **Payload:** Bit-packed RFC 8331 ANC (SCTE-104 ad markers, SMPTE 12M
  timecode, CEA-608/708 captions, AFD, CDP)
- **Features:**
  - Same SMPTE 2022-7 dual-network and source allow-list options as -30/-31
  - SCTE-104 messages auto-detected and emitted as `scte104` events
- **NMOS:** advertised as `urn:x-nmos:format:data` in IS-04. Receivers advertise `media_types: ["video/smpte291"]`.

### WebRTC (WHIP/WHEP)
- **Direction:** Input and Output
- **Transport:** UDP (ICE-lite/DTLS/SRTP) via the `str0m` WebRTC stack
- **Status:** Fully implemented. The `webrtc` feature is enabled by default.
- **Four modes:**
  - **WHIP input** (server): Accept contributions from OBS, browsers — endpoint at `/api/v1/flows/{id}/whip`
  - **WHIP output** (client): Push media to external WHIP endpoints (CDN, cloud) — or to a bilbycast relay's [viewer-distribution](/relay/viewer-distribution/) ingest to reach browser viewers natively (WHEP SFU + LL-HLS), with no external streaming server and no ports opened on the edge
  - **WHEP output** (server): Serve browser viewers — endpoint at `/api/v1/flows/{id}/whep`
  - **WHEP input** (client): Pull media — H.264 video and Opus audio — from external WHEP servers, another edge's WHEP output among them. The TS layout follows the tracks the server actually sends: a track silent for 3 s while the other runs leaves the PMT, with the PCR moving to the audio when the video leaves. An answer the input cannot use raises `whep_answer_unusable`, and each pull's resource on the server is released with a `DELETE` when the pull ends. Up to and including v0.116.0 the input muxed the video alone — see [WHEP Input](/edge/configuration/#whep-input)
- **Video:** H.264 only on egress (browsers don't decode HEVC over WebRTC). HEVC sources are auto-transcoded to H.264 by the same `VideoDecoder` / `VideoEncoder` pair used for explicit `video_encode` — drop an HEVC SRT feed onto a WHEP output and browsers just work. Validation rejects `x265` / `hevc_nvenc` targets for WebRTC outputs. The encoder is opened with `global_header = false` so SPS/PPS ride in-band on every IDR and the RFC 6184 packetizer forwards them as ordinary NAL units. A viewer's keyframe request (PLI / FIR) is answered with an IDR when the encoder is libx264, NVENC, QSV or VAAPI — NVENC and QSV only in an edge after v0.118.0, coding a non-IDR intra picture a browser does not take as a keyframe before it; on RKMPP, and on passed-through H.264, the viewer waits for the next natural IDR ([Forced keyframes](/edge/codec-matrix/#forced-keyframes)).
- **Audio:** Opus passthrough by default — Opus flows natively on WebRTC paths and gets muxed into MPEG-TS for SRT/RIST/RTP/UDP outputs. **Without `audio_encode`, AAC sources going to a WebRTC output automatically fall back to video-only.** Setting an `audio_encode` block (codec: `opus`) enables the Phase B chain: input AAC is decoded in-process via the Phase A `engine::audio_decode::AacDecoder` (FDK AAC by default, supporting AAC-LC / HE-AAC v1/v2 / multichannel) and re-encoded as Opus in-process via libavcodec + libopus (on the default `media-codecs` build; ffmpeg subprocess fallback when the feature is disabled), then written to the WebRTC audio MID via str0m. This is the marquee Phase A+B chain — **AAC RTMP contribution → Opus WebRTC distribution** — all inside one bilbycast-edge process with no external transcoder. Requires `video_only=false`.
- **Audio track:** the program's first audio stream the output can publish (Opus, AAC, and on a `media-codecs` build MP2 / AC-3 / E-AC-3 / AAC-LATM — never AC-4; without `audio_encode`, the first Opus stream, which it passes through, ahead of one it would have to re-encode) unless `audio_encode.source_audio_pid` pins another. A pin it cannot use falls back with the Warning `audio_source_pid_not_found`, raised once for the output, not per viewer. When the program carries no audio stream it can publish, the output raises the Warning `audio_codec_unpublishable` once for the output (not on a `video_only` output), and `silent_fallback` lays silence there. Up to and including v0.116.0 the output took the first audio stream whatever its codec and ignored the pin, so an AC-4 first track published no audio, and held `silent_fallback`'s silence off
- **MPTS-aware outputs:** on an MPTS input, WHIP/WHEP outputs select program by `program_number` or (default) lock onto the lowest-numbered program in the PAT. Single-program by spec.
- **Interoperability:** Compatible with OBS, browsers, Cloudflare, LiveKit, and other standard WHIP/WHEP implementations.
  - **str0m 0.26, in the releases after v0.117.0** (up from 0.24.1), changes three things a third-party peer can notice:
    - **An H.264 sender that never sets the RTP marker bit gets no video.** On the WHIP and WHEP inputs a received frame ends only at a packet carrying the marker, so a publisher or server that omits it connects and the input publishes no video; v0.117.0 took such a frame at the next timestamp. RFC 6184 requires the marker, and Chrome, FFmpeg and OBS set it. An incomplete frame now also waits for a complete one after it, its retransmissions and three round trips before it is dropped.
    - **Three new SDP checks, on every offer and every answer.** SDP whose mids are not unique, whose BUNDLE group does not list the m-lines in number and in order, or in which one RTX payload type repairs two payload types, is refused: an offer to the WHIP input or WHEP output with a 400, an answer to the WHIP output as a failed publish (retried after its backoff), an answer to the WHEP input with the Warning `whep_answer_unusable`. The checks str0m already made (one direction per m-line, an `a=rtpmap` for every dynamic payload type) are unchanged. Chrome's and FFmpeg's offers pass in the edge's tests; OBS, GStreamer and hardware encoders are untested.
    - **H.264 filler data is still not sent to a WebRTC peer.** str0m 0.26 would send filler NAL units (type 12), so the edge strips them before packetizing, as str0m 0.24 did: a CBR source's padding never reaches a viewer.
- **Security:** Bearer token authentication on WHIP/WHEP endpoints, DTLS/SRTP encryption, ICE-lite for server modes.
- **NAT traversal:** Configurable `public_ip` and optional `stun_server` for ICE candidate advertisement.

### SDI (Blackmagic DeckLink) — `sdi-decklink` feature
- **Direction:** Input and Output (`type: "sdi"`)
- **Status:** Off in a plain `cargo build`, but compiled into every `*-full`
  release artefact on both arches (when the DeckLink SDK headers are available
  at build time). Also needs `media-codecs` (default on). Talks to the
  Blackmagic DeckLink SDK directly through the sibling `bilbycast-decklink-rs`
  crate — **not** FFmpeg's `decklink` avdevice (which hides
  `bmdFrameHasNoInputSource`, making a pulled cable look like a live feed).
- **Input (capture):** UYVY422 8-bit capture → encoder (x264 / x265 / NVENC /
  QSV / VAAPI / `*_auto`) + embedded-PCM → AAC → MPEG-TS onto the flow.
  VANC extraction covers SCTE-104/35 (translated to a SCTE-35 PID), SMPTE 12M
  ATC timecode, and CEA-608/708 caption presence. Signal loss raises
  `sdi_signal_lost` / `sdi_signal_restored` events.
- **Output (playout):** decode the flow's video + audio and play out to the
  card with hardware A/V sync and optional SCTE-35→SCTE-104 VANC injection.
- **Runtime:** `libDeckLinkAPI.so` (Blackmagic Desktop Video) is `dlopen`ed;
  the boot probe enumerates cards and advertises the `sdi-decklink` capability
  only on success, so a host with no card simply doesn't offer SDI. Per-port
  hardware health rides `HealthPayload.sdi_devices[]`. An idle port whose card
  cannot report signal until a capture opens it (the original DeckLink Quad)
  carries `signal_status_unavailable: "idle_port"` and no `signal_locked`
  after v0.118.0, which the manager shows as *Signal unknown* rather than
  *No signal*. 1080p23.98 and 1080p24 are the DeckLink modes `23ps` and
  `24ps`, not `Hp23` / `Hp24`.

### MXL (Media eXchange Layer) — `mxl` feature
- **Direction:** Input and Output (`mxl_video` / `mxl_audio` / `mxl_anc`)
- **Status:** **Off by default** (heavy build prerequisites). EBU / Linux
  Foundation same-host shared-memory bus mirroring the ST 2110-20/-30/-40
  pattern for cloud-native broadcast composition. The MXL **video** bridge
  (V210 ↔ H.264/HEVC) is implemented; the MXL audio bridge is currently a stub.
- **PTP:** mandatory at validation time (`master_clock = wallclock` is rejected
  on MXL flows). The boot probe `dlopen`s `libmxl.so` and only advertises the
  `mxl-video` / `mxl-audio` / `mxl-anc` capability bits on success.
- **Reference:** dedicated [MXL](/edge/mxl/) page for config, install, and
  capability details.

### Local-display output (HDMI / DisplayPort + ALSA) — `display` feature
- **Direction:** Output only (`type: "display"`)
- **Status:** `display` feature is **on by default** (Linux-only effect).
  Decodes the flow's video + audio and renders to a KMS connector
  (HDMI / DisplayPort) plus an ALSA audio device — a confidence / playout
  monitor with no network egress.
- **Pipeline:** demux + decode (H.264 / HEVC video, AAC / MP2 / AC-3 / E-AC-3 /
  Opus audio) → KMS/DRM atomic-commit page flip (zero-copy VAAPI DMA-BUF
  scanout where available, CPU-blit fallback otherwise) + blocking ALSA
  playback. A/V sync is audio-master. Optional audio-bars overlay, HDR-on-HDR
  passthrough with HDR-on-SDR tonemap fallback, and bob deinterlacing.
- **Runtime:** capability `"display"` advertised only when the feature is on
  **and** at least one KMS connector enumerates; `HealthPayload.display_devices`
  drives the manager UI's connector dropdown.

## MPEG-TS Program Handling

### MPTS / SPTS Support
- **All TS-carrying inputs** (UDP, RTP, SRT) accept both **SPTS** (single-program) and **MPTS** (multi-program) transport streams. Non-TS inputs (RTMP, RTSP, WebRTC) synthesise a single-program TS internally.
- **TS-native outputs** (UDP, RTP, SRT, HLS) pass the full MPTS through by default. Each output may opt into a per-program filter via `program_number`, which rewrites the PAT to a single-program form and drops packets for every PID that isn't part of the selected program. FEC (2022-1) and hitless redundancy (2022-7) protect the filtered bytes, so receivers see a valid SPTS.
- **Re-muxing outputs** (RTMP, WebRTC) and the **thumbnail generator** honour the same `program_number` field to select which program's elementary streams to extract. The default (unset) locks onto the lowest `program_number` in the PAT for deterministic behaviour.
- **Per-output scope:** one flow can fan an MPTS out to multiple outputs, each locked onto a different program, while a sibling output forwards the full MPTS unchanged.

## Video Transcoding (`video_encode`)

SRT, RIST, UDP, RTP, RTMP, CMAF, and WebRTC outputs accept an optional `video_encode` block. TS-carrying outputs (SRT / RIST / UDP / RTP) run the streaming `engine::ts_video_replace::TsVideoReplacer`: the source video ES is demuxed, decoded via `video-engine::VideoDecoder`, re-encoded via `video-engine::VideoEncoder`, and re-muxed into the output TS — non-video PIDs (audio, PCR, PSI, ST 2110-40 ANC) pass through untouched. RTMP drives the same decoder/encoder pair, emitting classic FLV for H.264 targets and Enhanced RTMP v2 (`hvc1` FourCC, hvcC extradata) for HEVC targets. WebRTC is H.264-only and auto-transcodes HEVC sources. CMAF re-encodes into its fragmented-MP4 segments, and is the one output that needs an explicit backend rather than an `*_auto` alias — see the CMAF / CMAF-LL section above.

![Manager — Output modal with the video transcode picker open across libx264, libx265, NVENC, QSV, and VAAPI; only backends the host actually supports stay enabled](../../../assets/screenshots/transcoding-example.png)

Supported encoders (opt-in via Cargo features):

| Feature | Codec | Runtime |
|---|---|---|
| `video-encoder-x264` | H.264 via libx264 (GPL v2+) | CPU |
| `video-encoder-x265` | HEVC via libx265 (GPL v2+) | CPU |
| `video-encoder-nvenc` | H.264 / HEVC via NVIDIA NVENC (LGPL-clean API, requires NVIDIA GPU + driver) | GPU |
| `video-encoder-qsv` | H.264 / HEVC via Intel QuickSync / oneVPL (LGPL-clean, x86_64 only) | iGPU |
| `video-encoder-vaapi` | H.264 / HEVC via VAAPI (libva MIT, Linux; AMD radeonsi / Intel iHD) | iGPU/dGPU |
| `video-decoder-nvdec` | NVIDIA NVDEC HW decode (`h264_cuvid` / `hevc_cuvid`) — display + transcode | GPU |
| `video-decoder-qsv` | Intel QSV HW decode (`h264_qsv` / `hevc_qsv`, x86_64 only) — display + transcode | iGPU |
| `video-decoder-vaapi` | VAAPI HW decode (`h264_vaapi` / `hevc_vaapi`, Linux) — display + transcode | iGPU/dGPU |
| `video-encoder-rkmpp` | H.264 / HEVC via Rockchip RKMPP on RK3568 / RK3588 (8-bit 4:2:0 only) | VPU |
| `video-decoder-rkmpp` | Rockchip RKMPP HW decode — display + transcode | VPU |
| `video-encoders-full` | Bundle of every video codec backend — encoders (x264 + x265 + NVENC + QSV + VAAPI) + HW decoders (NVDEC + QSV + VAAPI). Used by the `x86_64` `*-full` release artefact only; both aarch64 artefacts list their features individually | — |

The release tarball (`bilbycast-edge-$(uname -m)-linux-full.tar.gz`) bundles libx264 + libx265 + NVENC + QSV + VAAPI (encode) and NVDEC + QSV-decode + VAAPI-decode (display HW playout + transcode decode) — the `aarch64` build omits QSV in both directions because Intel iGPU is x86_64-only. Combined work is AGPL-3.0-or-later under the GPL portions; the runtime probe auto-detects which backends actually open on the host.

ST 2110-22 (JPEG XS) transcoding is deferred pending a libjxs wrapper. HLS `video_encode` is the last deferred transport — tracked in the repo's `transcoding.md`.

## Output Delay (path synchronisation)

SRT, RIST, RTP, and UDP outputs accept an optional `delay` block so parallel paths with different processing latencies stay aligned. The output holds each packet in a per-output buffer and releases it a set time after **the input received it**. Three modes:

- **`fixed`** (0–10000 ms) and **`target_ms`** (1–10000 ms) run the same code: each packet leaves `ms` after the input received it, whatever the processing ahead of the buffer took, so the output's latency from the input is `ms`, not `ms` on top of the processing. A packet that reaches the buffer later than that leaves at once. `fixed` takes 0 (no delay); `target_ms` does not.
- **`target_frames`** (0.01–300 frames) is that many video frames at the frame rate media analysis detects within 5 s of the output's start, or `fallback_ms` (0–10000) when none is detected (no fallback: no delay). It is worked out once, when the output starts — on a single-leg SRT output, at each new connection — so a later frame-rate change does not move it.

An RTMP, WebRTC (WHIP / WHEP) or replay input stamps its packets on the wall clock rather than the node's monotonic clock, so on such a flow the delay counts from when the output took each packet from the flow instead. Up to v0.118.0 it counted from the stamp alone, so a delayed output on such a flow sent nothing.

**Ranges.** `POST` / `PUT /api/v1/outputs`, `PUT /api/v1/config` and the manager's `create_output`, `update_output`, `add_output` and `update_config` refuse a delay outside the ranges above, but only where the write brings the delay or changes it: an output that already holds one keeps it through an edit or a whole-config push that leaves it alone, and the load takes it.

**Memory.** The buffer holds up to **64 MiB** per output, each packet charged its payload and its slot (under 100 bytes): about 50 Mbit/s of TS at a 10 s delay, 100 Mbit/s at 5 s. Past that it drops the oldest packets, which are the ones due next. Each drop counts into the output's `packets_dropped`, and the first of an overflow episode raises a Warning `output_delay_overflow` (re-armed once 60 s of the stream pass with nothing dropped, and on a single-leg SRT output at each new connection, which starts a fresh buffer). A delay the bound cannot hold at the stream's rate drops every packet before it is due, so the output sends nothing until the rate falls: shorten the delay. Up to v0.118.0 the bound was a packet count — a 10 s delay held about 25 Mbit/s — and what it dropped was counted nowhere.

Typical use case: a flow with a clean primary feed and a secondary feed that goes through an external loudness processor or captioning engine. Apply the right mode on the clean output to compensate for the extra latency on the processed path.

## Seamless Input Switching

Flows can be configured with multiple `input_ids`; only one is active at a time. Switching is driven by `POST /api/v1/flows/{id}/activate-input` and is zero-gap:

- A shared `TsContinuityFixer` (per flow) with per-input PSI caching lets the new input's continuity counters pass through: one CC jump per PID at the cut, which receivers treat as a clean break and resync on. The fixer never rewrites a CC, so every later gap on the output — and in the flow's TR 101 290 `cc_errors` and content-analysis MDI MLR — is real loss. The one exception sits upstream of it: under the default muxer-mode clock (`passthrough_clock` off) the per-input clock rewriter numbers PAT and PMT itself, so loss on those two PIDs does not show. Up to and including v0.116.0 the fixer renumbered every CC for the rest of the flow after its first switch, or after the first source PCR step over 500 ms (which an outage that long causes on default settings), so no later loss showed
- The new input's cached PAT/PMT is injected with its `version_number` stamped from a per-fixer **monotonic counter** (CRC32 recalculated) — the counter advances on every switch, including to dead inputs, so consecutive switches always produce a strictly-different version. A naive `cached_version + 1` stamping would emit identical `version = 1` phantoms for every input whose natural version is 0 (virtually every ffmpeg / srt-live-transmit / camera-SDK-generated stream) and leave receivers' audio decoders locked on the previous input's format after an `A → B → A` round-trip
- From then on each PAT and PMT the new input sends whole in one packet goes out under its switch's version (CRC recalculated), so a switch is one version change downstream; up to v0.118.0 the input's own tables followed at its source's version, a second change and a second decoder reset in every receiver. A table the source itself changes later takes a fresh version, every stamp skips the versions last sent, and a table announcing the next one (`current_next_indicator` 0), one spanning packets or one failing its CRC goes out as it came. The switch cache keeps only tables in force with a valid CRC; up to v0.118.0 a damaged PAT could be cached and injected with a CRC recalculated over the damage
- The injected PAT/PMT goes out in the framing of the input switched to: on an RTP-framed input, as RTP datagrams in that input's own stream (its SSRC, numbered just ahead of its first datagram). Up to and including v0.116.0 it went out as raw TS whatever the input's framing, so an SRT receiver connecting around a Take could settle raw TS on it and drop every RTP datagram after
- The first PCR of the new input carries the discontinuity indicator (DI), and so does the first PCR after the cut on every other PCR PID the input's PMTs name: on an MPTS, every program marks its new clock. Up to and including v0.116.0 only the first PCR of any one program took it, and the source-discontinuity watcher added the others a PCR late. A Take the fixer's queue is too full to take goes with the input's next packet instead of being lost
- All subsequent packets forward immediately — no buffering delay, no renegotiation
- A 250 ms-interval NULL-PID (0x1FFF) keepalive goes out whenever the active input has no packets to forward — keeps downstream UDP sockets and decoder state alive when the operator switches to an input whose source isn't currently transmitting. The keepalive is raw TS whatever the input's framing, so an SRT output, which keeps each packet's framing, sends it only once its media has gone out raw TS

The switcher is fully format-agnostic: inputs can use different codecs, containers, and transports. A flow can have H.264 SRT on one input, HEVC RIST on another, JPEG XS on a third, and uncompressed ST 2110-20 on a fourth, and cut between them with no visible gap on the output.

**One framing per flow.** A flow's broadcast carries one TS framing — that of the first media datagram the fixer forwards, RTP-wrapped or raw TS. A flow switching between an RTP-framed input and a raw-TS one (an RTP contribution with a media-player slate, say) converts the input in the other framing, once, for every output: on a raw-TS flow an RTP datagram loses its RTP header; on an RTP-framed flow a raw-TS datagram is wrapped in an RTP header of the flow's own (its own SSRC and sequence numbers, one 1328-byte datagram to each seven-packet item). An RTP output re-cuts the flow's TS into seven-packet datagrams of its own whatever their sizes, so the PSI a Take injects and a slate's loop-splice remainders go out inside full datagrams. That SSRC changes at the Take, as it does between any two RTP inputs. The framing settles again when the flow restarts, and when an input's removal leaves no input of the flow in it, so an RTP input replaced in place by a raw-TS one goes out raw TS. A flow whose inputs share one framing converts nothing. Up to and including v0.116.0 each input went out in its own framing, and an SRT output carried both on one connection.

**Inputs that carry no TS** — ST 2110-30, -31 and -40, `rtp_audio`, MXL audio without `audio_encode` — pass the fixer byte for byte, get no TS NULL keepalive while silent, and a flow made only of them runs no source-discontinuity watcher. Up to and including v0.116.0 the fixer read such a payload as TS, so a PCM or ANC byte pattern that happened to parse as a PCR could take a DI bit or raise `source_pcr_discontinuity`, and their outputs were handed a NULL keepalive every 250 ms.

**One DI per new time base.** The source-discontinuity watcher arms a DI on a PID's next PCR after a source PCR step over 500 ms, but none for a jumped PCR that already carries one — the muxer-mode clock rewriter stamps one on every jump it sees, and the fixer on a switch's first PCR — so one new time base takes one DI. `source_pcr_discontinuity` is still raised and counted. Up to and including v0.116.0 a second DI landed a PCR late after every source jump on a default flow, and after every Take between `passthrough_clock` or bonded inputs on different epochs. Separately, the first packet the muxer-mode clock rewriter sends on each PID after a flow start or restart carries the DI (on an adaptation-field-only packet just ahead of it when it has no adaptation field), so a strict receiver does not drop it as a duplicate of the previous run's last packet; one extra 188-byte packet per PID can appear at a start. Inputs with `passthrough_clock: true` are unchanged.

Between switches the fixer passes every packet through unchanged except the PCR that takes a pending DI, and the datagram carrying that PCR keeps every other byte and field it arrived with — including an SRT sender timestamp. A flow that has been losing packets since a Take or an outage, drops inside the edge included, now counts them in `cc_errors` and MDI MLR after an upgrade from v0.116.0 or earlier, and may raise the `tr101290_p1` health reason; that loss was always there. A source that restarts its counters at each loop, and replay seeks, show one CC error per PID at each event. A CC break the stream signals with the discontinuity indicator — on the packet, or on an adaptation-field-only packet just ahead of it — is not counted in `cc_errors`, as TR 101 290 specifies; up to and including v0.116.0 it was, so a Take whose first packet on a PID carries the switch's DI, and an input restart within a running flow, now count one fewer per such PID.

## Monitoring and Analysis

### TR-101290 Transport Stream Analysis
- Priority 1: Sync byte, continuity counter, PAT/PMT presence
- Priority 2: TEI, PCR discontinuity (`pcr_discontinuity_errors` now strictly counts unsignalled PCR jumps — a forward leap over 100 ms, or any step backwards, on a packet whose `discontinuity_indicator` is clear), PCR accuracy — plus the extended checks: PCR repetition (a PCR-bearing PID silent for more than 100 ms, split out of the discontinuity counter), PTS repetition (a PES PID that has produced a PTS going quiet for more than 700 ms), and CAT presence
- Priority 3: NIT, SDT, EIT, TDT, RST, SI-repetition, and Unreferenced_PID errors
- The P2-extended and P3 counters are summarised together as `priority3_ok` on `Tr101290Stats` — omitted from the payload entirely by edges that predate them — and are advertised as the `tr101290_full` capability. The manager gates its extended TR 101 290 sub-panel on that bit, so an older edge keeps the Priority 1 + 2 surface it always had
- Runs as independent broadcast subscriber (zero jitter impact)
- Skipped automatically for non-TS inputs (ST 2110-30/-31/-40, `rtp_audio`, WebRTC)

### MPEG-TS Program Analysis
- Parses PAT and every PMT from the input broadcast channel
- Reports **per-program stream breakdown** in the manager UI: each program's video PIDs (codec, resolution, frame rate, profile, level) and audio PIDs (codec, sample rate, channels, language)
- Handles PAT/PMT version bumps and programs coming/going mid-stream
- `program_count` in stats reflects the number of programs advertised in the PAT

### VSF TR-07 Awareness
- Auto-detects JPEG XS (stream type 0x61) in PMT
- Reports TR-07 compliance status via API and dashboard
- Enable with `tr07_mode: true` in RTP input config

### SMPTE Trust Boundary Metrics (RP 2129)
- Inter-arrival time (IAT): min/max/avg per reporting window
- Packet delay variation (PDV/jitter): RFC 3550 exponential moving average
- Filtered PDV (CMAX): peak-to-peak filtered metric
- Source IP filtering (C5), payload type filtering (U4), rate limiting (C7)
- DSCP/QoS marking (C10)
- Per-flow bandwidth monitoring for trust boundary enforcement
- Flow health derivation (M6): Healthy/Warning/Error/Critical

## Cargo Features

| Feature | Description | Default |
|---------|-------------|---------|
| `tls` | Enable RTMPS (RTMP over TLS) via `rustls` / `tokio-rustls` | **Yes** |
| `webrtc` | Enable WebRTC WHIP/WHEP input and output via `str0m` | **Yes** |
| `fdk-aac` | In-process AAC decode + encode via Fraunhofer FDK AAC (AAC-LC, HE-AAC v1/v2, multichannel up to 7.1). Replaces symphonia decode and the ffmpeg AAC encode subprocess | **Yes** |
| `aac-symphonia` | Pure-Rust AAC decode via symphonia (AAC-LC mono / stereo only), for a build without `fdk-aac`. In such a build AAC encode falls back to the ffmpeg subprocess on the RTMP and CMAF outputs and on a PCM or SDI input's `audio_encode` (a WebRTC output encodes Opus only, in-process through libavcodec). Two in-process re-encoders have no fallback for either half, so they decode no ADTS AAC source (stream_type `0x0F`; AAC-LATM, `0x11`, decodes through libavcodec) and encode no AAC target: the TS audio replacer behind every SRT / UDP / RTP / RIST output's `audio_encode` and the ingress transcoder's, where such a re-encode carries no audio, and the HLS output's segment remuxer, where an HE-AAC target refuses to start and a segment it cannot re-encode is skipped, not published. HLS forks ffmpeg only on a build without `media-codecs` as well. A build needs one of the two AAC decoders: with neither it stops with a `compile_error!`; with both, FDK AAC decodes. Every release artefact carries `display`, which turns on `fdk-aac`, so none uses it. Without `fdk-aac`: `--no-default-features --features tls,webrtc,media-codecs,replay,aac-symphonia` | No |
| `media-codecs` | In-process video decode, JPEG thumbnail encode, uncompressed ST 2110-20/-23 video decode, and Opus / MP2 / AC-3 audio encode via FFmpeg libavcodec / libswscale / libopus. Eliminates all ffmpeg subprocess dependencies on the default build | **Yes** |
| `replay` | Continuous flow recording to disk + clip playback as a fresh input (variable-speed 0.1×–1.0×, frame-step, MP4 export, recordings library). Pure Rust, no new C deps | **Yes** |
| `display` | Local-display output (HDMI / DisplayPort via KMS + ALSA) for confidence-monitor playout. Linux-only effect | **Yes** |
| `video-encoder-x264` | H.264 video transcoding via libx264. **GPL v2+** — binaries with this feature are an AGPL-3.0-or-later combined work | No |
| `video-encoder-x265` | HEVC video transcoding via libx265. **GPL v2+** — same combined-work implications as x264 | No |
| `video-encoder-nvenc` | NVIDIA NVENC H.264 / HEVC hardware encoders. LGPL-clean API layer; requires an NVIDIA GPU + proprietary driver at runtime | No |
| `video-encoder-qsv` | Intel QuickSync H.264 / HEVC encoders via oneVPL. LGPL-clean; x86_64 only; needs Intel iGPU + media driver | No |
| `video-encoder-vaapi` | VAAPI H.264 / HEVC encoders (Linux). Royalty-free (libva MIT); AMD radeonsi / Intel iHD; needs `libva-dev` + working VAAPI driver | No |
| `video-decoder-nvdec` | NVIDIA NVDEC hardware decode (display output + transcode decode path). Shares `nv-codec-headers` with `video-encoder-nvenc` | No |
| `video-decoder-qsv` | Intel QSV hardware decode (display output + transcode decode path). Shares `libvpl-dev` with `video-encoder-qsv`; x86_64 only | No |
| `video-decoder-vaapi` | VAAPI hardware decode (display output + transcode decode path). Shares `libva-dev` with `video-encoder-vaapi`; Linux | No |
| `video-encoders-full` | Composite of every video codec backend the edge knows about — encoders (x264 + x265 + NVENC + QSV + VAAPI) **and** HW decoders (NVDEC + QSV-decode + VAAPI-decode). Used by the `x86_64-linux-full` release artefact only — both aarch64 artefacts enumerate their features individually and never pull in this composite | No |
| `video-encoder-rkmpp` | Rockchip RK3568 / RK3588 hardware H.264 / HEVC encode via RKMPP (8-bit 4:2:0 only; x264 / x265 cover 10-bit and 4:2:2). Links dynamically against `librockchip_mpp` | No (on in `aarch64-linux-rockchip`) |
| `video-decoder-rkmpp` | Rockchip RKMPP hardware decode — shared by the local-display output and the transcode decode path | No (on in `aarch64-linux-rockchip`) |
| `rga-transfer` | Rockchip RGA-accelerated DRM_PRIME→sysmem frame transfer on the local-display path, replacing FFmpeg's CPU `mmap`+`memcpy` (~3 ms/frame vs ~106 ms spikes at 1080p on RK3588). Implies `video-decoder-rkmpp`; needs `/dev/rga` at run time | No (on in `aarch64-linux-rockchip`) |
| `multiviewer` | Mosaic compositor + stream head — composites N node-local inputs onto one canvas and republishes it as MPEG-TS, so a multiviewer wall is an ordinary flow source (`type: "mosaic"`). Implies `media-codecs`, and **needs a `video-encoder-*` feature to be usable**: the flow bus carries TS, so a canvas reaches an output only by being encoded and muxed. The `mv-compositor` capability is advertised only when both halves are present. See [Multiviewer](/edge/multiviewer/) | No (on in all three release artefacts) |
| `mxl` | MXL (Media eXchange Layer) — EBU / Linux Foundation same-host shared-memory composition. Heavy build prerequisites, `dlopen`s `libmxl.so` at run time. See [MXL](/edge/mxl/) | No (on in all three release artefacts) |
| `mxl-not-built` | Sub-toggle of `mxl`: skip the upstream libmxl C++ cmake build, emitting only the dlopen FFI from the vendored headers. The binary still loads `libmxl.so` at run time, so the heavy build chain is not needed on the release runner. See [MXL](/edge/mxl/) | No (on in all three release artefacts) |
| `sdi-decklink` | SDI capture + playout on Blackmagic DeckLink cards (`type: "sdi"`). Build needs the EULA-gated DeckLink SDK headers, which is why it is not folded into `video-encoders-full`. See [SDI](/edge/sdi/) | No (on in both `*-linux-full` artefacts from v0.103.0; never in `*-rockchip`) |
| `hardware-monitor-nvml` | Live NVIDIA NVENC / NVDEC utilisation sampling via `nvml-wrapper`, feeding the manager's resource-budget UI. The dependency is target-conditional (Linux + Windows only), so a generic `cargo build` stays portable without it. See [Resources](/edge/resources/) | No |
| `ptp-internal` | Reserved for an in-process PTP slave clock via the pure-Rust `statime` crate, for single-process deployments that would rather not run `ptp4l`. Currently a no-op marker — the flag builds and is advertised, but the reporter still falls back to `ptp4l`. See [ST 2110](/edge/st2110/) | No |

The **Default** column above says what a plain `cargo build` does; the parenthetical says what the *published* release artefacts carry, which is the answer that matters if you are running a downloaded binary rather than one you built. Confirm either with `bilbycast-edge --print-capabilities`, which prints one `feature <name>` line per compiled-in feature.

The release tarball bundles GPL / NVENC encoders — see `bilbycast-edge/docs/transcoding.md` in the repo for the full licence breakdown.

## Architecture Notes

- All outputs subscribe to a shared broadcast channel independently
- Slow outputs receive `Lagged` errors and drop packets — they never block the input or other outputs
- TCP-based outputs (RTMP, HLS) use an mpsc bridge pattern to keep TCP operations off the broadcast receive path
- All monitoring (TR-101290, IAT/PDV, TR-07) runs on independent analyzer tasks with zero impact on the data plane
