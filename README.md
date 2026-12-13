<div align="center">

# HomeKey-ESP32-PCB

**An ESP32-S3-based NFC/RFID reader board for HomeKey and secure card access**

<img src="Homekey-3D-render.png" alt="HomeKey-ESP32-PCB 3D render" width="480" />

</div>

## Project

This repository is a fork of [lollokara/HomeKey-ESP32-PCB](https://github.com/lollokara/HomeKey-ESP32-PCB). It is being adapted for a different use case: replacing an existing **D-Logic uFR nano** reader with a custom board that can support both Apple HomeKey on iPhone and RFID cards.

This is the author's first custom PCB project. The design is a prototype and has not yet been validated for production or security-critical access control.

This repository contains **hardware only**. Firmware development, including secure DESFire authentication, is maintained separately in [Jan21493/HomeKey-ESP32](https://github.com/Jan21493/HomeKey-ESP32). Hardware interfaces described here do not imply that the corresponding firmware features are implemented.

## Design goals

- **Apple HomeKey and RFID cards:** HomeKey plus card access using **MIFARE DESFire EV1** with secure authentication. The NFC front end is an NXP PN532; secure DESFire authentication also depends on firmware, key management, and a correct protocol implementation.
- **External NFC antenna:** 13.56 MHz antenna through **J1 (Hirose U.FL)**. The board holds the PN532 and matching network, not an integrated loop antenna.
- **ESP32-S3:** **ESP32-S3-WROOM-1-N16R8** (16 MB flash, 8 MB PSRAM) with integrated PCB antenna as the controller.
- **Network, default Wi-Fi:** Wi-Fi through the integrated antenna is the intended default; operation depends on the firmware configuration.
- **Network, optional LAN:** optional **USR-ES1 / W5500 Ethernet module** (IC1, SPI) on the through-hole footprint. IC1 is DNP; the module and its headers are fitted on demand.
- **Door lock:** the reader is meant to operate a door lock (e.g. electric strike or motor lock). The board provides logic signals only; drive the lock through a suitable stage (relay/MOSFET with flyback diode), never directly from a GPIO.
- **Lock output `LOCK_OUT` (GPIO1, J2.6):** switches the lock through an external driver.
- **Doorbell button `BTN_IN` (GPIO2, J2.4):** input for the doorbell button; debounce in firmware.
- **Status LEDs (GPIO4/5/6, J6):** RGB status LEDs `LED_R/G/B` (ready, access granted/denied, error); J6 supplies +5 V and GND.
- **Pixel output (GPIO48, J5):** alternatively an addressable **WS2812-compatible pixel controller/LED** (data via R8), supplied with **+5 V through F1 (2 A PTC)**. See "Tamper and pixel" for the logic-level caveat.
- **Chime `BUZZ_OUT` (GPIO7, J2.8):** output for a buzzer/gong (feedback tone, doorbell chime) through a driver stage.
- **Door contact `DOOR_IN` (GPIO16, J2.10):** input for the door state (open/closed), e.g. a reed contact.
- **Wake-up `WAKE_IN` (GPIO17, J2.12):** wake-up input to bring the ESP32 out of sleep, e.g. for battery operation via a button or door contact.
- **Tamper input `TAMPER` (GPIO21, J4):** enclosure contact, e.g. a reed switch held closed by a magnet while the enclosure is closed.
- **Power supply:** **24 V DC** input (J7) with surge protection (TVS D2 SMBJ24A, input PTC F2 1.5 A); buck regulators generate **3.3 V** and **5 V (1.5 A)**. Input range and details: see "Power supply".
- **I2C (GPIO8 SDA / GPIO15 SCL, J3):** for expansion such as sensors or displays; J3 supplies +3.3 V and GND.
- **UART (GPIO44 RX / GPIO43 TX):** routed out to test points as an alternative programming/debug interface, in addition to USB-C (J8).
- **Expansion GPIOs:** further signals on pin headers (J2, J3); never connect external loads directly to ESP32 GPIOs.

The integrated **Wi-Fi antenna and external NFC antenna are separate RF systems**. J1 is not an external Wi-Fi antenna connector. The selected WROOM-1 module does not provide a user-selectable internal/external Wi-Fi antenna jumper; using an external Wi-Fi antenna requires an appropriate module variant, such as WROOM-1U, and a reviewed footprint/layout.

## GPIO assignment (ESP32-S3-WROOM-1-N16R8)

Status: commit `3342a79` (2026-12-10), schematic Rev A, derived from `Homekey.kicad_pcb`. The functions are hardware provisions; the firmware lives in a separate project.

| GPIO | Net | Function / connector |
|---|---|---|
| 0 | `BOOT` | Boot button SW2, pull-up R10 |
| 1 | `IO1_LOCK_OUT` | Lock output, J2 pin 6 |
| 2 | `IO2_BTN_IN` | Doorbell button input, J2 pin 4 |
| 4 / 5 / 6 | `LED_R` / `LED_G` / `LED_B` | Front status LEDs, J6 pin 4 / 3 / 2 (J6.1 = +5 V, J6.5 = GND) |
| 7 | `IO7_BUZZ_OUT` | Buzzer/gong output, J2 pin 8 |
| 8 | `IO8_I2C_SDA` | I2C SDA, J3 pin 2 |
| 15 | `IO15_I2C_SCL` | I2C SCL, J3 pin 3 (J3.1 = +3.3 V, J3.4 = GND) |
| 9 | `NFC_RST` | PN532 reset |
| 10 | `NFC_NSS` | PN532 SPI chip select |
| 11 | `NFC_MOSI` | PN532 SPI MOSI |
| 12 | `NFC_SCK` | PN532 SPI clock |
| 13 | `NFC_MISO` | PN532 SPI MISO |
| 14 | `NFC_IRQ` | PN532 interrupt |
| 16 | `IO16_DOOR_IN` | Door contact input, J2 pin 10 |
| 17 | `IO17_WAKE_IN` | Wake-up input, J2 pin 12 |
| 19 / 20 | `USB_D-` / `USB_D+` | USB-C (J8), 22 R in series |
| 21 | `IO21_TAMPER` | Tamper/reed input, J4 pin 1, pull-up R7 (10 kOhm) to +3.3 V |
| 38 | `ETH_CS` | W5500 (IC1, optional) |
| 39 | `ETH_INT` | W5500 (IC1, optional) |
| 40 | `ETH_RST` | W5500 (IC1, optional) |
| 41 | `ETH_SCLK` | W5500 (IC1, optional) |
| 42 | `ETH_MISO` | W5500 (IC1, optional) |
| 47 | `ETH_MOSI` | W5500 (IC1, optional) |
| 48 | `IO48_PIXEL` | Pixel data via R8 (330 R) to J5 pin 1 |
| 43 / 44 | `UART_TX` / `UART_RX` | UART0 on test points; alternative programming/debug interface |
| EN | `EN` | Reset button SW1, R9 / C24 |
| 3, 18, 45, 46 | - | unassigned (GPIO45/46 are strapping pins) |
| 35, 36, 37 | - | not usable on the N16R8 (octal PSRAM) |

J2 (2x6, PH): pin 2 = +3.3 V, pins 4/6/8/10/12 = signals (see above).

## Tamper and pixel

- **J4** (B2B-PH): pin 1 `IO21_TAMPER`, pin 2 GND. R7 pulls GPIO21 to +3.3 V; the reed contact switches to GND. Magnet present = contact closed = **LOW**; enclosure open or broken wire = **HIGH**. Firmware must debounce and evaluate the state at startup. This simple circuit does not detect a shorted cable and is not a supervised alarm loop.
- **J5** (B3B-PH): pin 1 pixel data (GPIO48 via R8 330 R), pin 2 **+5 V through F1 (2 A PTC) with C23 (100 nF)**, pin 3 GND. The data signal comes straight from the 3.3 V GPIO; a WS2812 on 5 V typically expects about 0.7 x VDD (3.5 V) as high level, which is marginal. Use a level shifter or a pixel with a suitable threshold if needed, and confirm that the pixel is rated for 5 V in its datasheet.

## Power supply

24 V DC input (J7 `PWR_IN`) with input PTC F2 (1.5 A hold, 24 V), reverse-polarity diode D1 (SS54) and TVS D2 (SMBJ24A). Two identical buck stages (TPS5430, SS54, 15 uH) plus an AMS1117 for USB.

| Rail | Parts | Notes |
|---|---|---|
| +3.3 V | U3 TPS5430, L3 15 uH, D3 SS54 | ESP32, PN532, optional W5500 |
| +5 V, 1.5 A | U4 TPS5430, L4 15 uH, D4 SS54 | Front (J6 pin 1), pixel (J5 via F1) |
| +3.3 V from USB | D5 1N5819WS, U5 AMS1117 | Powers the ESP32 while programming over J8 (USB-C) |

- **Identical parts for both rails:** the 3.3 V and 5 V stages use the same regulator, inductor, and diode (only the feedback divider differs). This reduces the number of distinct parts and the production cost.
- **5 V output current:** specified as **1.5 A**, matching the input PTC F2 and the load budget. The TPS5430 (3 A) and the 15 uH inductor (3.1 A) have headroom; for **2 A**, use the Ruilon **SMD1812P200TF/24** (JLCPCB C434887, Extended, 2 A hold, 24 V, 1812) instead of the **SMD1812P150TF/24** (C32404, Basic, 1.5 A hold) at F2 (input) and F1 (pixel). F1 is currently populated with the 2 A part; using the 1.5 A part there as well saves the Extended-part fee, as noted in the schematic. Check the total power budget first.
- **Minimum input voltage:** the TPS5430 requires **5.5 V** at the input (datasheet range 5.5-36 V). A 5 V output (about 4.92 V) needs additional headroom for the regulator's maximum duty cycle and the drops across D1/F2; plan for **at least about 7 V** at J7 for full 1.5 A, and verify on the prototype. At 3.3 V alone, 5.5 V suffices.
- **Maximum input voltage:** nominal 24 V; the TVS D2 (SMBJ24A, 24 V standoff) and the TPS5430 (absolute maximum 40 V) limit the usable range. Keep the input below about 28 V in practice.
- Keep the switching loops of U3/U4 compact.

## First prototype and assembly

The first build is planned as approximately **2–3 boards from JLCPCB**. The goal is to populate the base board except for the optional Ethernet module/header installation and intentionally unpopulated tuning parts, while favoring JLCPCB Basic parts and keeping Extended parts to a minimum. External NFC antenna, reed contact, magnet, and pixel are separate peripherals.

Use `JLCPCB` for the assembly catalog number and `JLC Class` for `Basic` or `Extended` where these fields are provided. Recheck availability, classification, DNP status, connector orientation, and through-hole assembly requirements when preparing the order; the current BOM is not a validated JLCPCB order.

## KiCad project

Open `Homekey.kicad_pro` in KiCad. `Homekey.kicad_sch` is the top-level schematic and includes `NFC.kicad_sch`, `ESP32.kicad_sch`, `Power.kicad_sch`, and `Ethernet.kicad_sch`. The optional USR-ES1 module interface is on the ESP32 sheet. The separate Ethernet sheet contains an alternative discrete Ethernet implementation whose symbols are excluded from the main board; do not confuse it with the optional module footprint.

The repository also contains:

- `Homekey.kicad_pcb` — PCB layout
- `Ethernet.kicad_pcb` — separate Ethernet layout; not the main reader board
- `Homekey.pdf` — exported schematic
- `Homekey.xlsx` and `Gerbers/Homekey.xlsx` — BOM exports
- `Gerbers/` — fabrication exports
- `Homekey 3D.step.zip` and `Homekey-3D-render.png` — 3D exports
- `NFC-Front/` — separate front PCB (antenna, microphone, LEDs)

Regenerate the PDF, BOM, and fabrication files from the reviewed KiCad project after design changes. Do not assume the checked-in exports match a later schematic or PCB revision.

### Project-specific libraries

KiCad does not require a fixed folder name for a custom symbol or footprint library. The project includes these project-local libraries:

```text
Libraries/
├── USR-ES1.kicad_sym
├── WIZnet.kicad_sym
└── Footprints.pretty/
    └── USR-ES1.kicad_mod
sym-lib-table
fp-lib-table
```

`sym-lib-table` and `fp-lib-table` register these libraries using `${KIPRJMOD}` paths. Standard KiCad libraries are also required. Embedded symbol/footprint copies let KiCad display a design, but do not by themselves guarantee that every library reference can be resolved when updating it.

## Status and open items

The current layout has not been re-checked with DRC/ERC; the earlier review (commit `3b9e6b2`) is obsolete and was removed. Before ordering, run ERC and DRC on the final files and check:

- Edge.Cuts: exactly one closed outline; set a nonzero copper-to-edge clearance
- Via and drill sizes against the manufacturer's minimums (e.g. U1 pads, PN532 area)
- WROOM-1 antenna keepout (no copper pours, screws, or metal parts)
- Level and series resistor of the pixel data line (GPIO48, 3.3 V -> 5 V pixel)
- NFC matching with the real antenna, cable, and enclosure; power layout (U3/U4/D3/D4/L3/L4) against the TPS5430 reference
- Mounting holes: unique references, compare with the enclosure drawing
- Mark C18/C19 (`NC`) as DNP and re-export BOM/placement

The files in `Gerbers/` and `production/` are exports and must be regenerated after changes. The front PCB (`NFC-Front/`) is a separate project with its own README.

## Upstream

- [Original PCB project: lollokara/HomeKey-ESP32-PCB](https://github.com/lollokara/HomeKey-ESP32-PCB)
- [KiCad](https://www.kicad.org/)

## License

There is currently no `LICENSE` file in this repository. Confirm the applicable license with the upstream project before redistributing this fork.
