# Plan: kyber-vr

## Goal

An **open source, lower-latency alternative to Virtual Desktop** for playing PC VR games on a **Meta Quest 3**, built on **[Kyber](https://kyber.tech/)** (VideoLAN ecosystem: QUIC, FEC, push-based pipeline, shared clock) instead of a custom transport.

**Success metric:** measured **motion-to-photon** and **glass-to-glass** latency **lower than Virtual Desktop** on the same PC, router and headset, with a reproducible measurement method published in this repo.

**Disambiguation:** "Kyber" here is the VideoLAN low-latency streaming stack, **not** the lattice-based KEM.

## Status of upstream XR support (checked 2026-11-03)

- Kyber's public README lists **Windows, Linux, macOS and browser** clients as available; **Android and iOS are "Published soon"**. A `kyber-android` repo is referenced but not public.
- **No public XR / OpenXR / Quest component** exists in Kyber's code or changelog (up to 0.29.0, 2026-10-08). The XR page on kyber.tech is product positioning only.
- **Consequence:** kyber-vr builds its own XR layer on top of Kyber's Rust core crates (`kyctl`, `kymux`, `kynput`, `kymedia`). If Kyber later publishes an Android/XR client, reassess and reuse.

## Architecture (all Rust; C/C++ only as consumed upstream)

```mermaid
flowchart LR
  game[OpenXR game] --> kxr[KyberXR runtime - Windows]
  kxr -- frames --> enc[kymedia encode - NVENC/AMF]
  enc -- video --> mux[kymux over QUIC]
  mux --> client[Quest 3 native client]
  client -- pose and inputs --> mux
  mux -- pose --> kxr
  client --> dec[MediaCodec decode] --> comp[OpenXR compositor + reprojection]
```

| Component | Role | Language / deps |
|-----------|------|-----------------|
| **KyberXR** (PC) | OpenXR runtime replacing SteamVR for OpenXR games (same approach as VDXR). Exposes swapchains, receives headset pose, hands rendered frames to Kyber encode. | Rust (`openxr-sys` types), D3D11 first, D3D12/Vulkan later |
| **Kyber host side** | Encode + mux + transport | Kyber crates (`kymedia`, `kymux`, `kyctl`) |
| **Quest client** | Native Android OpenXR app: receives stream, hardware decode, reprojection with predicted pose, sends pose/controllers at headset rate | Rust (`openxr` with Khronos loader built statically, `ndk`, MediaCodec), Kyber client crates cross-compiled to `aarch64-linux-android` |
| **SteamVR driver** (later) | Compatibility with OpenVR-only games (e.g. Half-Life: Alyx) | Rust + OpenVR driver interface (ALVR as reference) |

## Milestones

0. **Baseline measurements** — measure Virtual Desktop (SteamVR and VDXR) and ALVR on the reference setup, using their built-in performance statistics (VD overlay, ALVR statistics). kyber-vr will expose the same per-stage figures through its own overlay and logs (#8). Without this baseline, "faster than VD" cannot be claimed.
1. **Upstream bootstrap** — re-pin on `kyber.stream` 0.29.0, build `kyber-desktop` (Linux/WSL2, then Windows cross-build). Quick test: `kyber-web` in the Quest browser for a flat-desktop latency datapoint.
2. **Quest native client (flat)** — Rust OpenXR app on Quest 3 showing a Kyber stream on a quad layer. Main technical risk: compiling Kyber client crates for Android without a public `kyber-android`.
3. **Pose loop + stereo test scene** — pose uplink over `kymux`, stereo test renderer on PC (no game), first motion-to-photon numbers.
4. **KyberXR runtime** — OpenXR runtime on Windows (D3D11 first); first OpenXR games playable.
5. **Latency optimisations** — sliced encoding/sending, zero buffering end to end, pose prediction aligned on Kyber's clock, encoder-side foveation, Wi-Fi 6E tuning.
6. **SteamVR driver** — compatibility with OpenVR-only titles.

Cross-cutting: **performance overlay + latency logging** (#8) and **third-party testing on Nvidia GPUs** (#9).

## Reference test setup and hardware support

- **Dev machine:** AMD Radeon RX 6800 (RDNA 2) → **AMF** encoder, H.264 / HEVC only (no AV1 encode on RX 6000).
- **Network:** PC wired by Ethernet to a Livebox 7 (Wi-Fi 5, 5 GHz); headset used in the office one floor above the box, which is the real day-to-day playing condition. All apps are compared in the same conditions, so the comparison stays fair; a better network is not a prerequisite.
- **GPU vendors:** both **NVENC** (Kyber's default) and **AMF** must be supported. Encoding goes through Kyber, so kyber-vr has no vendor-specific encode code. Nvidia is validated by community testers (#9).
- **Codec:** user-selectable (H.264 / HEVC, AV1 when supported by the GPU), as in Virtual Desktop.

## User-facing settings (parity with Virtual Desktop / ALVR)

Settings offered by the reference apps, to match or deliberately differ from:

| Setting | Virtual Desktop | ALVR | kyber-vr plan |
|---------|-----------------|------|---------------|
| Resolution / quality preset | yes | yes | yes |
| Refresh rate (up to 120 Hz) | yes | yes | yes |
| Bitrate | fixed + automatic | constant or adaptive | fixed + adaptive (Kyber dynamic bitrate) |
| Codec | H.264, H.264+, HEVC, HEVC 10-bit, AV1 | H.264, HEVC, AV1, 10-bit | user choice, limited to what the GPU encodes |
| Frame interpolation | Synchronous Spacewarp | — | later, after M5 |
| Foveated encoding | — | fixed foveated rendering | M5 |
| Sharpening / gamma / colour | yes | colour correction | later |
| Frame buffering | — | configurable buffer | **minimal, off by default**: every buffered frame adds latency |
| Runtime choice | SteamVR or VDXR | SteamVR | KyberXR (M4) or SteamVR driver (M6) |
| Performance overlay | yes, per-stage latency | statistics graphs | yes, same breakdown as VD (#8) |

## Measurement method

- Software timestamps at each stage (capture, encode, network, decode, display), on Kyber's synchronized clock, shown in an in-headset overlay and recorded in logs (#8).
- Logs: averages by default (one line per second + end-of-session summary); per-frame detail only when enabled in settings.
- Baselines from Virtual Desktop's performance overlay and ALVR's statistics, same location and network.
- Limitation: software timestamps don't include the headset panel's own display time; it is identical across apps, so it does not bias the comparison.

## Risks

- **AMF latency:** AMF is still marked experimental in Kyber and historically slower than NVENC (0.29.0 reduced AMF encode latency). Watch it closely in M0/M2 numbers.
- **Android client crates:** no public `kyber-android` (see M2).

## Licensing

- **Kyber** is dual-licensed **AGPL-3.0-or-later** or commercial (`LicenseRef-Kyber-Commercial OR AGPL-3.0-or-later`). Since kyber-vr links Kyber, **kyber-vr is AGPL-3.0-or-later**.
- **Reusable references:** ALVR (**MIT**) and VirtualDesktop-OpenXR / VDXR (**MIT**) are compatible: MIT code may be included in an AGPL project if its copyright and permission notices are kept. Check VDXR's `THIRD_PARTY` file before copying any component.
- **Khronos OpenXR loader / SDK:** Apache-2.0, compatible with AGPLv3.
- **Avoid:** Meta's proprietary OVR / Mobile SDK (not AGPL-compatible for distribution). Use standard OpenXR only.
- **Upstream contributions** to Kyber require their CLA; external contributions are not open yet per upstream README.

## Non-goals (initial phase)

- A second custom transport next to Kyber for the same streams.
- Headsets other than Quest 3 before milestone 5.

## References

- Kyber: [kyber.tech](https://kyber.tech/), [gitlab.com/kyber.stream](https://gitlab.com/kyber.stream), mirror used for verification: [github.com/moha-bekh/kyber](https://github.com/moha-bekh/kyber)
- [VirtualDesktop-OpenXR (VDXR)](https://github.com/mbucchia/VirtualDesktop-OpenXR) — OpenXR runtime reference
- [ALVR](https://github.com/alvr-org/alvr) — PC VR streaming, SteamVR driver and Quest client reference
- [questkit](https://github.com/Josh-Archer/questkit) — Rust crates for Quest (OpenXR, MediaCodec)
- [linux-quest PR #56](https://github.com/Josh-Archer/linux-quest/pull/56) — static Khronos loader on Quest 3 from Rust
