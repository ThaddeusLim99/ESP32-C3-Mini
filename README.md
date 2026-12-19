# ESP32-C3 Mini

A small ESP32-C3 development board designed in KiCad. It has native USB-C, a 3.3 V LDO, BOOT and RESET buttons, and two 8-pin headers that break out the GPIO. The fabrication outputs are formatted for JLCPCB assembly.

## Features

- **MCU:** Espressif **ESP32-C3-WROOM-02** module (RISC-V, Wi-Fi + Bluetooth LE)
- **USB-C (USB 2.0):** native USB on the ESP32-C3 for programming and serial. There is no separate USB-UART chip.
  - 5.1 kΩ CC pull-downs, so a USB-C host sees the board as a power sink
  - **USBLC6-2SC6** ESD protection on D+/D−, chosen for low capacitance
  - ESD diode on VBUS
  - D+/D− routed as a differential pair
- **Power:** **AP2112K-3.3** LDO, 5 V → 3.3 V, 600 mA
- **Buttons:** BOOT and RESET (EN), each with an RC debounce network
- **Headers:** two 1×8, 2.54 mm pin headers, with pins in the same order as they sit on the board
- **PCB:** 4 layers, about 31.5 × 37 mm

## Pinout

| Pin | J2     | J3     |
|-----|--------|--------|
| 1   | +3V3   | +5V    |
| 2   | GND    | GND    |
| 3   | EN     | IO3    |
| 4   | IO4    | GND    |
| 5   | IO5    | TXD    |
| 6   | IO6    | RXD    |
| 7   | IO7    | GND    |
| 8   | IO9    | IO10   |

## Programming

The board shows up as a USB serial/JTAG device, so it works directly with ESP-IDF, Arduino-ESP32, or PlatformIO.

If you need to force the chip into download mode:
1. Hold **BOOT** while the flashing occurs.

## Bill of Materials

All parts have LCSC part numbers, for JLCPCB assembly.

| Designator | Part | Package | Qty | LCSC |
|---|---|---|---|---|
| U3 | ESP32-C3-WROOM-02 | Module | 1 | C2934560 |
| U2 | AP2112K-3.3 LDO | SOT-23-5 | 1 | C51118 |
| U1 | USBLC6-2SC6 ESD | SOT-23-6 | 1 | C7519 |
| D1 | ESD5611N-2/TR | SOD-882D | 1 | C2939834 |
| J1 | USB-C receptacle (GT-USB-7010ASV) | SMD | 1 | C2988369 |
| SW1, SW2 | Tactile switch (B3U-1000P) | SMD | 2 | C231329 |
| C1–C5 | 4.7 µF | 0805 | 5 | C1779 |
| C6, C9, C10 | 100 nF | 0805 | 3 | C49678 |
| R1, R2 | 5.1 kΩ | 0402 | 2 | C25905 |
| R5, R7, R8, R9 | 10 kΩ | 0402 | 4 | C25744 |
| R6 | 100 Ω | 0402 | 1 | C25076 |
| R3 | 0 Ω (placeholder) | 0805 | 1 | C17477 |

The full BOM is in [`production/bom.csv`](production/bom.csv).

## Repository Layout

| Path | Contents |
|---|---|
| `ESP32-C3-Mini.kicad_pro` | KiCad project (open this) |
| `ESP32-C3-Mini.kicad_sch` | Schematic |
| `ESP32-C3-Mini.kicad_pcb` | PCB layout |
| `Gerber/`, `Drill/` | Gerber and drill files |
| `Placement/` | Component position file |
| `production/` | JLCPCB package: BOM, CPL, netlist, zipped Gerbers |

## Ordering

To order from JLCPCB:
1. Upload `production/ESP32-C3-Mini.zip` as the Gerbers and select **4 layers**.
2. For assembly, upload `production/bom.csv` and `production/positions.csv`.

## Design Notes

- **LDO capacitors:** the AP2112 needs at least 1 µF on its input and output. 4.7 µF is used there to keep the number of unique parts down.
- **R3 (0 Ω):** a placeholder so a series resistance can be added later without a respin.
- **ESD diode clamping:** the VBUS ESD diode clamps at about 12 V, above the LDO's 6 V maximum. It works, but it isn't the best protection available.
- **LDO current:** 600 mA is enough for typical Wi-Fi use. For higher-current loads, use a switching regulator.

## Tools

Designed in **KiCad 10**. The production files were made with the Fabrication Toolkit plugin.
