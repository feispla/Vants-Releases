# VANTS PC — Official Windows Releases

Official public distribution repository for **VANTS** desktop installers (`VANTS-Setup-*.exe`), Electron auto-update metadata (`latest.yml`), `SHA256SUMS.txt` checksums, and **Windows Package Manager (WinGet)** manifests by [VANTS GAMES](https://vants.cc).

> Source code is maintained in a private repository under the `VANTSGAMES` organization. This public repository distributes only verified compiled Windows installers and checksums.

---

## Quick Install (Windows PowerShell)

```powershell
irm https://raw.githubusercontent.com/feispla/Vants-Releases/main/install.ps1 | iex
```

Or download **`VANTS-Setup-*.exe`** (1-click NSIS installer) directly from [Releases](https://github.com/feispla/Vants-Releases/releases/latest).

## WinGet (Windows Package Manager)

```powershell
winget install VANTSGAMES.Banter
```

## Key Features

- **1-Click Windows Installer (NSIS):** installs per-user (`%LOCALAPPDATA%\Programs\VANTS`) and launches automatically.
- **Auto-Updates:** verified updates served from `latest.yml` in this repository.
- **SHA-256 Verification:** every release includes `SHA256SUMS.txt` verified automatically by `install.ps1`.
- **VANTS Ecosystem:** tournaments, community chat, clips, and VANTS PC Shield telemetry for competitive play.

## Support, License & Privacy

- **Publisher:** VANTS GAMES ([https://vants.cc](https://vants.cc))
- **Support / Bug Reports:** [GitHub Issues](https://github.com/feispla/Vants-Releases/issues)
- **Privacy Policy:** [https://vants.cc/privacidad](https://vants.cc/privacidad)
- **License:** Proprietary
