# Lenovo ThinkStation — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-3-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo ThinkStation** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo ThinkStation P310** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-ThinkStation-Hackintosh-EFI/releases/download/latest/Lenovo-ThinkStation-P310-EFI.7z) · [Details](https://ocboot.com/lenovo-thinkstation-p310-efi/) |
| **Lenovo ThinkStation P340 Tiny** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-ThinkStation-Hackintosh-EFI/releases/download/latest/Lenovo-ThinkStation-P340-Tiny-EFI.7z) · [Details](https://ocboot.com/lenovo-thinkstation-p340-tiny-efi/) |
| **Lenovo ThinkStation p360 Tiny** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-ThinkStation-Hackintosh-EFI/releases/download/latest/Lenovo-ThinkStation-p360-Tiny-EFI.7z) · [Details](https://ocboot.com/lenovo-thinkstation-p360-tiny-efi/) |

## Model Notes & BIOS Settings

### Lenovo ThinkStation P310

Hackintosh EFI for Lenovo ThinkStation P310 Tower (Xeon E3-1230 v5, Skylake architecture).

### Lenovo ThinkStation P340 Tiny

Supports native/OOB Broadcom wireless cards and dual-display output via DP + HDMI.

### Lenovo ThinkStation p360 Tiny

Onboard audio is not yet configured; output audio through your monitor via HDMI/DP in the meantime.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-ThinkStation-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
