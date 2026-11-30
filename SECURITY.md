# Security Policy

## Supported Versions

Only the latest published releases of **VANTS PC Launcher** (`v*`) and **VANTS Clipper** (`clipper-v*`) receive security updates and installer integrity patches:

| Application | Release Tag | Supported |
| --- | --- | --- |
| VANTS PC Launcher (`VANTS-Setup-*.exe`) | Latest `v1.3.x` | :white_check_mark: Yes |
| VANTS Clipper (`VANTS-Clipper-Setup-*.exe`) | Latest `clipper-v1.3.x` | :white_check_mark: Yes |
| Older versions | `< 1.3.0` | :x: No |

## Verifying Installer Integrity

Every release published in `feispla/Vants-Releases` includes a cryptographic checksum file (`SHA256SUMS.txt` for VANTS Launcher and `CLIPPER-SHA256SUMS.txt` for VANTS Clipper). The official PowerShell installer (`install.ps1`) verifies the SHA-256 hash before executing any binary.

You can also verify manually in PowerShell:

```powershell
Get-FileHash .\VANTS-Setup-1.3.4.exe -Algorithm SHA256
```

## Reporting a Vulnerability

Please **do not** open public GitHub issues for security vulnerabilities, anti-cheat bypasses, token leaks, or installer tampering.

Instead, report vulnerabilities privately through one of these channels:

1. **GitHub Private Vulnerability Reporting (Preferred):** use the **Security → Advisories → Report a vulnerability** tab in this repository.
2. **Email:** `contacto@vants.cc` with the subject `[SECURITY] VANTS Windows Release`.

Please include:
- Affected application and version (`v*` or `clipper-v*`)
- Steps to reproduce or proof of concept
- Potential impact

### Response Timeline

- **Acknowledgment:** within 48 hours.
- **Triage & fix plan:** within 5 business days.
- **Patch release:** published to `feispla/Vants-Releases` with updated SHA-256 checksums and WinGet manifests once verified.
