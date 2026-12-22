# Validation status (2026-12-22)

Actual KiCad CLI output, produced during the portfolio engineering audit
on the committed `Agro project.kicad_sch` / `Agro project.kicad_pcb`
files with KiCad 10.0.8 (`kicad-cli sch erc`, `kicad-cli pcb drc`):

| Check | Result |
|---|---|
| Schematic ERC | **0 errors, 0 warnings** (`validation/erc-2026-12-22.txt`) |
| PCB DRC | **0 errors, 0 unconnected pads**; 27 warnings (`validation/drc-2026-12-22.txt`) |

The 27 DRC warnings are silkscreen clearance/clipping and
library-footprint override notices (`lib_footprint_mismatch` local
overrides). They do not affect manufacturability of the copper layers,
but "DRC-clean" should be read as "0 errors", not "0 warnings".

Reproduce locally:

```powershell
& "C:\Program Files\KiCad\10.0\bin\kicad-cli.exe" sch erc --output erc.txt "Agro project.kicad_sch"
& "C:\Program Files\KiCad\10.0\bin\kicad-cli.exe" pcb drc --output drc.txt "Agro project.kicad_pcb"
```

## Honesty notes

- The `fab/` Gerber/drill/BOM package in this repository was generated
  from this design; its presence does not by itself prove the board was
  ordered, fabricated, assembled, or powered on. No such claim is made
  here. Fabrication/assembly/test status requires maintainer confirmation
  (see the portfolio `UNVERIFIED.md`).
- Firmware for this board (ESP32-C3 application) is not included in this
  repository; the design is the hardware deliverable.
- Schematic, PCB, netlist (`Agro project.net`), BOM/position CSVs in
  `fab/`, and `spec.json` are present and spot-checked consistent
  (e.g. `spec.json` placements match the footprints/coords in DRC output).
