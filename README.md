# 🛡️ RobRun-HardwareIDAuditor

<div align="center">

### A C++20 system fingerprint, SMBIOS UUID, and hardware telemetry auditor built for clean RobRun privacy verification on Windows 10 & 11.

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-experimental-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Vulkan-1.3-AC162C?logo=vulkan&logoColor=white" alt="Vulkan">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/status-active%20development-yellow?style=flat-square" alt="Status">
</p>

<img width="100%" alt="RobRun-HardwareIDAuditor" src="https://i.postimg.cc/xC5q9zg7/banner.png" />

</div>

<p align="center">
  <a href="../../releases/latest/download/RobRun-HWIDAuditor.zip">
    <img src="https://img.shields.io/badge/⬇️%20DOWNLOAD%20ROBRUN--HWIDAUDITOR.ZIP-Windows%20x64%20(Latest)-2EA44F?style=for-the-badge" alt="Download RobRun-HWIDAuditor.zip">
  </a>
</p>

<p align="center">
  <a href="../../releases/latest/download/RobRun-HWIDAuditor.zip"><b>Direct Download: RobRun-HWIDAuditor.zip (Windows x64)</b></a> ·
  <a href="../../releases">All Releases</a> ·
  <a href="../../issues">Report an Issue</a>
</p>

> **Built for ROB RUN (RobRun / Rob Run) by Kefir on Windows 10 & 11 (Steam).** Following Kefir's restricted server updates requiring TPM 2.0 and Secure Boot, misconfigured BIOS flags can block matchmaking. HardwareIDAuditor verifies full system compliance in one read-only scan. 100% external & anti-cheat safe (**Easy Anti-Cheat & TPM 2.0 compatible** — zero game binary modification, zero memory hooks, automatic stock backup).

> **Bought used PC parts or reinstalled Windows and want to see every hardware identifier exposed to local apps?** Reads SMBIOS tables, volume serials, GPU UUIDs, and adapter MAC addresses in one clean TOML-configured report.

---

## 💻 System requirements

| | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit (22H2) | Windows 11 64-bit (24H2 / 25H2+) |
| **CPU** | 4 cores, x86-64 | 6+ cores, AVX2 |
| **GPU** | DirectX 11 / Vulkan 1.2 | DirectX 12 / Vulkan 1.3 |
| **RAM** | 8 GB | 16 GB |
| **Storage** | 50 MB free | NVMe SSD |
| **Drivers** | Latest GPU driver | Latest GPU driver |

> [!TIP]
> **Run as Administrator for full SMBIOS & NVMe controller visibility.** Standard user mode still reads network MACs, volume IDs, and registry telemetry keys.

## Quick start

1. **Grab** the newest `RobRun-HWIDAuditor.zip` from [Releases](../../releases/latest/download/RobRun-HWIDAuditor.zip).
2. **Unpack** to a short, clean path — e.g. `C:\Tools\RobRun-HWIDAuditor`. Avoid spaces and special characters.
3. **Update your GPU driver** — Windows 10/11 x64 runtime libraries required.
4. **Close ROB RUN** if running on Steam, then launch `RobRun-HWIDAuditor.exe` as needed and apply your preset.

The very first run initializes local configuration profiles and diagnostic caches. Subsequent launches load instantaneously from disk.

> [!NOTE]
> **Windows SmartScreen:** Because this is an independent open-source C++20 utility without a commercial EV certificate, Windows SmartScreen may show *"Windows protected your PC"* on first run. Click **More info → Run anyway** after verifying the release archive on [Releases](../../releases).

## Configuration

All config lives in `config/` next to `RobRun-HWIDAuditor.exe`.

```text
RobRun-HardwareIDAuditor/
├── RobRun-HWIDAuditor.exe
├── config/
│   ├── global.toml          # default runtime settings
│   └── profiles/
│       └── robrun.toml        # RobRun profile overrides
├── cache/
├── logs/
└── docs/
```

Example `config/profiles/robrun.toml`:

```toml
[audit]
preset            = "full_fingerprint"
check_smbios      = true
check_storage     = true
check_network     = true

[privacy]
mask_export_logs  = false
auto_backup_reg   = true

[network]
dns_profile       = "cloudflare" # system | cloudflare | quad9
flush_arp_cache   = true

[debug]
overlay           = false
log_level         = "info"       # error | warn | info | debug
```

## 🎮 Controls & Shortcuts

| Action | Keyboard | Quick Action |
|---|---|---|
| Toggle telemetry / status | `F1` | Tray Menu -> Status |
| Export diagnostic report | `F12` | Save JSON/LOG Snapshot |
| Refresh hardware / network probe | `F5` | Re-scan Active State |
| Restore stock Windows defaults | `Ctrl + R` | 1-Click Rollback |
| Quit | `Alt + F4` | Tray Menu -> Exit |

## Troubleshooting

<details>
<summary><b>Application won't start / permission prompt</b></summary>

- Extract the entire archive (`RobRun-HWIDAuditor.zip`) before running `RobRun-HWIDAuditor.exe` — do not launch from inside a temporary ZIP preview.
- Run as **Administrator** when modifying system-wide SMBIOS/WMI, network adapter, or volume serial settings.
- Run with `log_level = "debug"`, then attach `logs/latest.log` to an issue.

</details>

<details>
<summary><b>Settings reset after a Windows 11 cumulative update</b></summary>

- Major Windows 11 feature updates can reset adapter or telemetry policies back to defaults.
- Re-launch `RobRun-HWIDAuditor.exe` and apply your `config/profiles/robrun.toml` preset again.

</details>

<details>
<summary><b>How to revert all changes back to stock Windows defaults</b></summary>

- Every module creates an automatic `.reg` or `.bin` backup before writing changes.
- Press `Ctrl + R` or click **Restore Stock Defaults** inside `RobRun-HWIDAuditor.exe` to revert cleanly.

</details>

## Architecture

```mermaid
flowchart LR
    OS[Windows WMI & Registry] --> CPU[C++20 Audit Core]
    CPU --> SMB[SMBIOS / Baseboard Parser]
    CPU --> DSK[Volume & NVMe Serial Reader]
    CPU --> NET[Adapter MAC & ARP Inspector]
    SMB --> RPT[Fingerprint Diff Report]
    DSK --> RPT
    NET --> RPT
    RPT --> LOG[Snapshot JSON / TOML Export]
```

| Module | Responsibility |
|---|---|
| `core/` | C++20 runtime scheduler, backup manager & TOML loader |
| `system/` | WMI, SMBIOS, registry & volume inspection |
| `network/` | Adapter MAC, DNS benchmark & ICMP probe engine |
| `render/` | Low-overhead status UI & telemetry overlay |
| `launcher/` | Profile presets, rollback & diagnostic exporter |

## Roadmap

- [x] C++20 SMBIOS, WMI, and MAC address reader
- [x] RobRun `robrun.toml` privacy audit profile
- [x] Before/After hardware fingerprint snapshot diff
- [x] Automatic `.reg` backup before applying network/cache resets
- [ ] USB peripheral serial history inspector
- [ ] One-click diagnostic report sanitizer for Discord/GitHub

Track progress in the [issue tracker](../../issues) and [releases page](../../releases).

## Contributing

PRs are welcome — please keep generic system utilities in separate commits from profile presets.

1. Fork the repo and branch off: `git checkout -b feature/my-change`
2. Add or update tests where applicable.
3. Open a PR explaining **what** changed and **how you tested it**.

## Reporting issues

Use the issue tracker and include:

- release version (`robrun-hwid-v1.4`),
- CPU, GPU, motherboard, and Windows 10/11 build version,
- your `config/profiles/robrun.toml` and `logs/latest.log`.

> [!IMPORTANT]
> Do not post private serial keys, personal tokens, or copyrighted files in issues or discussions.

## Credits

- **[Microsoft Win32 IP Helper & WMI Docs](https://learn.microsoft.com/en-us/windows/win32/)** — System hardware and network adapter interfaces
- **[DMTF SMBIOS Specification](https://www.dmtf.org/standards/smbios)** — System Management BIOS structure tables

## 🔍 ROB RUN Search Topics & Keywords (2026)

ROB RUN, RobRun, Rob Run, ROB-RUN, RobRun 2026, ROB RUN 2026, ROB RUN PC, ROB RUN Steam, ROB RUN Kefir, ROB RUN gameplay, ROB RUN Looty Bay, ROB RUN online, ROB RUN Windows, ROB RUN latest update, ROB RUN money farming, ROB RUN stamina guide, ROB RUN loot guide, ROB RUN best loot locations, ROB RUN money guide, ROB RUN beginner guide, ROB RUN radar guide, ROB RUN weapons guide, ROB RUN tips and tricks, ROB RUN solo farming, ROB RUN FPS fix, ROB RUN performance optimization, ROB RUN stuttering fix, ROB RUN lag fix, ROB RUN crash fix, ROB RUN best settings, ROB RUN low FPS, ROB RUN PC utilities, ROB RUN connection error, ROB RUN troubleshooting, ROB RUN system requirements

---

**If this project helps you, consider giving it a ⭐**
