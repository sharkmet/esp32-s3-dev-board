# ESP32-S3 Dev Board with Dual USB-C

![3D render](3d.png)

A custom 4-layer ESP32-S3 development board designed in Altium Designer, with dual USB-C ports, port protection, and one-click flashing over a USB-to-UART bridge.

**[View the interactive schematic and PCB on Altium 365](https://365.altium.com/files/3A6FACCD-5AA6-4C4E-8F84-4DF64B29BD25)**

## Features
- **ESP32-S3 module** with Wi-Fi and Bluetooth LE
- **Dual USB-C** ports for power and data
- **ESD/TVS protection** on the USB ports
- **FT231X USB-to-UART bridge** for programming and serial console
- **Auto-reset circuit** using SS8050 transistors, so firmware flashes in one click with no BOOT/RESET button presses
- **4-layer stackup** with a continuous ground plane

## Design Notes

### USB routing
USB D+/D- is routed as an impedance-controlled differential pair over a continuous ground plane. Keeping the return path unbroken under the pair protects signal integrity and reduces EMI.

### Port protection
ESD/TVS diodes sit at the USB-C connectors, so transients are clamped before they reach the bridge or the module.

### One-click flashing
The FT231X DTR and RTS lines drive a two-transistor (SS8050) auto-reset circuit. It controls the ESP32-S3 EN and BOOT pins, so programming tools put the chip into download mode and reset it automatically.

## Layout
![PCB layout](layout.png)

## Repository Contents
| File | Description |
|---|---|
| `ESP32-S3 Dev Board.SchDoc` | Altium schematic |
| `ESP32-S3 Dev Board.PcbDoc` | Altium PCB layout |
| `3d.png` | 3D render |
| `layout.png` | PCB layout view |

## Tools
Altium Designer
