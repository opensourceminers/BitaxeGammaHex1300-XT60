# Bitaxe Gamma Hex 1300 – XT60 variant (rev. P04)

PCB design of the Bitaxe Gamma Hex 1300 (6× BM1370) open-source Bitcoin miner with a modified power input:
the rear 6-pin Molex connector is replaced by an **XT60 connector on the front side, at the right board edge**.

- Upstream design: [bitaxeorg/BitaxeGammaHex @ 0c2a232](https://github.com/bitaxeorg/BitaxeGammaHex/tree/0c2a232cd7336dbad840f4e829d85bd813e88b0d)
- Licence: CERN-OHL-S-2.0, see [LICENSE](LICENSE). The upstream README is kept in [XT60/doc/README-original.md](XT60/doc/README-original.md).

## Modification notice (CERN-OHL-S-2.0, section 3.3 b)

Modified by opensourceminers.de on 20 December 2026 and 22 December 2026. Changes from the upstream design:

- **Power input:** J5 changed from the rear 6-pin Molex to an XT60PW-M through-hole connector on the front side, at the right board edge, facing right.
  Pin 1 = GND, pin 2 = +12 V.
- **Layout:** 12 V connection on In3.Cu rerouted to the new connector position, 18 vias removed.
- **Silkscreen (22 December 2026):** front legends of the former Molex connector ("12V", "−", "+") removed. The polarity is marked next to J5.
- **BOM part numbers clarified** (schematic connectivity unchanged):
  - L1–L4: SLC1175-271MEC (270 nH, matching the schematic value; the upstream BOM listed SLC1175-121MEC).
  - Ten 0402 100 nF positions: GRM155R71E104KE14D (25 V).
  - U3–U6 TPS546D24SRVFR, U16 EMC2103-4-AP-TR and J2 FPC-05FB-30PH20 as in the upstream BOM.
- Design files saved with KiCad 10.0.8.

## Repository contents

| Path | Content |
|---|---|
| `XT60/` | KiCad project (schematic, PCB, symbol and footprint libraries, 3D models) |
| `XT60/doc/` | Schematic as PDF, front view with XT60 position, DRC/ERC reports |
| `Fabrication/` | Gerber (13 layers), drill files (PTH/NPTH separate), Gerber job file |
| `P04-Gerber-Drill.zip` | Same files as `Fabrication/`, zipped for upload to a PCB fab |
| `Assembly/` | BOM and pick-and-place file (CPL) |
| `Checks/` | IPC-D-356 netlist for electrical test, drill report, netlist (XML) |
| `Firmware/` | ESP-Miner NVS configuration template for board version 1300 |

## Fabrication

- 6-layer FR4, nominal thickness 1.60 mm, 35 µm copper on all layers.
- Layer order top to bottom: F.Cu / In1 / In2 / In3 / In4 / B.Cu. Nominal dielectric thicknesses 0.100 / 0.535 / 0.100 / 0.535 / 0.100 mm.
- Board outline approx. 96.88 × 136 mm. Black solder mask, white silkscreen.
- 1070 plated and 5 non-plated holes (including slots). Keep the internal display cut-out and the plated slots.
- Agree on surface finish, via-in-pad filling/capping, tolerances and stencil apertures with your fab.
  Use `Checks/P04.d356` for the electrical test.

## Assembly

- `Assembly/BOM-P04.csv` and `Assembly/CPL-P04.csv` belong together: 301 placements, 7 on top (A1–A6 BM1370, J5 XT60) and 294 on the bottom. R67 is not populated (DNP).
- CPL coordinates are KiCad absolute coordinates in mm (negative Y, bottom side not mirrored in X).
  Check rotations, pin 1 and polarity in your assembler's preview.
- Display, cooling, fans, power supply, cables and enclosure are not part of this PCB design.

## Firmware

The board runs [ESP-Miner](https://github.com/bitaxeorg/ESP-Miner/tree/a2ea303b1f83fe1b0dead5ea85a140c85031fc42) (GPLv3, see `Firmware/GPL.txt`) as board version 1300.
`Firmware/config-1300.template.csv` is a configuration template: enter your own Wi-Fi, pool and worker details before flashing.

## Design checks

DRC and ERC reports are in `XT60/doc/`. The findings match those of the upstream design (`*-original.txt`). 0 unconnected pads.

## Licence and warranty

This design is licensed under the CERN Open Hardware Licence Version 2 – Strongly Reciprocal (CERN-OHL-S-2.0).
If you distribute modified versions or products made from it, you must provide the complete modified source under the same licence.
It is provided as is, without any warranty, see section 6 of the licence.
