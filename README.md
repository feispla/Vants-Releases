# VANTS GAMES — Official Windows Releases (Launcher + Clipper)

Unified official public distribution repository for the **VANTS GAMES** Windows desktop suite ([https://vants.cc](https://vants.cc)):

- **VANTS PC Launcher (`v*`):** official Electron desktop client (`VANTS-Setup-*.exe`, `latest.yml`, `SHA256SUMS.txt`).
- **VANTS Clipper (`clipper-v*`):** Instant Replay (F8), Medal Auto-Clipping, VALORANT beat-sync montage editor, SoundCloud audio mixing, and YouTube Shorts agent (`VANTS-Clipper-Setup-*.exe`, `CLIPPER-SHA256SUMS.txt`).

> Source code lives under the `VANTSGAMES` organization: [`VANTS-desktop`](https://github.com/VANTSGAMES/VANTS-desktop) (private) and [`VANTS-Clipper`](https://github.com/VANTSGAMES/VANTS-Clipper) (public). This repository only distributes verified Windows installers, checksums, and WinGet manifests.
>
> The **VANTS PC** WinGet package is `VANTSGAMES.VANTS` (formerly `VANTSGAMES.Banter`). It has not been accepted into `microsoft/winget-pkgs` yet, so `winget install VANTSGAMES.VANTS` will work once it is.

<!-- ecosistema-vants:inicio -->
## Ecosistema VANTS

Estás en **`feispla/Vants-Releases`** (en rojo en el diagrama). Todos los productos se llaman **VANTS** o **VANTS GAMES**.

```mermaid
flowchart LR
  jug(["Jugadores"])
  subgraph PC["En el PC o el móvil"]
    desktop["VANTS PC · Windows<br/>VANTS-desktop"]
    clipper["VANTS Clipper<br/>VANTS-Clipper"]
    mobile["VANTS Android<br/>VANTSmobile"]
  end
  subgraph NUBE["Cloudflare"]
    web["vants.cc + int.vants.cc<br/>VANTSGames-web"]
    core["ai.vants.cc · gateway<br/>vantscore"]
    bot["Bot Discord · bot.vants.cc<br/>VANTS-Bus"]
    cloud["clips.vants.cc<br/>VANTScloud"]
    faceit["Webhook FACEIT<br/>VANTS-faceit-webhook"]
    bus[("vants-bus<br/>bus de eventos")]
    d1[("D1 vants-db")]
  end
  subgraph APARTE["Proyectos aparte"]
    studio["servicios.vants.cc<br/>VANTSstudio"]
    track["VANTS Track<br/>VANTStrack"]
  end
  releases["Descargas<br/>Vants-Releases"]
  store["Microsoft Store"]
  discord["Discord"]
  fit["FACEIT"]

  jug --> desktop & web & mobile & discord
  clipper -.->|va dentro del instalador| desktop
  desktop -->|tag vX.Y.Z| releases
  clipper -->|tag clipper-vX.Y.Z| releases
  releases -->|descarga y auto-actualización| desktop
  desktop -.->|paquete MSIX| store
  desktop -->|login, Shield, perfiles| web
  desktop & clipper -->|subir clips| cloud
  cloud --> web
  mobile --> web
  web --> d1
  web -->|consola IA| core
  core <--> bus
  bot <--> bus
  bot <--> discord
  fit --> faceit --> bus
  faceit --> d1

  classDef actual fill:#dc2626,stroke:#fff,color:#fff,stroke-width:2px
  class releases actual
```

| Repositorio | Qué es | Dónde corre | Cómo se publica |
| --- | --- | --- | --- |
| [`VANTSGAMES/VANTSGames-web`](https://github.com/VANTSGAMES/VANTSGames-web) | Web oficial y API: torneos, perfiles, clips, VANTS Control | vants.cc · int.vants.cc (Workers `vants` y `vants-integraciones`) | Push a `main` → despliega vants.cc |
| [`VANTSGAMES/VANTS-desktop`](https://github.com/VANTSGAMES/VANTS-desktop) | VANTS PC: app de escritorio para Windows (Electron), incluye VANTS Clipper y VANTS Shield | PC del jugador (`VANTS.exe`) | Tag `vX.Y.Z` → instalador en Vants-Releases · MSIX a mano en Partner Center |
| [`VANTSGAMES/VANTS-Clipper`](https://github.com/VANTSGAMES/VANTS-Clipper) | VANTS Clipper: Instant Replay F8, clips y Shorts (Python) | PC del jugador, dentro de VANTS PC | Tag `vX.Y.Z` → `clipper-vX.Y.Z` en Vants-Releases |
| **[`feispla/Vants-Releases`](https://github.com/feispla/Vants-Releases)** | Descargas públicas: instaladores, `latest.yml` y checksums | GitHub Releases | Lo rellenan los workflows de VANTS-desktop y VANTS-Clipper |
| [`feispla/vantscore`](https://github.com/feispla/vantscore) | VANTS AI: consola multiagente y AI Gateway | ai.vants.cc · gateway.vants.cc | Push a `main` → despliega ai.vants.cc |
| [`VANTSGAMES/VANTS-Bus`](https://github.com/VANTSGAMES/VANTS-Bus) | Bot de Discord `vantsbot` conectado al bus de eventos | bot.vants.cc | Push a `main` → Cloudflare Workers Builds |
| [`feispla/VANTScloud`](https://github.com/feispla/VANTScloud) | Almacén de clips de VANTS PC y Clipper | clips.vants.cc (`vants-clipper-cloud`) | Push a `main` que toque `src/` → despliega |
| [`VANTSGAMES/VANTS-faceit-webhook`](https://github.com/VANTSGAMES/VANTS-faceit-webhook) | Recibe los webhooks de FACEIT y los pasa al bus | vants.cc/api/webhooks/faceit | Push a `main` → despliega |
| [`feispla/VANTSmobile`](https://github.com/feispla/VANTSmobile) | VANTS Android nativa (Kotlin + Compose) | Móvil Android (`com.vants.app`) | CI de GitHub genera el APK |
| [`feispla/VANTSstudio`](https://github.com/feispla/VANTSstudio) | Web de servicios (creación web, soporte, asistente 24/7) | servicios.vants.cc (`vants-servicios`) | `npm run deploy` a mano |
| [`feispla/VANTStrack`](https://github.com/feispla/VANTStrack) | VANTS Track: prototipo de tracker y perfil del jugador | Local (`node server.js`) | Sin despliegue automático |

**Nombres antiguos.** GitHub redirige los nombres viejos, pero usa siempre el actual:

| Antes | Ahora |
| --- | --- |
| `VANTSGAMES/banter`, «Banter» | `VANTSGAMES/VANTS-desktop` · **VANTS PC** |
| `VANTSGAMES/VANTSbot-cf`, `VANTSGAMES/vants-bus` | `VANTSGAMES/VANTS-Bus` (Worker `vantsbot`) |
| `feispla/App-Android` | `feispla/VANTSmobile` |
| `feispla/Clipper-Releases` | `feispla/VANTScloud` (los instaladores de Clipper están en `feispla/Vants-Releases`) |
| `feispla/VANTS-servicios` | `feispla/VANTSstudio` |
| WinGet `VANTSGAMES.Banter` | WinGet `VANTSGAMES.VANTS` |
<!-- ecosistema-vants:fin -->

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
winget install VANTSGAMES.VANTS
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
