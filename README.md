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

- **Apple HomeKey and RFID cards:** support HomeKey alongside card access using **MIFARE DESFire EV1** with secure authentication. The current NFC schematic uses an NXP PN532 frontend; secure DESFire authentication also depends on the firmware, key management, and correct implementation of the protocol.
- **ESP32-S3 and Wi-Fi:** use an **ESP32-S3-WROOM-1-N16R8** with an integrated PCB Wi-Fi antenna, 16 MB flash, and 8 MB PSRAM. Wi-Fi is the default intended network interface; actual operation depends on firmware configuration.
- **External NFC antenna:** connect an external 13.56 MHz NFC antenna through **J1, a Hirose U.FL connector**. The reader PCB contains the PN532 and antenna matching/filter circuitry, not an integrated NFC loop antenna.
- **Optional Ethernet:** allow users to add a **USR-ES1 / W5500 Ethernet module** to the provided through-hole footprint. IC1 is marked DNP (do not populate); the module and its pin headers are intentionally left for optional user installation.
- **Expansion GPIO:** bring GPIOs to pin headers for additions such as LEDs or relays. Drive external loads through suitable interface circuitry; do not connect them directly to ESP32 GPIOs.
- **Tamper input:** expose **GPIO21** for an enclosure contact, such as a reed switch held closed by a magnet when the enclosure is closed.
- **Addressable pixel output:** expose **GPIO48**, **+3.3 V**, and **GND** for an external WS2812-compatible pixel explicitly rated for the available supply voltage. This is a data/power interface, not an onboard RGB pixel or a 5 V output.

The integrated **Wi-Fi antenna and external NFC antenna are separate RF systems**. J1 is not an external Wi-Fi antenna connector. The selected WROOM-1 module does not provide a user-selectable internal/external Wi-Fi antenna jumper; using an external Wi-Fi antenna requires an appropriate module variant, such as WROOM-1U, and a reviewed footprint/layout.

## Tamper and pixel interface

The following pinout describes **J9 in layout draft [`3b9e6b2`](https://github.com/Jan21493/HomeKey-ESP32-PCB/commit/3b9e6b2ee98651fcf6220ecd655baafc2c194c33)** (2026-11-30). Older PCB revisions may differ; verify the schematic and pad numbers of the board being assembled. J9 is currently a straight **1x5, 2.54 mm** header and is not mechanically keyed.

| J9 pin | Signal | Function |
|---|---|---|
| 1 | Pull-up node | Connected to +3.3 V through R35 (10 kOhm); not internally connected to GPIO21 |
| 2 | `IO21_TAMPER` | GPIO21 tamper input |
| 3 | `IO48_PIXEL` | GPIO48 pixel data output |
| 4 | `+3.3V` | Peripheral supply; not 5 V |
| 5 | `GND` | Common ground |

### Enclosure tamper contact

The intended circuit uses a pull-up to +3.3 V and a voltage-free reed contact between GPIO21 and GND:

```text
+3.3 V -- 10 kOhm --+-- GPIO21
                   |
                 Reed
                   |
                  GND
```

With the magnet present and the enclosure closed, the reed contact is closed and the input reads **LOW**. Opening the enclosure removes the magnet, opens the contact, and produces **HIGH**. A broken contact wire also produces HIGH, provided the pull-up remains connected at the reader.

**Draft wiring caveat:** R35 currently pulls up J9.1, not J9.2. To use that resistor with this draft, bridge J9.1 to J9.2 on the mating connector and connect the reed between that joined node and J9.5. Alternatively, a future schematic revision can connect R35 directly to `IO21_TAMPER`. Without this connection or another enabled pull-up, the open-contact input floats.

Firmware must configure the input, evaluate it at startup, and debounce state changes. Consider input filtering and ESD protection for external wiring. This simple circuit does not detect a shorted cable and can be defeated by an additional magnet; it is not a supervised alarm loop.

### WS2812-compatible pixel at +3.3 V

Connect J9.3 to the pixel's **DIN**, J9.4 to **VDD**, and J9.5 to **GND**. GPIO48 carries data only; the pixel draws its supply current from the +3.3 V rail. The current draft connects GPIO48 directly to J9.3, without a series resistor or level shifter.

Use the exact LED manufacturer's voltage range, pinout, logic thresholds, and timing requirements. A generic "WS2812" designation does **not** guarantee 3.3 V operation. For example, the [Worldsemi WS2812B-2427-V6 datasheet](https://www.world-semi.com/downloads/datasheets/en/ws2812b-2427-v6-1.0.pdf) lists 3.3-5.3 V, but a nominal 3.3 V rail has no lower-voltage margin for this part. Account for regulator tolerance, wiring losses, and transient dips before selecting it.

Provide local decoupling at the external pixel (for example, 100 nF where required by its datasheet), consider a data-line series resistor, and budget the worst-case LED current together with ESP32, NFC, and optional Ethernet consumption. Do not power an arbitrary LED strip from this header. A 5 V-only pixel needs a separate suitable supply and, where required, a compatible level shifter; do not apply 5 V to an ESP32 GPIO.

## Power supply (schematic update, PCB not yet synchronized)

`Power.kicad_sch` now provides 24 V DC input, 3.3 V and 5 V (2 A). Run *Update PCB from Schematic* before routing the new parts.

| Stage | Parts | Notes |
|---|---|---|
| Input protection | J2 -> F1 (PTC 1.5 A/24 V) -> D5 (SS54, reverse polarity) -> D7 (SMBJ24A TVS) + C63 (47 uF/63 V electrolytic) | The electrolytic damps hot-plug ringing; the TPS5430 absolute maximum is 40 V. Keep D7/C63 close to the input. |
| 3.3 V | U5 TPS5430 (R16 10 k / R17 5k6 + R20 300 R) | unchanged |
| 5 V / 2 A | U6 TPS5430, L5 15 uH, D6 SS54 (R37 10 k / R38 3 k + R39 300 R, about 4.92 V) | Output caps C59/C60 are 10 V tantalum. Supplies the NFC front (J6 pin 1) and the pixel header J7 pin 2. |
| Pixel fuse | F2 (PTC 2 A/24 V) | Between +5V and the pixel supply node (C54). |

Switching loops of U5 and U6 must stay compact; keep the 5 V feed to the front away from the inductors.

## First prototype and assembly

The first build is planned as approximately **2–3 boards from JLCPCB**. The goal is to populate the base board except for the optional Ethernet module/header installation and intentionally unpopulated tuning parts, while favoring JLCPCB Basic parts and keeping Extended parts to a minimum. External NFC antenna, reed contact, magnet, and pixel are separate peripherals.

Use `JLCPCB` for the assembly catalog number and `JLC Class` for `Basic` or `Extended` where these fields are provided. Recheck availability, classification, DNP status, connector orientation, and through-hole assembly requirements when preparing the order; the current BOM is not a validated JLCPCB order.

## KiCad project

Open `Homekey.kicad_pro` in KiCad. `Homekey.kicad_sch` is the top-level schematic and includes `NFC.kicad_sch`, `ESP32.kicad_sch`, `Power.kicad_sch`, and `Ethernet.kicad_sch`. The optional USR-ES1 module interface is on the ESP32 sheet. The separate Ethernet sheet contains an alternative discrete Ethernet implementation whose symbols are excluded from the main board; do not confuse it with the optional module footprint.

`Square.kicad_sch` is present in the repository but is **not referenced by the top-level schematic**; treat it as a legacy/standalone sheet unless it is intentionally brought back into the design.

The repository also contains:

- `Homekey.kicad_pcb` — PCB layout
- `Ethernet.kicad_pcb` — separate Ethernet layout; not the main reader board
- `Homekey.pdf` — exported schematic
- `Homekey.xlsx` and `Gerbers/Homekey.xlsx` — BOM exports
- `Gerbers/` — fabrication exports
- `Homekey 3D.step.zip` and `Homekey-3D-render.png` — 3D exports

Regenerate the PDF, BOM, and fabrication files from the reviewed KiCad project after design changes. Do not assume the checked-in exports match a later schematic or PCB revision.

### Project-specific libraries

KiCad does not require a fixed folder name for a custom symbol or footprint library. The project includes these project-local libraries:

```text
Libraries/
├── USR-ES1.kicad_sym
├── WIZnet.kicad_sym
└── USR-ES1.pretty/
    └── USR-ES1.kicad_mod
sym-lib-table
fp-lib-table
```

`sym-lib-table` and `fp-lib-table` register these libraries using `${KIPRJMOD}` paths. Standard KiCad libraries are also required. Embedded symbol/footprint copies let KiCad display a design, but do not by themselves guarantee that every library reference can be resolved when updating it.

## Layout review and open prototype issues

These observations refer to main-branch draft **`3b9e6b2`**, reviewed with KiCad 10.0.8. They are recommendations, not schematic or layout changes.

| Priority | Finding | Recommended action |
|---|---|---|
| Before fabrication | The rectangular outline has four valid sides plus a zero-length Edge.Cuts segment at **X=109.037866, Y=117.713758 mm**. DRC reports malformed/self-intersecting outline errors. | Remove the extra segment, verify one closed outline, then refill zones and rerun DRC. The intended rectangle is approximately **90.37 x 50.01 mm**. |
| Before fabrication | Twelve U1 ground-pad holes and five PN532-area vias have **0.2 mm drills**, below the project's 0.3 mm minimum. The five vias are **0.4/0.2 mm**, also below the 0.5 mm minimum via diameter. | Prefer **0.6/0.3 mm** ordinary vias where space permits. Review U1 ground-pad holes separately against module land-pattern and assembly requirements; do not just delete them or relax constraints. Assess solder wicking and any filling/capping requirement for holes in solder pads. |
| Before fabrication | Minimum copper-to-board-edge clearance is configured as **0 mm**. | Set a nonzero constraint suitable for the chosen fabrication process, then check the whole board again. A clean DRC with this disabled constraint is not proof of safe edge clearance. |
| Functional | R35 and GPIO21 terminate on different J9 pins; the pixel data output has no series resistor. | Resolve/document the tamper connection as described above. Consider a source-side resistor for GPIO48 and appropriate external-interface protection. |
| Power integrity | U5's PH pad faces away from D4/L4, producing a spread-out switching-node connection. | Review rotating/repositioning U5, D4, L4, and the input bypass capacitor to reduce the high-di/dt loop area. Keep PH copper compact and feedback routing away from it; a wider trace alone does not solve loop inductance. Use the TPS5430 reference layout. |
| NFC performance | C15's RX-side pad is about **7.2 mm** from the PN532 RX pad; the matching network extends toward J1. | Bring the RX input branch closer to U2 where practical, preserve short RF return paths, and keep switching/pixel signals away. Validate matching with the actual external antenna, cable, and enclosure; component values are not universal. |
| RF/mechanical | The WROOM-1 antenna is at the left board edge with an F.Cu/B.Cu keepout. | Preserve the antenna keepout, including against copper additions, wiring, screws, metal enclosure parts, and external modules. Follow Espressif's antenna placement guidance. Do not treat the NFC connector as a Wi-Fi antenna option. |
| Mechanical | Four **3.2 mm NPTH mounting-hole footprints** have replaced large vias. They still share `REF**`; the lower-left hole is slightly offset from the upper-left hole's X coordinate and lower-right hole's Y coordinate. | Confirm against the enclosure drawing, align if intended, assign unique references such as H1-H4, and reserve clearance for screw heads, washers, and standoffs on both sides. A courtyard is not an automatic copper keepout. |
| Assembly/documentation | C18/C19 are labeled `NC`, but are not DNP or excluded from the BOM. PCB fields lag the schematic's `JLCPCB` fields; one ground test point also has a reference mismatch. | Explicitly mark unused tuning capacitors DNP, synchronize relevant fields/references without overwriting intentional footprint edits, and regenerate BOM/placement files. Inspect library-mismatch warnings individually. |
| Legibility | U1 silkscreen reaches the board edge. | Adjust nonessential footprint graphics; aim for readable labels around **1.0 mm height / 0.15 mm stroke**, with pin 1, polarity, TAMPER, PIXEL, +3.3 V, and GND clearly identified. |

The review reported **25 DRC errors, 16 warnings, and no unconnected items**, plus **49 schematic-parity warnings** (mostly missing PCB fields, duplicate mechanical references, and a test-point reference mismatch). The malformed outline must be fixed before relying on filled-zone geometry or final clearance results. These counts describe the reviewed draft, not subsequent revisions, and the board is **not fabrication-ready**.

Before ordering, run ERC and DRC on the synchronized final files, review ignored checks, verify solder-mask/paste and thermal-pad construction, and validate the power supply and NFC matching on assembled prototypes. `Square.kicad_sch` still contains standalone `RevK:` references that are not supplied as project libraries.

## Upstream

- [Original PCB project: lollokara/HomeKey-ESP32-PCB](https://github.com/lollokara/HomeKey-ESP32-PCB)
- [KiCad](https://www.kicad.org/)

## License

There is currently no `LICENSE` file in this repository. Confirm the applicable license with the upstream project before redistributing this fork.
