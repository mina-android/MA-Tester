# Changelog

All notable changes to **MA Tester** are documented here.

## [0.2.0] - 2026-12-24

### Fixed
- **Unpressable buttons & window cut-off glitches**:
  - Scoped `primary_button`, `secondary_button`, and `danger_button` hover/active visuals so primary button labels never vanish on hover in dark or light themes.
  - Replaced colliding `ui.horizontal` + `Layout::right_to_left` headers and toolbars with responsive `split_row` and wrapping layouts so no button is ever overlapped or clipped off-screen down to `860×560`.
  - Bounded the sidebar navigation `ScrollArea` above a pinned footer so the theme switcher button is always visible and clickable.
  - Rebuilt `kv_table` with responsive wrapping columns and dynamic row height; made overview stat cards, module grids, stress controls, and summary findings responsive.
  - Adjusted default window size from `1240×800` to `1120×700` (min `860×560`) so the app fits cleanly on `1080p @ 150% DPI` laptops.
  - Fixed `run_single_auto` channel overwrite race condition using a persistent multi-producer channel + active module tracking set.
  - Fixed Pointer canvas storing absolute screen coordinates (trails now store relative multi-stroke segments clipped to the canvas) and Keyboard capturing keys while typing in the Inspector Note input.
- **COM/WMI & hardware detection fixes**:
  - Made `win_util::wmi_query` COM-safe (`COMLibrary::new()` -> `without_security()` -> `assume_initialized()`) and moved Camera, Audio, Ports, Display EDID, and Battery live polling onto background worker threads — fixing empty Camera/Audio/Ports lists caused by STA `RPC_E_CHANGED_MODE`.
  - Fixed `PEFirmwareType` registry lookup (`REG_DWORD` instead of `REG_SZ`), `REG_EXPAND_SZ` support, DXGI GPU numbering & software adapter filtering, and `Variant::Array` WMI decoding.
- Fixed build issues for offline MSVC toolchain: removed nonexistent `vulkan` / uncached `dx12` features from `wgpu` in `Cargo.toml` (`features = ["wgsl"]`), resolved `split_row` borrow conflicts and `ports` tile type inference in `src/app.rs`, fixed `waveOutOpen`/`waveInOpen` `usize` callback args and unaligned packed-struct field reads in `src/tests/audio.rs`, used `addr_of!(...).read_unaligned()` when polling `hdr.dwFlags` for `WHDR_DONE`, and annotated `f32` stroke/line literals in `src/app.rs` and `src/ui/widgets.rs`.
- **CPU & GPU temperature accuracy (100% driverless)**:
  - Replaced single-source ACPI/NVML reads with `read_cpu_temp()` (LibreHardwareMonitor/OpenHardwareMonitor WMI -> filtered ACPI thermal zones rejecting BIOS dummy constants like `3010 dK` / `27.85°C` and prioritizing CPU/TZ00 zones -> clean `N/A`) and `read_gpu_temp(adapter_name)` (NVIDIA `nvml.dll` via System32 & NVSMI + `nvapi64.dll`, AMD `atiadlxx.dll` OverdriveN/Overdrive5, Intel `ControlLib.dll` IGCL, LHM/OHM WMI — matched to the selected GPU adapter, with misleading CPU ACPI fallback removed).
  - Added live 2-second idle temperature polling on the CPU Stress and GPU Stress panels with visible sensor source labels.
- **Disk Health & Power-On Hours accuracy**:
  - Added direct Win32 `DeviceIoControl` SMART probing on `\\.\PhysicalDrive{N}` for NVMe (Log Page `0x02` via `IOCTL_STORAGE_QUERY_PROPERTY`: exact `PercentageUsed`/Health %, `PowerOnHours`, `PowerCycles`, `DataUnitsWritten`/TBW, `AvailableSpare`, `Temperature`, `MediaErrors`) and SATA/ATA (`SMART_RCV_DRIVE_DATA` + WMI `MSStorageDriver_ATAPISmartData` fallback: exact POH `0x09`, Power Cycles `0x0C`, Temp `0xC2`/`0xBE`, SSD life attributes `0xE7`/`0xE9`/`0xCA`/`0xB1`/`0xA9`, and bad sectors `0x05`/`0xC5`/`0xC6`).
  - Stopped accepting `0` from WMI `MSFT_StorageReliabilityCounter.PowerOnHours` as a real 0-hour reading when unsupported, and surfaced Power Cycles, TBW, spare %, and SMART source on Storage cards.
  - Fixed phantom `127°C` ACPI thermal zones causing false stress cutoffs, odd stress samples plotting `peak_temp` instead of `last_temp`, Battery `0xFFFFFFFF` sentinel values displaying megawatts, localized `wevtutil` output (switched to `/f:xml`), `fraud_audit` activation SKU selection + TPM `IsActivated` + Warn summary count, and Ports querying `Win32_USBHub` instead of actual USB PnP devices.

### Added
- **Storage & Disk Health**: Per-drive SMART health cards (`MSFT_PhysicalDisk` + `MSFT_StorageReliabilityCounter` + `MSStorageDriver_FailurePredictStatus`) displaying Healthy/Warning/Unhealthy status, remaining SSD life % bar, temperature, power-on hours, and R/W errors, plus an on-demand per-drive 64 MiB unbuffered sequential speed benchmark.
- **Dedicated CPU, RAM & GPU Stress Modules**: Split Performance into 3 focused sidebar modules with large live metric tiles, progress bars, and labeled charts:
  - **CPU Stress**: Configurable All/Half/Single thread modes, real `GetSystemTimes` OS load %, throttling check, and 2-sample thermal safety cutoff.
  - **RAM Stress**: Multi-threaded sustained allocation (25%/50%/70% of free RAM, preserving >= 1.5 GiB OS headroom) running solid, checkerboard, and address-XOR PRNG verification passes with live GB/s bandwidth, GiB verified, and bit-error detection.
  - **GPU Stress**: Selectable iGPU/dGPU `wgpu` compute shader stress (DX12/Vulkan, TDR-safe) with live GFLOPS, Windows GPU engine utilization %, NVML/ACPI temperature, and thermal cutoff.
- **Loud Stereo Audio & Live Mic Meter**: Pure Win32 `waveOut` 44.1 kHz 16-bit stereo synthesizer (Left, Right, Both, Stereo Sweep + 20–100% volume slider), Win32 playback/capture endpoint enumeration, and a live Win32 `waveIn` microphone input level meter.
- **Enhanced Camera & Suite Completeness**: Multi-source Camera/Image/UVC/IR detection + Windows Camera privacy consent status + one-click *Open Windows Camera*; true OS fullscreen + EDID panel probe + `stable_dt` ghosting for Display; full auto-scaling 6-row Keyboard with Win32 VK polling & Lock pills; live USB hot-plug event log for Ports; live 3-second Battery telemetry polling; *Open report folder* & *Copy verdict summary* in Verdict.

## [0.1.0] - 2026-12-24

### Added
- Initial portable Rust + `eframe`/`egui` (`wgpu`) architecture for Windows 10/11 (x64) with static CRT linking (`+crt-static`).
- Embedded `app.manifest` (`requireAdministrator`, `PerMonitorV2`) and portfolio brand assets (`assets/app.ico`, `assets/logo-ui.png`, `assets/logo-64.png`).
- `/unslop` graphite dark & light UI theme with 4px spacing grid, nested radii, calibrated status dots, tabular monospace metrics, and 16px vector icons.
- Dual-mode workflow: Guided Buyer Inspection **Wizard** and free **Lab** Dashboard.
- 14 diagnostic modules, weighted scoring engine, and self-contained offline HTML/JSON report export.
