# CareCall Display Appliance — Raspberry Pi Handbook

This repository documents how to prepare a Raspberry Pi as a dedicated CareCall display appliance. The intended result is a device that boots into Raspberry Pi OS Lite, establishes network access, starts the Cage kiosk environment and opens Chromium full-screen at the configured CareCall URL.

## Start here

Open [`index.html`](index.html) or the published handbook: https://keshavsoft.github.io/pi-os/

The homepage explains the purpose and the complete setup journey. Each numbered folder has its own introduction page, followed by focused execution guides.

## Handbook structure

| Folder | Purpose |
|---|---|
| `00-overview/` | Appliance architecture and component responsibilities |
| `01-hardware-and-os/` | Hardware preparation, microSD backup, OS flashing and first boot |
| `02-network-and-access/` | Wi-Fi, DHCP/static IPv4 planning and remote access |
| `03-kiosk-environment/` | Packages, CareCall URL, launcher, manual test and console auto-login |
| `04-display-and-audio/` | Telugu fonts and HDMI audio |
| `05-verification-and-maintenance/` | Reboot verification and recovery |
| `archive/` | Previous documentation generations retained for reference |

## Reference platform

- Raspberry Pi 3 Model B
- Raspberry Pi OS Lite (32-bit)
- Cage + Chromium kiosk

The Raspberry Pi uses boot firmware/bootloader terminology rather than a conventional PC BIOS.

## GitHub Pages

- Published handbook: https://keshavsoft.github.io/pi-os/
- Repository: https://github.com/keshavsoft/pi-os

All links within the handbook are relative so the pages work both in GitHub Pages and when opened locally.
