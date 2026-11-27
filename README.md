# WayDesk

Remote desktop for Linux Wayland sessions, written in Go. It captures one monitor through the XDG Desktop Portal and streams it to a browser over WebRTC with H.264 encoding. Mouse and keyboard input go back over a data channel and are replayed through virtual uinput devices.

## Problem

Most remote desktop tools were built for X11. On Wayland, applications can't read the screen or inject input directly. Screen capture has to go through the XDG Desktop Portal and PipeWire, and input needs a separate route. Some portal backends also return incomplete data. On Hyprland, for example, every monitor reports position `0,0`, so clicks land on the wrong screen.

## How it works

```
 Wayland compositor
        │  XDG Desktop Portal (D-Bus): CreateSession → SelectSources → Start → OpenPipeWireRemote
        ▼
 PipeWire fd + node id
        │
        ▼
 GStreamer: pipewiresrc → nvh264enc (low-latency, CBR) → h264parse → appsink
        │  H.264 access units
        ▼
 pion/webrtc video track ──────────────►  Browser (built-in HTML player)
                                               │
 uinput virtual keyboard / mouse / touchpad ◄──┘  DataChannel "control" (JSON input events)
```

| Package | Responsibility |
|---|---|
| `internal/portal` | D-Bus client for the ScreenCast portal: session setup, source selection, PipeWire fd |
| `internal/capture` | GStreamer pipeline from PipeWire to hardware H.264 (NVENC) |
| `internal/net` | WebRTC session (pion), HTTP signaling server on `:8080`, embedded browser player |
| `internal/input` | Virtual keyboard, relative mouse and an absolute "touchpad" for click positioning (uinput) |
| `internal/ui` | GTK3 layer-shell overlay that draws the remote cursor on the shared monitor |
| `cmd/waydesk` | Wiring, signal handling, graceful shutdown |

### Problems I solved along the way

- **Multi-second video delay.** Pion computes RTP timestamps from the wall clock when no sample duration is given. With the variable frame rate PipeWire produces, those timestamps jumped and the browser's jitter buffer grew to about 6 seconds. Writing each sample with a fixed 16 ms duration (about 60 fps) brought it back to real time (`internal/net/webrtc.go`).
- **Wrong monitor offsets on Hyprland.** `xdg-desktop-portal-hyprland` reports `0,0` for every monitor. WayDesk matches the stream size against `hyprctl monitors -j` to find the real offset, so remote clicks land on the right screen.
- **Absolute clicks with uinput.** A relative mouse can't land on an exact pixel. WayDesk creates a virtual touchpad that covers the whole desktop. It maps normalized browser coordinates to stream pixels, adds the monitor offset, and moves the cursor there.
- **Threading.** GTK needs the main OS thread. The portal, capture and WebRTC code runs in its own goroutine and shuts down cleanly on SIGINT/SIGTERM through a shared context.

## Running

Requirements: Linux with a Wayland compositor, PipeWire, xdg-desktop-portal plus a backend for your compositor, GStreamer with `nvh264enc` (NVIDIA GPU), GTK3 and gtk-layer-shell, write access to `/dev/uinput`, and Go 1.26 or newer.

```bash
make build                 # → bin/waydesk
./bin/waydesk              # pick a monitor in the portal dialog
./bin/waydesk -log-format json -timeout 30s
```

Then open `http://<host-lan-ip>:8080` from another device on the same network.

## Status

Working on my setup (Hyprland + NVIDIA):

- Portal handshake
- Hardware-encoded H.264 stream to the browser
- Mouse, wheel and keyboard input
- Cursor overlay

Known limitations:

- **No authentication or encryption on the signaling page.** Anyone on the same network who can reach port 8080 can view and control the desktop. Use it only on a trusted LAN.
- NVIDIA only (`nvh264enc`). A VA-API / software encoder fallback is not implemented.
- Monitor offset detection and desktop size use `hyprctl`, so other compositors fall back to `0,0` and 1920×1080.
- One viewer at a time, one monitor per session.
- No automated tests yet.

Planned:

- A token on the signaling endpoint
- VA-API / x264 fallback
- Portal RemoteDesktop / libei input instead of raw uinput
- Tests for coordinate mapping and the portal response parsing

## License

MIT
