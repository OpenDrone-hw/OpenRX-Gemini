# OpenRX Gemini

Open-source dual-radio, dual-band ExpressLRS receiver. An ESP32-C3 controls two
LR1121 radio chains, each with its own U.FL antenna interface, for Gemini and
Xrossband operation. A separate ceramic antenna serves ESP32-C3 Wi-Fi.

Not in production: Incutec does not make or sell this version.

Incutec team agents: read `~/Incutec/AGENTS.md` (or `$INCUTEC_WORKSPACE/AGENTS.md`) first.

## Architecture

The ESP32-C3 (U1) runs ExpressLRS, communicates over UART0/CRSF, and controls
both LR1121 radios over a shared SPI bus with separate NSS, reset, busy and
DIO1 signals. A single 32 MHz TCXO feeds both radios. Each radio has the Mono
RF chain: 2.4 GHz passes through a filter and RFX2401C PA/LNA; sub-GHz uses the
LR1121 high-power output and 0900PC16J0042001E IPD; a SKY13373 selects the band
for its U.FL. Radio 1 feeds J1 and radio 2 feeds J2. In dual-band firmware,
radio 1 remains sub-GHz and radio 2 remains 2.4 GHz.

## Power

```text
5V pad (TP3)
└── TLV75533PDQNR (U2), 3.3 V
    ├── ESP32-C3 (U1) and status LED (D1)
    ├── LR1121 radios (U3, U6) and shared 32 MHz TCXO (OSC1)
    └── PA/LNAs (U4, U7) and RF switches (U5, U8)
```

## Key parts

| Function | Ref | Part | LCSC | Note |
|---|---|---|---|---|
| MCU | U1 | ESP32-C3 | | QFN-32 |
| 3.3 V LDO | U2 | TLV75533PDQNR | C2861882 | 500 mA |
| Dual-band radios | U3, U6 | LR1121IMLTRT | C7498014 | Two chains |
| 2.4 GHz PA/LNA | U4, U7 | RFX2401C | C19213 | |
| RF switches | U5, U8 | SKY13373-460LF | C150853 | |
| Sub-GHz IPDs | T1, T2 | 0900PC16J0042001E | C19842466 | |
| 2.4 GHz filters | FL1, FL2 | 2450FM07D0034T | C2651081 | |
| ELRS connectors | J1, J2 | U.FL-R-SMT-1(80) | C88374 | |
| Wi-Fi antenna | AE1 | 2450AT18A100E | C89334 | ESP32-C3 only |
| Shared radio TCXO | OSC1 | OW7EL89CENUYO3YLC-32M | C22381772 | 32 MHz |
| MCU crystal | X1 | CJ17-400001010B20 | C2875272 | 40 MHz |
| Status LED | D1 | XL-1010RGBC-WS2812B | C5349953 | |
| BOOT button | U9 | TS2306A | C2976675 | GPIO9 |

## Connectors and I/O

| Pad | Net | ESP32-C3 | Function |
|---|---|---|---|
| RX (TP1) | U0RXD | GPIO20 | CRSF telemetry from the controller |
| TX (TP2) | U0TXD | GPIO21 | CRSF channel data to the controller |
| 5V (TP3) | +5V | - | Supply input |
| GND (TP4) | GND | - | Ground |
| BOOT / U9 | BOOT | GPIO9 | UART download mode and button |

Shared SPI is SCK/MOSI/MISO on GPIO6/4/5. Radio 1 NSS/RST/BUSY/DIO1 are
GPIO0/2/3/1; radio 2 uses GPIO7/10/8/18. The RGB LED is GPIO19 in GRB order.

## Layout rules

Keep the two RF chains symmetric and isolated. Preserve their
controlled-impedance paths, via fences, exposed-pad via arrays and the Wi-Fi
antenna keepout. The shared TCXO fan-out must remain short and balanced.

## Firmware

ExpressLRS target `opendrone.rx_dual.gemini` (firmware
`Unified_ESP32C3_LR1121_RX`, platform `esp32-c3`, minimum version 4.1.0): the
`Generic C3 LR1121 True Diversity` layout with the board's RF switch table and
2.4 GHz power values. Upload methods are UART, Wi-Fi and Betaflight
passthrough. The definition lives in [OpenDrone-hw/OpenRX
`firmware/`](https://github.com/OpenDrone-hw/OpenRX/tree/main/firmware), the
one source for all OpenRX boards; this repository keeps no copy.

## Repo

| | |
|---|---|
| Maintainer | @bastian2001 |
| KiCad project | `hardware/OpenRX-Gemini.kicad_pro` |
| Root schematic | `hardware/OpenRX-Gemini.kicad_sch`; sheets `esp32-c3.kicad_sch`, `clock.kicad_sch`, and two instances of `lr1121.kicad_sch` |
| Board | `hardware/OpenRX-Gemini.kicad_pcb`, 6 layers, 1.0 mm |
| Local library | `hardware/lib.pretty/` and `hardware/lib.3dshapes/`, nickname `OpenRX-Shared` retained by the design; `shared/libs/OpenRX-Shared.3dshapes` is a compatibility link for embedded legacy model paths |
| Shared library | `hardware/KiCad-Library/`, submodule of [OpenDrone-hw/KiCad-Library](https://github.com/OpenDrone-hw/KiCad-Library), nickname `OpenDrone`; exact component datasheets resolve through the project text variable `OPENDRONE_LIB` |
| Design rules | `hardware/OpenRX-Gemini.kicad_dru` |
| Board setup | 0.09 mm clearance and track, via 0.35 on 0.20 drill |
| Firmware target | [OpenDrone-hw/OpenRX `firmware/`](https://github.com/OpenDrone-hw/OpenRX/tree/main/firmware) |

## Parts and datasheets

- **Per-repository part index:** `hardware/OpenRX-Gemini.kicad_sch` and its
  listed sub-sheets are authoritative for what this board fits. Export the
  netlist with the command below when a script-readable board index is needed;
  do not maintain a second hand-written BOM.
- **Proven shared parts:**
  `hardware/KiCad-Library/PARTS-USED.md` is the catalogue index. Its `Boards`
  column identifies every repository using each LCSC part; filter it for
  `OpenRX-Gemini` to get this repository's proven shared-part view.
- **Local-only parts:** inspect `hardware/lib.pretty/` and
  `hardware/lib.3dshapes/`, then verify supplier fields in the board
  schematic. Do not duplicate a shared part or datasheet.

## Environment

```sh
kicad-cli sch erc hardware/OpenRX-Gemini.kicad_sch
kicad-cli pcb drc --schematic-parity --refill-zones hardware/OpenRX-Gemini.kicad_pcb
kicad-cli sch export netlist --format kicadsexpr -o /tmp/OpenRX-Gemini.net hardware/OpenRX-Gemini.kicad_sch
```

This board has no board-specific scripts; any it gets go in a `tools` folder under `hardware`.

## Rules

The [Board rules](#board-rules) at the end of this file apply, a CI-checked copy of the [hardware-template](https://github.com/OpenDrone-hw/hardware-template/blob/main/AGENTS.md#board-rules) section. Only what differs for this board is listed here.

## Revisions

| Rev | Date | Change |
|---|---|---|
| rev2 | 2026-08-14 | Fab set re-exported. |
| rev1 | 2026-03-23 | First released OpenRX Gemini design. |

## By task

- Render the board for the README: `$KPY <hardware-tooling>/hardware/kicad/render_board.py hardware/OpenRX-Gemini.kicad_pcb --outdir images`, KiCad closed.

## Board rules

The same in every board repository, checked in CI. Edit only in
[hardware-template](https://github.com/OpenDrone-hw/hardware-template/blob/main/AGENTS.md#board-rules).

- **Never text-edit** `.kicad_sch`, `.kicad_pcb` or `.kicad_dru`. Use KiCad or
  the pcbnew API. kicad-skip loses KiCad 10 content: use a full S-expression
  parser, `kicad-cli sch upgrade --force`, then an ERC and netlist diff.
- **Close KiCad** before a script writes: it overwrites files on save and
  reads the library tables only at start.
- **Agents edit metadata only** (part numbers, datasheet links, text
  variables). They never change nets, wiring, routing, placement, footprints
  or a value that changes the circuit: a person does that by hand.
- **One person holds a layout at a time.** KiCad files do not merge: claim it
  on Discord first.
- **Run ERC and DRC** before every pull request, DRC with
  `--schematic-parity --refill-zones`. A new finding type or a higher count
  needs review before merge.
- **Project-local libraries only.** Place parts from `hardware/KiCad-Library`
  first (`PARTS-USED.md`), else import into `hardware/lib` with
  `<hardware-tooling>/hardware/kicad/import_part.py`, never raw `easyeda2kicad` output. A library update is its own reviewed commit, then DRC.
- **No suppliers, prices or quotes** in a repository.

On macOS `kicad-cli` is in `/Applications/KiCad/KiCad.app/Contents/MacOS/` and
`KPY`, KiCad's Python, is
`/Applications/KiCad/KiCad.app/Contents/Frameworks/Python.framework/Versions/Current/bin/python3`.
`<hardware-tooling>` is a checkout of Incutec hardware tooling.
Full guide: [CONTRIBUTING](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md).
