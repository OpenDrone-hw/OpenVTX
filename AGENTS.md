# OpenVTX

5.8 GHz analog video transmitter with a software-defined OSD, built for the
[OpenOSD-X](https://github.com/OpenOSD-X) firmware on an STM32G431. Parts are
selected and the project-local libraries exist; there is no schematic and no
board yet. The part list, pinouts, RF chain and board targets are in
[hardware/DESIGN.md](hardware/DESIGN.md), the design reference for the
schematic to come. Do not turn its values into specifications until the KiCad
files carry them.

## Repo

| | |
|---|---|
| KiCad project | `hardware/OpenVTX.kicad_pro`; no `.kicad_sch` or `.kicad_pcb` exists |
| Design reference | `hardware/DESIGN.md` |
| Local library | `hardware/lib.kicad_sym` (14 symbols), `hardware/lib.pretty/` (14 footprints), `hardware/lib.3dshapes/`, nickname `lib` |
| Reference | `hardware/DESIGN.md` "Reference Documents": links to the OpenOSD-X reference schematic, VPD table, block diagram and component datasheets |
| Research | `research/`: technical notes, reference material not decisions |

## Environment

There is no schematic or board to check yet. Once they exist, the ERC, DRC
and netlist commands in
[hardware-template](https://github.com/OpenDrone-hw/hardware-template/blob/main/AGENTS.md#environment)
apply to the schematic and board files beside `hardware/OpenVTX.kicad_pro`.

## Rules

The [OpenDrone board rules](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#board-rules) apply. Only what differs for this board is listed here.

## By task

- Draw the schematic: only on request, from `hardware/DESIGN.md`, in KiCad, into the schematic beside `hardware/OpenVTX.kicad_pro`.
- Fill MPN and Manufacturer fields from the LCSC numbers once a schematic exists: `python3 <OpenDrone-Tools>/kicad/add_mpn_fields.py hardware/OpenVTX.kicad_sch` to preview, `--write` to apply (sexpdata edit, re-saved with `kicad-cli sch upgrade --force`), KiCad closed; then ERC and a netlist diff. `<OpenDrone-Tools>` is a checkout of [OpenDrone-Tools](https://github.com/OpenDrone-hw/OpenDrone-Tools).
- Update the shared library: `git submodule update --remote hardware/KiCad-Library`, commit as its own reviewed change; run DRC once a board exists.
- Answer an RF or OSD question: read `hardware/DESIGN.md` and the documents its Reference Documents section links; the RTC6705 replacement study is `research/rtc6705-replacement.md`.
