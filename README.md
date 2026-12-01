# Acer Predator — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-1-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Acer Predator** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Acer Predator PH315-52 PH317-53** | - | - | macOS | [Download 7z](https://github.com/ocboot/Acer-Predator-Hackintosh-EFI/releases/download/latest/Acer-Predator-PH315-52-PH317-53-EFI.7z) · [Details](https://ocboot.com/acer-predator-ph315-52-ph317-53-efi/) |

## Model Notes & BIOS Settings

### Acer Predator PH315-52 PH317-53

Notes: Make sure to change SATA mode to AHCI in BIOS (cannot be RST mode), otherwise the drive will not be detected.

Possibly compatible:

Predator Helios 300 PH315-52

PH317-53

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Acer-Predator-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
