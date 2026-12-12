# ZV-E10 5 GHz Wi-Fi Unlock

**English** | [简体中文](README.zh-CN.md)

> [!TIP]
> **New users are recommended to use the in-memory plugin [ZV-E10-Mods](https://github.com/dino2048/ZV-E10-Mods)**: zero writes to `/usr` and Backup properties, one-line uninstall, plus **ISO AUTO Min. SS** unlock and seamless coexistence with [Custom LUT](https://github.com/dino2048/ZV-E10-Custom-LUT). This repository remains maintained for technical documentation and legacy restoration (`tools/restore.arm`); existing users can safely revert to stock and migrate via `ZV-E10-Mods`'s `detect` and `restore-legacy-5g`.

## Fun fact

The ZV-E10 and original A7C share the Murata Type 1DR wireless module and Broadcom BCM4339 chip. The firmware already contains Sony's native 2.4/5 GHz band menu, hidden by Sony. See [technical notes](docs/technical.md).

This project unlocks native 5 GHz Wi-Fi on the first-generation Sony ZV-E10 for better wireless photo transfers and remote connections.

**Native frequency-band menu unlocking has been verified on first-generation Sony ZV-E10 cameras running firmware 2.02 and 2.03.**

<img src="docs/images/wifi-band-en.jpg" alt="Unlocked native Wi-Fi menu in English, with 5 GHz selected" width="640">

## What changes

Only **one byte in `CautionConfig.so` and three Backup properties** need changing:

| Target | Change / purpose |
| --- | --- |
| `/usr/lib/CautionConfig.so`, file offset `0xD778E4` | `20` → `1B`: select the native TypeNB Wi-Fi menu |
| Backup `0x01071C54` | `01`: enable the frequency-band menu |
| Backup `0x00A5000B` | `02`: hotspot profile XR/76 |
| Backup `0x00A5000C` | `16` hex = **22 decimal**: router-connection profile XR/143 |

The table shows the mainland China configuration. Connect the camera to a computer with a USB-C data cable to make these changes; fastboot is not needed for installation. See [installation instructions](docs/install.md).

Supported firmware: **2.02 (`30110_05.2025031501`)** and **2.03 (`30110_06.2026060501`)**. System 2.03 uses the toolkit Jiritsu backend.

**After modifying the menu library and settings, complete the [Warm Boot Image (WBI) checks and handling](docs/wbi.md), then restart and verify to finish installation.** Cameras already processed with a working menu do not need the operation repeated.

## Features

- **Camera hotspot:** select 2.4 GHz or 5 GHz in the native menu for direct connections such as phone photo transfers. See Sony's A7C [frequency-band guide](https://helpguide.sony.net/ilc/2020/v1/en/contents/TP1000156044.html).
- **Router connection:** connect to a 2.4 GHz or 5 GHz router for features such as remote shooting. See the A7C [access-point setup guide](https://helpguide.sony.net/ilc/2020/v1/en/contents/TP1000115299.html). When both bands use the same SSID and encryption, the stronger access point is displayed, as described in Sony's [band guide](https://helpguide.sony.net/ilc/2020/v1/en/contents/TP1000156044.html).

5 GHz hotspot photo transfer, router connection and remote shooting through a router have been tested with the mainland China configuration. See [test records](docs/evidence.md).

## Back up before installation

**Strongly recommended: connect the camera to a computer using a USB-C data cable and complete one full raw eMMC backup (user area and B0/B1) with [zv-e10-toolkit](https://github.com/dino2048/zv-e10-toolkit) and verify the saved-file hashes (only once per camera; future plugin upgrades do not require backing up again; see the installation guide).** If firmware flashing fails, additional external hardware can be used for fastboot recovery.

## Install with an AI agent

Clone the repository and open its directory in Codex or Claude Code:

```sh
git clone https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock.git
cd ZV-E10-5GHz-WiFi-Unlock
```

Suggested prompt:

> Read AGENTS.md and docs/install.md. Help me check compatibility and back up my camera before installing. Ask me to confirm my actual country of use and the exact changes before writing. Preserve my original values and verify recovery steps. On Windows, follow the PowerShell preparation section.

Installation reuses [zv-e10-toolkit](https://github.com/dino2048/zv-e10-toolkit). Have the agent follow the [installation guide](docs/install.md) to prepare the environment and perform the procedure.
Windows 2.03 has a community complete-installation and 5 GHz hotspot phone-connection report. Follow the [PowerShell setup](docs/install.md#windows-host-preparation-powershell) for backup, installation and verification; see [validation](docs/evidence.md) for the record.

[Installation](docs/install.md) · [Agent instructions](AGENTS.md) · [Verification and recovery](docs/recovery.md)

## Regions and compatibility

Countries and regions have different requirements for radio bands, transmit power and other wireless parameters. Choose the region profile for where the camera will be used.

The table lists A7C factory profiles and corresponding XR revisions. **Only mainland China B=2/C=22 has been functionally tested on ZV-E10.**

| A7C factory region label | B / C (decimal) | XR revisions (hotspot / router) | ZV-E10 status |
| --- | --- | --- | --- |
| Mainland China CN1/CN2 | 2 / 22 | 76 / 143 | Functionally tested |
| Japan J1 | 3 / 23 | 77 / 144 | Untested |
| Europe CEC | 14 / 23 | 88 / 144 | Untested |
| North America UC2 | 18 / 25 | 139 / 146 | Untested |
| KR2 | 14 / 23 | 88 / 144 | Community 2.03 install/menu/XR88 report |
| AP2 | 14 / 23 | 88 / 144 | Untested |
| IN5 | 14 / 23 | 88 / 144 | Untested |
| JE3 | 20 / 22 | 141 / 143 | Untested |
| E38 | 17 / 24 | 138 / 145 | Untested |
| ALLLANG | 14 / 23 | 88 / 144 | Untested |
| AF1 | 9 / 9 | 83 / 83 | Untested; factory band menu disabled |

See the complete [region reference](docs/regions.md).

A [community single-camera report](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock/issues/2) covers Linux 2.03 installation, menus and the active hotspot profile with a KR2/CEC-class configuration; see [validation](docs/evidence.md) for scope.

## Technical material and credits

[Technical notes and reverse-engineering lessons](docs/technical.md) · [Test records and sources](docs/evidence.md) · [Validation scope](docs/release.md)

Thanks to [Sony-PMCA-RE](https://github.com/ma1co/Sony-PMCA-RE) for the service protocol and [zv-e10-toolkit](https://github.com/dino2048/zv-e10-toolkit) for backup, service and recovery tools. Original project code and documentation are MIT licensed; third-party notices are in [licenses/](licenses/). No Sony firmware, personal backups, device keys, MAC addresses or Wi-Fi credentials are included.

## Disclaimer

This is unofficial and not endorsed by Sony. Firmware modification and radio unlocking can cause device failure, data loss, warranty issues and regulatory violations. A7C factory settings do not establish local radio approval for a modified ZV-E10. You are responsible for the rules where you use the camera.
