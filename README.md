<div align="center">

<img src="assets/logo-ui.png" alt="MA Tester Logo" width="112" height="112" />

# MA Tester

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D4?style=flat&logo=windows&logoColor=white)](https://learn.microsoft.com/windows) [![Framework](https://img.shields.io/badge/Framework-Rust%20%2F%20egui-DEA584?style=flat&logo=rust&logoColor=white)](https://www.rust-lang.org) [![Release](https://img.shields.io/badge/Release-v0.2.0-blue?style=flat)](https://github.com/mina-android/MA-Tester/releases) [![License](https://img.shields.io/badge/License-Personal%20Non--Commercial-black?style=flat)](LICENSE)

<p align="center">
  Portable native Windows 10/11 (x64) pre-purchase laptop and PC diagnostic suite running directly from a USB drive with zero installation, zero internet access, and no unsigned kernel drivers.
</p>

</div>

---

## Navigation

[Key Capabilities & Architecture](#key-capabilities--architecture) &bull; [Safety, Isolation & Security](#safety-isolation--security) &bull; [System Requirements](#system-requirements) &bull; [Build & Deployment](#build--deployment) &bull; [License](#license)

---

## Key Capabilities & Architecture

### 1. Single Portable Executable & Dual-Mode UI
- **Portable Distribution:** Compiles to a single executable (`ma-tester.exe`) with static CRT linking (`+crt-static`) and an embedded Administrator UAC manifest for deep read-only WMI, SMBIOS, Secure Boot, TPM, BitLocker, and Event Log access.
- **Dual-Mode Responsive Shell:** Graphite `/unslop` palette (`860x560` minimum, PerMonitorV2 DPI-aware) offering a step-by-step **Guided Wizard** (read-only checks before stress tests) and a direct-jump **Lab Dashboard**.

### 2. Full 16-Module Hardware & Stability Suite
- **System Identity:** SMBIOS model/serial/UUID, CPU physical cores/threads/base clock, RAM sticks, DXGI GPUs (dedicated + shared VRAM), UEFI/Legacy boot mode, OS build.
- **Ownership & Security Audit:** Windows activation, OEM MSDM firmware key presence, Secure Boot, TPM 2.0 (enabled + activated), BitLocker protection state, Autopilot/MDM clues, domain join, Computrace/Absolute, Device Manager errors (including GPU Code 43 detection).
- **Sleep & Stability:** Supported sleep states, BSOD minidumps, locale-independent XML Event Log checks for WHEA hardware errors and Kernel-Power 41.
- **Battery & Power:** Combined pack health/wear %, cycle count, live 3-second polling for AC adapter, charge %, voltage, and wattage.
- **Storage & Health:** Direct Win32 `DeviceIoControl` SMART cards (NVMe Log Page `0x02` + SATA/ATA SMART attributes) with WMI fallback, plus an on-demand 64 MiB unbuffered sequential benchmark.
- **Wi-Fi, Bluetooth, LAN & Sensors:** Physical adapters with link speed, IPv4 & MAC, offline SSID scan, Bluetooth presence, biometric and Windows/HID sensors.
- **CPU, RAM & GPU Stress Engines:** Multi-core CPU burst with layered thermal readback and thermal cutoff; multi-threaded RAM integrity passes (`25%/50%/70%` free RAM); selectable iGPU/dGPU `wgpu` compute shader stress test (DX12/Vulkan, TDR-safe, multi-vendor GPU temps via NVML/NVAPI/ADL/IGCL/LHM/OHM).
- **Display, Input, Audio, Camera & Ports:** EDID & fullscreen pixel/bleed/uniformity/ghosting tests; 6-row keyboard layout with NKRO & chatter detection; clipped multi-stroke touchpad/mouse canvas; Win32 stereo speaker sweep & live mic VU meter; camera/UVC/IR & Windows Hello checks; live USB hot-plug diff log.

### 3. Self-Contained Verdict Reports
- Generates print-to-PDF ready HTML and raw JSON reports beside `ma-tester.exe` (with Desktop/TEMP fallback), plus one-click *Open report folder* and *Copy verdict summary* actions.

---

## Safety, Isolation & Security

- **100% Offline:** Sends zero telemetry, diagnostics, or reports over the network.
- **Driver-Free Security Compatibility:** Uses zero unsigned kernel drivers — fully compatible with Secure Boot and Memory Integrity (HVCI).
- **Read-Only Audits & Guarded Stress:** Ownership/SMART checks are read-only; the drive benchmark removes its 64 MiB temporary file via RAII drop guard; stress tests include immediate Stop controls, >= 1.5 GiB free-RAM headroom guards, TDR-safe GPU dispatches, and configurable thermal cutoffs.

---

## System Requirements

- **Operating System:** Windows 10 / 11 (x64)
- **Runtime Dependencies:** None (single statically linked portable executable)
- **Privileges:** Administrator prompt (embedded UAC manifest for deep read-only hardware queries)

---

## Build & Deployment

```powershell
cargo test --offline
cargo clippy --all-targets --offline
cargo build --release --target x86_64-pc-windows-msvc --offline
```

Output binary: `target\x86_64-pc-windows-msvc\release\ma-tester.exe`

*(Note: Official releases are published under the public releases-only repository `mina-android/MA-Tester` as `MA-Tester-v<Version>-win-x64.exe` with `SHA256SUMS.txt`.)*

---

## License

Distributed under the **Personal Non-Commercial License**. See [`LICENSE`](LICENSE) for full terms.

```text
Copyright (c) 2026 mina-android
Personal Non-Commercial License — viewing, study, and non-commercial self-use
permitted with attribution; commercial use and redistribution prohibited.
```
