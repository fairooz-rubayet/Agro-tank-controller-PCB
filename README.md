# Agro PCB (ESP32-C3 Tank Controller)

Completed KiCad PCB design for an ESP32-C3-based agricultural tank/pump controller.

## Overview

- **MCU:** ESP32-C3-MINI-1 (Wi-Fi/BLE)
- **Motor driver:** DRV8833 dual H-bridge (2 motor channels: MOTOR_L / MOTOR_R)
- **Power:** buck-boost power stage (LX1/LX2, VIN/VOUT/PS/SYNC) with 3V3 rail
- **Interfaces:** USB-C (power/data), screw terminal input (J1), 2x JST-PH motor outputs (J2/J3)
- **User I/O:** BOOT/EN buttons, status/control nets (MOTOR_EN, AIN/BIN control)
- **Board:** 2-layer, 70 x 45 mm, 4x M3 mounting holes

## Repository contents

- `Agro project.kicad_sch` / `Agro project.kicad_pcb` / `Agro project.kicad_pro` - KiCad schematic & PCB
- `Agro project.net` - netlist
- `spec.json` - board build/routing spec (footprints, placement, zones)
- `ProtoFlow_Parts.pretty` / `ProtoFlow_Parts.3dshapes` / `ProtoFlow.pretty` - local footprint/3D libraries
- `fab/` - fabrication outputs (Gerbers, drill, BOM/position, fab zip)

## Status

- Schematic/ERC: clean
- PCB: routed, zones filled, DRC **0 errors / 0 unconnected** (KiCad 8 DRC)
- Fabrication package generated in `fab/` (`Agro project-fab.zip`)

## Notes

The PCB file is saved in KiCad 8-compatible format so it opens in KiCad 8/9/10. Open the `.kicad_pro` in KiCad and use View -> Zoom to Fit if needed.

## License

MIT (see `LICENSE`).
