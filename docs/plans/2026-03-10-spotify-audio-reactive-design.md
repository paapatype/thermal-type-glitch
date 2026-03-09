# Spotify Audio-Reactive Thermal Glitch — Design

## Problem
The thermal glitch visualizer is manually controlled. We want it to react to music in real-time, driven by Spotify playback.

## Constraints
- Spotify Audio Features/Analysis APIs deprecated for new apps (Nov 2024)
- Web Playback SDK doesn't expose raw audio (DRM)
- Solution: microphone capture via Web Audio API for real-time FFT

## Architecture

```
Spotify PKCE Auth → Web Playback SDK (playback + metadata)
Microphone → Web Audio API → AnalyserNode → FFT frequency bins
FFT → Band extraction (sub-bass, bass, mids, treble, peaks)
Bands → Parameter mapping engine → Thermal Glitch config
```

## Audio Band → Parameter Mapping

| Band | Hz Range | Parameters |
|------|----------|------------|
| Sub-bass | 20–80 | X displacement, Y jitter, gap range |
| Bass | 80–250 | Cycle speed, consolidation, bloom |
| Low-mids | 250–500 | Slice count, height variance, refresh |
| Mids | 500–2k | Temperature, color jitter, brightness |
| High-mids | 2k–6k | CRT density, chromatic, grain |
| Treble | 6k–20k | Tears, flash, dither |
| Transients | Peak detect | Heat distortion spikes |
| Energy | RMS | Frame rate, transition speed |

## BPM Detection
- Simple peak detection on bass band
- Track inter-onset intervals, compute median BPM
- Lock cycle duration to beat period
- High BPM (>130): fast, chaotic. Low BPM (<90): slow, molten.

## Three Modes
1. **Spotify** — Auth, playback, mic-reactive
2. **Mic Only** — No Spotify, reacts to ambient audio
3. **Manual** — Current editor, no audio

## UI Structure
- Glass panel with three tabs: Player · Audio · Editor
- Player: album art, track info, progress, controls
- Audio: live frequency bars, sensitivity, BPM readout, band mapping toggles
- Editor: existing manual controls (show live audio-driven values)
- Panel fully collapsible (Tab key / toggle button)
- Mobile: bottom sheet, compact player, swipeable tabs

## Auth
- PKCE flow, client-side only
- Configurable Client ID (user provides)
- Scopes: streaming, user-read-email, user-read-private, user-read-playback-state, user-modify-playback-state
- Premium required for Web Playback SDK

## Mic Permission
- Clean modal on first audio-reactive use
- Privacy explanation
- Graceful fallback to Manual if denied
