# <img src="assets/logo-ui.png" alt="MA Tester Logo" width="36" height="36" align="absmiddle" /> MA Tester — Portable PC Pre-Purchase Diagnostic Suite
### Native Windows 10/11 (x64) &middot; Portable USB Edition &middot; v0.2.0

**MA Tester** is a **portable native Windows 10/11 (x64) diagnostic executable** built for inspecting laptops and PCs before buying. It runs directly from a USB drive with **zero installation**, **zero internet access**, and **no unsigned kernel drivers**.

*This is the public **releases-only** distribution repository for compiled binaries, release notes, and issue tracking.*

---

## Key Capabilities & Features

### 1. Single Portable Executable & Dual-Mode Responsive Shell
- **Portable Execution:** Runs as a single statically linked executable (`MA-Tester-v0.2.0-win-x64.exe`) with an embedded Administrator UAC manifest for deep read-only WMI, SMBIOS, Secure Boot, TPM, BitLocker, and Event Log access.
- **Dual-Mode UI:** Graphite interface (`860x560` minimum, PerMonitorV2 DPI-aware) offering a step-by-step **Guided Wizard** (read-only checks before stress tests) and a direct-jump **Lab Dashboard**.

### 2. Full 16-Module Hardware & Stability Suite
- **System Identity:** SMBIOS model/serial/UUID, CPU physical cores/threads/base clock, RAM sticks, DXGI GPUs (dedicated + shared VRAM), UEFI/Legacy boot mode, OS build.
- **Ownership & Security Audit:** Windows activation, OEM MSDM firmware key presence, Secure Boot, TPM 2.0 (enabled + activated), BitLocker protection state, Autopilot/MDM clues, domain join, Computrace/Absolute, Device Manager errors (including GPU Code 43 detection).
- **Sleep & Stability:** Supported sleep states, BSOD minidumps, locale-independent XML Event Log checks for WHEA hardware errors and Kernel-Power 41.
- **Battery & Power:** Combined pack health/wear %, cycle count, live 3-second polling for AC adapter, charge %, voltage, and wattage.
- **Storage & Health:** Direct Win32 NVMe/SATA SMART health cards with WMI fallback, plus an on-demand 64 MiB unbuffered sequential benchmark.
- **Wi-Fi, Bluetooth, LAN & Sensors:** Physical adapters with link speed, IPv4 & MAC, offline SSID scan, Bluetooth presence, biometric and Windows/HID sensors.
- **CPU, RAM & GPU Stress Engines:** Multi-core CPU burst with layered thermal readback and thermal cutoff; multi-threaded RAM integrity passes (`25%/50%/70%` free RAM); selectable iGPU/dGPU compute shader stress test (DX12/Vulkan, TDR-safe, multi-vendor GPU temps).
- **Display, Input, Audio, Camera & Ports:** EDID & fullscreen pixel/bleed/uniformity/ghosting tests; 6-row keyboard layout with NKRO & chatter detection; clipped multi-stroke touchpad/mouse canvas; stereo speaker sweep & live mic VU meter; camera/UVC/IR & Windows Hello checks; live USB hot-plug diff log.

### 3. Self-Contained Verdict Reports
- Generates print-to-PDF ready HTML and raw JSON reports beside the executable (with Desktop/TEMP fallback), plus one-click *Open report folder* and *Copy verdict summary* actions.

---

## Safety, Isolation & Security

- **100% Offline:** Sends zero telemetry, diagnostics, or reports over the network.
- **Driver-Free Security Compatibility:** Uses zero unsigned kernel drivers — fully compatible with Secure Boot and Memory Integrity (HVCI).
- **Read-Only Audits & Guarded Stress:** Ownership/SMART checks are read-only; the drive benchmark removes its temporary file automatically; stress tests include immediate Stop controls, >= 1.5 GiB free-RAM headroom guards, TDR-safe GPU dispatches, and configurable thermal cutoffs.

---

## System Requirements

- **Operating System:** Windows 10 / 11 (x64)
- **Runtime Dependencies:** None (single statically linked portable executable)
- **Privileges:** Administrator prompt (embedded UAC manifest for deep read-only hardware queries)

---

## Download & Usage

1. Download the latest `MA-Tester-v<Version>-win-x64.exe` and `SHA256SUMS.txt` from [GitHub Releases](https://github.com/mina-android/MA-Tester/releases).
2. Verify integrity (optional):
   ```powershell
   Get-FileHash .\MA-Tester-v0.2.0-win-x64.exe -Algorithm SHA256
   ```
3. Run directly from a USB drive or local folder — no installation required.
4. Report bugs or hardware quirks via [GitHub Issues](https://github.com/mina-android/MA-Tester/issues).

---

## License

Distributed under the **Personal Non-Commercial License**. See [`LICENSE`](LICENSE) for full terms.

```text
Copyright (c) 2026 mina-android
Personal Non-Commercial License — viewing, study, and non-commercial self-use
permitted with attribution; commercial use and redistribution prohibited.
```
