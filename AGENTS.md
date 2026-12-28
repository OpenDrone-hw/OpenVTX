# OpenVTX

5.8 GHz analog video transmitter with a software-defined OSD, built for the
[OpenOSD-X](https://github.com/OpenOSD-X) firmware on an STM32G431. Parts are
chosen and the project libraries exist; there is no schematic and no board yet.

## Parts

| IC | Part | LCSC | Package | Notes |
|----|------|------|---------|-------|
| MCU | STM32G431KBU6 | C529358 | QFN-32 5x5mm | Native OpenOSD-X target. |
| RF Synth | RTC6705 | C913074 | QFN-40 6x6mm | Single source, see [research/rtc6705-replacement.md](research/rtc6705-replacement.md). |
| FEM | SKY85743-21 | C5348950 | LGA-24 3x5mm | 5V supply! Max +10dBm input! |
| Buck 5V | LMR51420YDDCR | C5383002 | SOT-23-6 | 1.1MHz, PFM. |
| LDO 3.3V | TLV75733PDRVR | C2868428 | WSON-6 2x2mm | 1A, 6.5uVrms noise |
| Rev Pol | AO3401A | C15127 | SOT-23 2.9x1.6mm | -30V |
| NTC | NCP15XH103F03RC | C77131 | 0402 | 10kOhm, B=3380K |
| Crystal | 8MHz 3225 | C367183 | SMD 3225 | For RTC6705 |
| ESD (x2) | PESD5V0S1BL | C2912556 | DFN1006-2 (0402) | One per UART line |
| Zener 12V | LNZ8F12VT5G-MS | C3018901 | SOD-882 (0402) | Gate clamp for AO3401A |
| Antenna | IPEX u.FL | C920232 | SMD | With pigtail to MMCX/SMA |
| FC conn | JST-SH 4P 1mm | C160404 | SMD | 5V, GND, TX, RX |
| WS2812 | WS2812C-2020-V1 | C2976072 | 2x2mm | Status LED |
| LED | 16-213/G6C-AK2L2VY/3T | C471422 | 0402 green | Power indicator |

## Reference documents

| Document | Source |
|---|---|
| First design calculations: passives, attenuator, buck, layout. Issues #23, #24 and #25 show faults in them | [DESIGN.md at b35869a](https://github.com/OpenDrone-hw/OpenVTX/blob/b35869a/hardware/DESIGN.md) |
| OpenOSD-X reference schematic (RTC6705 + RTC6671) | [OpenOSD-X `doc/043_OpenOSD-X_REFERENCE.pdf`](https://github.com/OpenOSD-X/OpenOSD-X/blob/main/doc/043_OpenOSD-X_REFERENCE.pdf) |
| VPD calibration table format and example | [OpenOSD-X `doc/vpd_table.pdf`](https://github.com/OpenOSD-X/OpenOSD-X/blob/main/doc/vpd_table.pdf) |
| System block diagram | [OpenOSD-X `doc/Connection.png`](https://github.com/OpenOSD-X/OpenOSD-X/blob/main/doc/Connection.png) |
| STM32G431xB datasheet | [STMicroelectronics](https://www.st.com/resource/en/datasheet/stm32g431kb.pdf) |
| LMR51420 datasheet | [Texas Instruments](https://www.ti.com/lit/ds/symlink/lmr51420.pdf) |
| SKY85743-21 | [Skyworks product page](https://www.skyworksinc.com/Products/Front-end-Modules/SKY85743-21) |
| NCP15XH103F03RC | [Murata product page](https://www.murata.com/en-global/products/productdetail?partno=NCP15XH103F03RC) |
| RTC6705 datasheet (RichWave publishes none; LCSC copy) | [LCSC C913074](https://www.lcsc.com/datasheet/C913074.pdf) |

## Repo

| | |
|---|---|
| KiCad project | `hardware/OpenVTX.kicad_pro`; no `.kicad_sch` or `.kicad_pcb` exists |
| Local library | `hardware/lib.kicad_sym` (14 symbols), `hardware/lib.pretty/` (14 footprints), `hardware/lib.3dshapes/`, nickname `lib` |
| Research | `research/`: technical notes, reference material not decisions; the RTC6705 replacement study is [research/rtc6705-replacement.md](research/rtc6705-replacement.md) |

## Environment

There is no schematic or board to check yet. Once they exist, the ERC, DRC
and netlist commands in
[hardware-template](https://github.com/OpenDrone-hw/hardware-template/blob/main/AGENTS.md#environment)
apply to the schematic and board files beside `hardware/OpenVTX.kicad_pro`.

## Rules

The [OpenDrone board rules](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#board-rules) apply. Only what differs for this board is listed here.
