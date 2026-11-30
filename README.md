# VANTS GAMES — Official Windows Releases (Launcher + Clipper)

Unified official public distribution repository for the **VANTS GAMES** Windows desktop suite ([https://vants.cc](https://vants.cc)):

- **VANTS PC Launcher (`v*`):** official Electron desktop client (`VANTS-Setup-*.exe`, `latest.yml`, `SHA256SUMS.txt`).
- **VANTS Clipper (`clipper-v*`):** Instant Replay (F8), Medal Auto-Clipping, VALORANT beat-sync montage editor, SoundCloud audio mixing, and YouTube Shorts agent (`VANTS-Clipper-Setup-*.exe`, `CLIPPER-SHA256SUMS.txt`).

> Source code for both applications is maintained privately under the `VANTSGAMES` organization (`Vants-desktop` and `VANTS-Clipper`). This public repository distributes only verified compiled Windows installers, checksums, and WinGet manifests.

---

## Quick Install — Full Suite (Launcher + Clipper)

Run in Windows PowerShell (installs both **VANTS Launcher** and **VANTS Clipper**, verifies SHA-256 checksums, and opens VANTS automatically):

```powershell
irm https://raw.githubusercontent.com/feispla/Vants-Releases/main/install.ps1 | iex
```

Or download installers directly from [Releases](https://github.com/feispla/Vants-Releases/releases):
- **VANTS Launcher:** latest `v*` release (`VANTS-Setup-*.exe`, 1-click NSIS installer)
- **VANTS Clipper:** latest `clipper-v*` release (`VANTS-Clipper-Setup-*.exe`, Inno Setup installer)

## WinGet (Windows Package Manager)

```powershell
winget install VANTSGAMES.Banter
winget install VANTSGAMES.VANTSClipper
```

Optional dependency for VANTS Clipper (FFmpeg for 9:16 export & montage rendering):
```powershell
winget install Gyan.FFmpeg
```

## Support, License & Privacy

- **Publisher:** VANTS GAMES ([https://vants.cc](https://vants.cc))
- **Support / Bug Reports:** [GitHub Issues](https://github.com/feispla/Vants-Releases/issues)
- **Privacy Policy:** [https://vants.cc/privacidad](https://vants.cc/privacidad)
- **Licenses:** VANTS Launcher (Proprietary) · VANTS Clipper (MIT)
