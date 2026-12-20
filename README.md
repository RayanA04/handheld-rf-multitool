# Handheld RF Multitool

A pocket-sized handheld for learning hardware and RF security on my own devices: sub-GHz radio, NFC, infrared and Bluetooth LE, with a screen, buttons, microSD and a rechargeable LiPo. Inspired by tools like the Flipper Zero, but an original design.

Designed in **KiCad 10**.

| | |
|---|---|
| **Status** | In design. Block diagram done ([docs/block-diagram.md](docs/block-diagram.md)). No schematic yet. |
| **Schematic** | (not yet) `docs/schematic.pdf` |
| **Fab files** | (not yet) [fab/](fab/) |
| **Enclosure** | (not yet) [enclosure/](enclosure/) |

## Planned features (v1, draft)

- ESP32-S3 module (Wi-Fi + BLE, native USB)
- CC1101 sub-GHz transceiver (315/433/868/915 MHz) with SMA antenna
- 13.56 MHz NFC reader with a PCB coil antenna and matching network
- IR transmitter and receiver
- Small display, 5-way navigation + back buttons
- microSD card for captures
- 1S LiPo with USB-C charging and power path
- Chosen to be compatible with open-source firmware (e.g. Bruce)

## Repository layout

```
hardware/   KiCad project (schematic, PCB, project library rayan_parts)
docs/       schematic PDF, renders, design notes
fab/        Gerbers, drill, BOM, placement
firmware/   firmware notes and config
enclosure/  case design (STEP/STL)
```

## Responsible use

This device is for testing hardware I own or have permission to test. Intercepting other people's private communications, jamming, and cloning or replaying other people's keys, fobs or badges are illegal in Canada (Radiocommunication Act, Criminal Code). Transmit only on licence-exempt bands within ISED power limits.
