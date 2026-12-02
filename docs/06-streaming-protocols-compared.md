# WebRTC vs HLS/DASH (and LL) vs MoQ

As of 2026-12-01. Written from working knowledge, not from sources fetched for this document, so latency figures are typical ranges and approximate. Verify any vendor detail before quoting it.

## At a glance

WebRTC is for two-way calls under about 500 ms. HLS and DASH serve mass audiences through HTTP CDNs with 6–30 s of delay; their low-latency (LL) modes bring that to 2–5 s. MoQ (Media over QUIC) aims at both: sub-second delivery that fans out through relays the way a CDN does.

| | WebRTC | HLS / DASH | LL-HLS / LL-DASH | MoQ |
|---|---|---|---|---|
| Glass-to-glass latency | 0.1–0.5 s | 6–30 s | 2–5 s | 0.2–2 s (target) |
| Direction | Two-way, interactive | One-way | One-way | One-way, and interactive by design |
| Transport | RTP/SRTP over UDP (ICE, DTLS); TCP or TURN as fallback | HTTP/1.1, /2 or /3 over TCP or QUIC | HTTP: partial segments (LL-HLS) or chunked CMAF (LL-DASH) | QUIC or WebTransport; publish/subscribe through relays |
| Unit of delivery | RTP packet (about 1.2 KB) | Segment (a 2–10 s file) | Part or chunk (200 ms–1 s) | Object inside a group (a frame or a GOP) |
| Rate adaptation | Sender side: the bandwidth estimate (GCC) retunes the encoder live | Client side: ABR picks a rendition per segment | Client ABR, with much less buffer to work with | Subscriber picks tracks; QUIC congestion control; the relay drops by priority |
| How it scales | SFU or MCU servers; cascading for large audiences | Any HTTP CDN with caching; millions of viewers | CDN that supports blocking or chunked requests | Tree of relays that cache groups, CDN-like |
| Loss handling | NACK/RTX, FEC, packet-loss concealment, keyframe requests | TCP retransmits; the player stalls and rebuffers | Same as HLS/DASH, with less buffer to absorb it | A QUIC stream per group; late groups are dropped, not waited for |
| DRM and ads | Rare; no standard DRM | FairPlay, Widevine, PlayReady; server-side ad insertion, SCTE-35 | Same as HLS/DASH | Not standardized yet |
| Maturity | W3C and IETF standards since 2021; in every browser | Mature: HLS (RFC 8216), MPEG-DASH (ISO/IEC 23009-1) | Shipping: Apple LL-HLS since 2020; DASH-IF and DVB low-latency profiles | IETF drafts; early production deployments |

The trade is cost against delay. Each step down in latency gives up some CDN caching and some player buffer, and the buffer is what buys resilience.

## Applications

| Family | Typical applications | Latency budget | Examples |
|---|---|---|---|
| WebRTC | Video calls and meetings, telehealth, customer support video, cloud gaming and remote desktop, voice AI agents, live auctions and betting with a small audience, interactive classrooms, broadcast contribution (WHIP ingest), IoT and drone cameras | Under 150 ms one-way for natural conversation (ITU-T G.114); under 500 ms acceptable | Google Meet, Microsoft Teams (web), Discord, Zoom web client, voice AI apps on LiveKit, Amazon IVS Real-Time |
| HLS / DASH | VOD libraries, live sports and news to millions, linear TV (FAST channels), event streaming, catch-up TV, anything that needs DRM, ads and every device | 6–30 s live; seconds of startup for VOD | Netflix and YouTube (DASH and HLS), Apple TV+, Disney+, broadcaster OTT apps |
| LL-HLS / LL-DASH | Live sports where social feeds spoil goals, live shopping, second-screen sync, betting with a large audience, live auctions | 2–5 s, close to broadcast TV (about 5–8 s) | Apple-device live apps, Amazon IVS low-latency channels, sports OTT services |
| MoQ | Live streaming that needs both scale and under 1 s; interactive large audiences (watch parties, live chat that reacts to the action); one stack for ingest, contribution and delivery; a WebRTC replacement where SFU cost is high | 0.2–2 s, chosen by the subscriber | Early: Cloudflare's MoQ relay network, Meta's work (moxygen), moq.dev demos |

## Problems to solve

Each family solves the same core problems in a different place. WebRTC solves them in the sender and receiver, in real time; HLS/DASH push them to the CDN and the player's buffer; MoQ splits them between the relays and the subscriber.

| Problem | WebRTC | HLS / DASH (and LL) | MoQ |
|---|---|---|---|
| Getting through NATs and firewalls | ICE with STUN and TURN; TURN over TCP or TLS on port 443 when UDP is blocked | None: plain HTTPS to a CDN | QUIC on UDP 443; needs a fallback where UDP is blocked (still open) |
| Congestion and bandwidth estimation | Sender-side GCC or transport-wide feedback; probing; the encoder follows the estimate every frame | Client ABR from segment download throughput and buffer level (BOLA, throughput rules, ML-based like Pensieve) | QUIC congestion control (BBR or Cubic) on each hop; subscriber chooses renditions; relays drop low-priority groups first |
| Packet loss | NACK/RTX, FEC (ULPFEC, FlexFEC), RED for audio, concealment (NetEq), keyframe requests (PLI/FIR) | TCP retransmission; HTTP retries; switch to a lower rendition | QUIC retransmission inside a stream; a group too late to play is abandoned |
| Jitter and playout timing | Adaptive jitter buffer, tens to a few hundred ms | Large buffer (seconds); LL players adjust the playback rate to hold the target latency | Subscriber jitter buffer; latency target set per subscriber |
| Head-of-line blocking | None: datagram-based RTP | TCP blocks the segment behind a loss; HTTP/3 helps | Avoided by mapping groups to separate QUIC streams |
| Scaling to large audiences | SFUs with simulcast or SVC; cascaded SFUs; cost grows with viewers | HTTP caching on any CDN; cheapest per viewer | Relay fan-out with caching; cost close to a CDN's is the goal |
| Startup and join time | ICE and DTLS handshakes (about 0.5–2 s); waits for a keyframe | Manifest plus first segment; LL preload hints help | QUIC handshake (0–1 RTT) plus subscribe; joins at the latest group boundary |
| Audio and video sync | RTCP sender reports map RTP timestamps to wall time | Timestamps inside the segments (CMAF) | Timestamps in the container (LOC, CMAF) |
| Security | DTLS-SRTP is mandatory; end-to-end encryption with SFrame or insertable streams | HTTPS, token auth, DRM (CENC) | QUIC TLS 1.3 per hop; end-to-end encryption through relays still being designed |
| Multi-party layout and mixing | SFU forwarding, active-speaker selection, audio mixing | Not applicable (one-way) | Possible through publish and subscribe; patterns still emerging |
| Ads, DRM, captions, multiple languages | Not standard | Mature: SCTE-35, SSAI, CENC DRM, WebVTT/IMSC captions, alternate audio | Not standardized yet |

## Test scenarios

Run each scenario against a network emulator: `tc netem`, Mahimahi trace replay, ns-3, or a scripted link like this repository's test bench. Use recorded traces (FCC broadband, 3G/4G/5G drive tests such as the HSDPA Norway or Lumos5G sets) for realistic bandwidth. The last three columns say how much the scenario matters for each family.

| Scenario | What to vary | Pass criteria (examples) | WebRTC | HLS / DASH (LL) | MoQ |
|---|---|---|---|---|---|
| Steady link | Bandwidth 300 kbps–50 Mbps | Reaches 80–95% of capacity; no stalls; target latency held | High | High | High |
| Bandwidth step down and back up | e.g. 3 Mbps → 500 kbps for 20 s → 3 Mbps | Time to settle after the drop, and to recover after it returns; freezes or rebuffers during the drop | High | High | High |
| Random loss | 1%, 5%, 10%, 20% | Concealed audio %, video freezes, effective bitrate | High | Medium (TCP absorbs it) | High |
| Bursty loss | Gilbert-Elliott model, 50–500 ms bursts | Freeze count and duration; keyframe requests | High | Medium | High |
| Jitter and reordering | 10–200 ms jitter | Jitter-buffer delay p95, late-loss % | High | Low | High |
| High RTT | 300–800 ms (satellite, far regions) | Join time; latency; ABR stability | High | Medium | High |
| Mobile handover | Wi-Fi to LTE; IP address change | Reconnect time (ICE restart, QUIC connection migration); stall length | High | Medium | High |
| Restrictive networks | Symmetric NAT; UDP blocked; only TCP 443 | Connects at all; time to connect; TURN or fallback used | High | Low | High (fallback still open) |
| Competing traffic | 1–4 TCP flows on the same bottleneck | Fair share, not starved; queue delay p95 | High | Medium | High |
| Flash crowd | 0 → 100k → 1M viewers in minutes | Origin load, cache hit ratio, startup time p95 | Low (SFU capacity) | High | High |
| Large interactive room | 50–1000 participants, active-speaker changes | Server CPU per participant; layer switches; join time | High | n/a | Medium |
| Origin, relay or server failure | Kill a node or region | Viewer recovery time; error rate | High | High | High |
| Encoder or ingest failure | Source drops, comes back | Slate shown; stream resumes without a player restart | Medium | High | High |
| Ad break and discontinuity | SCTE-35 markers, SSAI stitching | No stall at the splice; timeline correct | n/a | High | Low |
| Device diversity | Low-end Android, smart TVs, Safari, older browsers | Startup, CPU, battery, decoder support | High | High | High (browser support) |
| Long session soak | 1–8 hours | Memory, drift, A/V sync | High | High | High |

## Metrics and benchmarks

### Metrics

| Group | Metric | WebRTC | HLS / DASH (LL) | MoQ |
|---|---|---|---|---|
| Latency | Glass-to-glass latency (camera to screen) | Mouth-to-ear p95 (audio), frame end-to-end p95 (video) | Latency to the live edge; LL players report their target and actual latency | End-to-end per subscriber; latency under congestion |
| Startup | Time to first frame | Join time (signaling + ICE + DTLS + first keyframe) | Startup time; exits before video start (EBVS) | Time to first group |
| Smoothness | Stalls | Freeze count and total freeze time; frame rate | Rebuffering ratio and count | Dropped groups; freezes |
| Quality | Picture and sound quality | VMAF, PSNR, SSIM; resolution; audio MOS (POLQA, ViSQOL) | VMAF per rendition; average bitrate; rendition switches | Same as HLS/DASH |
| Audio | Interruptions | Concealed samples %, interruptions (getStats) | Audio gaps | Audio gaps |
| Network | Link behaviour | RTT, loss %, jitter, bandwidth estimate vs capacity, queue delay | Throughput per segment; download time vs segment duration | RTT, loss, relay queue depth |
| Efficiency | Cost to serve | Server CPU per stream; repair overhead (RTX/FEC %) | CDN cache hit ratio; origin egress; cost per viewer-hour | Relay fan-out cost; cache hit ratio |
| Reliability | Failures | Connection failure %; TURN usage % | Playback failure %; HTTP error rate | Session failure %; fallback rate |

### Standards and tools

- **Quality models:** ITU-T P.1203 and P.1204 (QoE and video quality for adaptive streaming); ITU-T G.107 E-model and P.863 POLQA (voice); Netflix VMAF (video).
- **WebRTC:** the W3C `getStats()` API (inbound and outbound RTP stats, freeze counts, jitter-buffer delay); `chrome://webrtc-internals`; testRTC and Spearline (Cyara); KITE (interop); libwebrtc's own test suites; this repository's test bench, which compares against libwebrtc.
- **HLS / DASH:** Apple `mediastreamvalidator` and `hlsreport`; the DASH-IF conformance tool and dash.js reference player; CMCD (CTA-5004), client data sent to the CDN; CMSD (CTA-5006), server data back to the player; QoE analytics from Conviva, Mux Data, NPAW and Bitmovin Analytics.
- **MoQ:** no standard benchmark yet. Teams reuse the HLS/DASH QoE metrics, add relay-level metrics, and run interop tests between draft implementations at IETF hackathons.

### Reference benchmarks

- **ABR research:** Pensieve, BOLA and MPC, evaluated on the FCC and HSDPA traces; Puffer (Stanford), a public live-TV ABR study with real users.
- **Congestion control:** fairness and utilization against TCP Cubic and BBR, tested in Pantheon-style trace runs.
- **Latency:** DASH-IF low-latency test vectors; Apple's LL-HLS sample streams.

## Providers

### WebRTC

| Kind | Providers |
|---|---|
| Commercial platforms (CPaaS) | Twilio Video, Agora, Vonage Video API (formerly OpenTok), Daily, LiveKit Cloud, Amazon Chime SDK and IVS Real-Time, Cloudflare Realtime (formerly Calls), 100ms, Dolby OptiView (formerly Millicast), Red5, Phenix, Wowza, Ant Media |
| Open-source media stacks | libwebrtc (Google, used by Chrome and most native apps), Pion (Go), webrtc-rs and str0m (Rust), aiortc (Python), GStreamer `webrtcbin` |
| Open-source SFUs and servers | LiveKit, mediasoup, Janus, Jitsi Videobridge, MediaMTX, OvenMediaEngine |
| TURN servers | coturn, eturnal, Pion TURN |

### HLS / DASH (and LL)

| Kind | Providers |
|---|---|
| CDNs | Akamai, Cloudflare, Amazon CloudFront, Fastly, Google Media CDN, Edgio (assets sold after its 2024 bankruptcy) |
| Video platforms | AWS Elemental (MediaLive, MediaPackage), Amazon IVS, Mux, Brightcove, Kaltura, JW Player, Vimeo, Cloudflare Stream, Google Cloud Live Stream API |
| Encoding and packaging | Harmonic, AWS Elemental, Bitmovin, Wowza, Ateme |
| Commercial players | THEOplayer (Dolby), Bitmovin Player, JW Player |
| Open-source tools | FFmpeg, GStreamer, Shaka Packager, GPAC (MP4Box), Bento4 |
| Open-source players | hls.js, dash.js (DASH-IF reference), Shaka Player, Video.js, Media3/ExoPlayer (Android); Apple AVPlayer is built in but not open source |
| Open-source servers | SRS, MediaMTX, OvenMediaEngine (LL-HLS), nginx-rtmp |

### MoQ

| Kind | Providers |
|---|---|
| Standards body | IETF MoQ working group: MoQ Transport, plus the LOC container and streaming-format drafts |
| Commercial | Cloudflare (MoQ relay network); CDN and streaming vendors are running trials |
| Open source | moq-rs and moq-js (moq.dev, Luke Curley, originally Twitch's Warp), moxygen (Meta, C++), and other draft implementations from the IETF interop events |

## Choosing and convergence

| If you need | Choose |
|---|---|
| A conversation: two-way, under 500 ms | WebRTC |
| Millions of viewers, DRM, ads, every TV and phone | HLS / DASH |
| Live sports or betting at scale, a few seconds behind | LL-HLS / LL-DASH |
| Sub-second to a large audience, and you can run on QUIC | MoQ (early), or WebRTC with cascaded SFUs today |

Most real systems mix them:
- **Ingest by one protocol, deliver by another.** WebRTC ingest (WHIP, RFC 9725) or SRT/RTMP into a packager, then LL-HLS/DASH out to the audience.
- **Promote a viewer to a participant.** Viewers watch on LL-HLS or MoQ and switch to WebRTC when they go on stage. Amazon IVS works this way, with its low-latency and real-time products.
- **MoQ's pitch is to collapse the stack.** One protocol for contribution, interactive and large-audience delivery, with caching relays.

Open questions for MoQ as of late 2026:
- Is the transport stable? It is still an IETF draft.
- Is WebTransport supported in every browser? Chromium and Firefox have it; Safari support was still arriving (verify).
- What happens where UDP is blocked?
- How will DRM, ads and end-to-end encryption through relays work?
- Is there a common packaging format, LOC or CMAF?

## Sources (to check before citing)

- WebRTC: W3C WebRTC 1.0 Recommendation (2021); IETF RFC 8825–8835 (2021); WHIP, RFC 9725 (2025)
- HLS: RFC 8216, and the draft second edition with LL-HLS (draft-pantos-hls-rfc8216bis)
- DASH: ISO/IEC 23009-1; CMAF, ISO/IEC 23000-19; DASH-IF low-latency guidelines
- MoQ: IETF MoQ working group (datatracker.ietf.org/wg/moq), draft-ietf-moq-transport
- QoE: ITU-T P.1203, P.1204, G.107, P.863; CTA-5004 (CMCD); CTA-5006 (CMSD)
