# CareCall Display Appliance — Raspberry Pi Handbook

This handbook explains why KeshavSoft is building a dedicated CareCall display appliance, compares the practical platform alternatives, and documents how to prepare and maintain the selected Raspberry Pi implementation.

## Start here

Open [`index.html`](index.html) locally or visit the published handbook: https://keshavsoft.github.io/pi-os/

The opening chapter follows this sequence: **purpose → alternatives → selection rationale → architecture → implementation**. The remaining chapters contain focused setup guides.

## Handbook structure

| Folder | Purpose |
|---|---|
| `00-overview/` | Why a dedicated display appliance, ranked alternatives, and selected architecture |
| `01-hardware-and-os/` | Hardware preparation, microSD backup, OS flashing and first boot |
| `02-network-and-access/` | Wi-Fi, IP addressing and remote access |
| `03-kiosk-environment/` | Packages, CareCall URL, launcher, manual display test and console auto-login |
| `04-display-and-audio/` | Telugu fonts and HDMI audio |
| `05-verification-and-maintenance/` | Reboot verification and maintenance |
| `archive/` | Previous documentation generations retained for reference |

## Reference implementation

- Raspberry Pi 3 Model B
- Raspberry Pi OS Lite (32-bit)
- NetworkManager, SSH, Cage and Chromium kiosk

This is a project-specific platform decision. Browser compatibility and performance must be tested with the actual CareCall application.

## Links

- Published handbook: https://keshavsoft.github.io/pi-os/
- Repository: https://github.com/keshavsoft/pi-os
- Official Raspberry Pi documentation: https://www.raspberrypi.com/documentation/
