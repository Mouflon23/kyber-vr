# Upstream scope (pinned for kyber-vr)

Records which Kyber namespace, repositories and versions kyber-vr targets. Update when moving pins.

## Canonical namespace: `gitlab.com/kyber.stream`

Updated 2026-11-03. The main Kyber README now points to **`gitlab.com/kyber.stream`** (`apps/kyber-desktop`, `apps/kyber-installer`, wiki, FAQ). The older `gitlab.com/kyber` paths used in the previous version of this file are superseded.

Note: anonymous GitLab API listing of the group may return an empty set; that does not mean the repositories are private. Verify by cloning.

## Desktop host + client: `apps/kyber-desktop`

- **Repository:** https://gitlab.com/kyber.stream/apps/kyber-desktop
- **Target version:** **0.29.0** (released 2026-10-08). Commit SHA: to record after the first successful clone and build.
- **Previous pin:** 0.26.0 (`4578ad30cc081c3f760946dafea8c35a1f37fb6c`, on `gitlab.com/kyber`).
- **Toolchain:** Rust 1.89.0 (per changelog 0.20.0), Debian/Ubuntu build host. Windows binaries are cross-built with `./build-win32.sh` (mingw-w64) from Linux; use WSL2 or a Linux VM on Windows.
- **Notable since 0.26.0:** WebSocket transport in kymux, GStreamer grab backend, macOS server, cancel-safe kymux protocols, x264 4:4:4.

## Core crates (integration surface for kyber-vr)

| Crate | Role |
|-------|------|
| `kyctl` | Control plane: connection setup, auth, orchestration |
| `kymux` | Data plane: video, audio, inputs over QUIC |
| `kynput` | Input capture/injection (keyboard, mouse, gamepad, clipboard) |
| `kymedia` | Capture, encode/decode, mux |
| `kyutil` | Shared utilities (IPC, logging) |

## Clients not yet public

- `kyber-android`, `kyber-ios`: referenced in the main README, marked "Published soon". No XR/OpenXR client is public (checked 2026-11-03).

## License

`LicenseRef-Kyber-Commercial OR AGPL-3.0-or-later`. Contributions upstream require Kyber's CLA.
