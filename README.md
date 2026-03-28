# f0rLorN Audio

**Professional-grade microphone processing and headset enhancement for Windows.**
Built for streamers, gamers, and content creators who want studio-quality audio without paying for a hardware DSP.

---

## Download

> **[⬇ Download f0rLorN Audio 1.0.0.exe](../../releases/latest)**

Free. No account. No serial key. Just run — nothing to install.

---

## What It Does

### MIC Tab — Microphone Processing
Route your microphone through f0rLorN Audio and into any app (Discord, OBS, Valorant, etc.) with real-time effects:

| Effect | What it does |
|--------|-------------|
| **Noise Gate** | Cuts background noise when you're not speaking |
| **8-Band EQ** | Shape your voice frequency by frequency |
| **Saturation** | Add warmth and presence to thin-sounding mics |
| **Reverb** | Room ambiance — subtle or dramatic |
| **Compressor** | Even out loud/quiet dynamics automatically |
| **Limiter** | Hard ceiling — prevents clipping and peaking |

Includes presets: `BROADCAST`, `GAMING`, `PODCAST`, `STREAMING`.
Save your own presets. Load them with one click.

### HEADSET Tab — Headphone / IEM Enhancement
Capture your game/system audio and process it before it reaches your ears:

- **PHANTOM MODE** — Optimized for your exact headphone model + game genre (FPS footstep enhancement, spatial widening)
- **PURE MODE** — Flat correction for your headphone's frequency response
- **MANUAL MODE** — Full control over spatial width, footstep booster, EQ, compressor, and limiter

---

## How It Works

f0rLorN Audio uses **VB-CABLE** (a free virtual audio device) as the bridge between your microphone and your apps.

```
Your Mic → f0rLorN Audio (processes) → CABLE Input (virtual) → Discord / OBS reads CABLE Output
```

The app installs VB-CABLE for you automatically — no manual setup needed.

---

## Requirements

- Windows 10 / 11 (64-bit)
- A real microphone
- ~200MB disk space

---

## Setup (30 seconds)

1. Download and run `f0rLorN Audio 1.0.0.exe` — no installation needed
2. Launch the app — it will prompt you to install VB-CABLE if not already installed
3. **MIC tab:** Set input = your real microphone, output = CABLE Input
4. In Discord/OBS, set microphone input = **CABLE Output**
5. Hit the power button — you're live

---

## Screenshots

<!-- Add screenshots here after first release -->

---

## FAQ

**Does it work with Discord?**
Yes. Set Discord's input device to "CABLE Output (VB-Audio Virtual Cable)".

**Does it work with OBS?**
Yes. Add an Audio Input Capture source, select "CABLE Output".

**Will it affect gaming performance?**
No. The audio engine runs in a separate Python process at low CPU priority.

**Is it open source?**
The compiled release is free to use. Source code is not published.

---

## Credits

Developed by **f0rLorN**. Built with Electron, Python (sounddevice + numpy + scipy), and VB-CABLE by VB-Audio Software.
