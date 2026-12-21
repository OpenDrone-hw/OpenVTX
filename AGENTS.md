# OpenVTX

5.8 GHz analog video transmitter with a software-defined OSD, built for the
[OpenOSD-X](https://github.com/OpenOSD-X) firmware on an STM32G431. Parts are
selected and the project-local libraries exist; there is no schematic and no
board yet. The part list, pinouts, RF chain and board targets are in
[hardware/DESIGN.md](hardware/DESIGN.md), the design reference for the
schematic to come. Do not turn its values into specifications until the KiCad
files carry them.

Incutec team agents: read `~/Incutec/AGENTS.md` (or `$INCUTEC_WORKSPACE/AGENTS.md`) first.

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

The [Board rules](#board-rules) at the end of this file apply, a CI-checked copy of the [hardware-template](https://github.com/OpenDrone-hw/hardware-template/blob/main/AGENTS.md#board-rules) section. Only what differs for this board is listed here.

## By task

- Draw the schematic: only on request, from `hardware/DESIGN.md`, in KiCad, into the schematic beside `hardware/OpenVTX.kicad_pro`.
- Fill MPN and Manufacturer fields from the LCSC numbers once a schematic exists: `python3 <OpenDrone-Tools>/kicad/add_mpn_fields.py hardware/OpenVTX.kicad_sch` to preview, `--write` to apply (sexpdata edit, re-saved with `kicad-cli sch upgrade --force`), KiCad closed; then ERC and a netlist diff. `<OpenDrone-Tools>` is a checkout of [OpenDrone-Tools](https://github.com/OpenDrone-hw/OpenDrone-Tools).
- Update the shared library: `git submodule update --remote hardware/KiCad-Library`, commit as its own reviewed change; run DRC once a board exists.
- Answer an RF or OSD question: read `hardware/DESIGN.md` and the documents its Reference Documents section links; the RTC6705 sourcing question is in `research/rtc6705-replacement.md`.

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
