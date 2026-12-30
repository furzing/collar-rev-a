# Collar Rev A

Al-Rhim Sat wildlife collar. One mainboard design for three collars. Build and test one prototype first.

**Status** — KiCad project setup. The schematic sheets contain scope notes only. No circuits, final pins, board outline or fabrication files have been released.

## Start here

1. Read the [three system diagrams](docs/system-diagrams.pdf) or open the [editable Draw.io file](docs/system-diagrams.drawio).
2. Pick an unassigned [task](docs/tasks.md) and claim it in [Issues](https://github.com/furzing/collar-rev-a/issues).
3. Check the [engineering workbook](docs/engineering.xlsx) for decisions, proposed interfaces, power inputs and bench tests. Read the [power review](docs/power-review.md) before selecting a battery or regulator.
4. Follow [the contribution guide](CONTRIBUTING.md). Open [collar-rev-a.kicad_pro](hardware/kicad/collar-rev-a.kicad_pro) in KiCad 10 from your local clone.

## Shared design

| File | Scope |
| --- | --- |
| [Root](hardware/kicad/collar-rev-a.kicad_sch) | Connect the four sheets after interface review |
| [MCU](hardware/kicad/mcu.kicad_sch) | Controller, real-time clock, record storage and debug |
| [GNSS](hardware/kicad/gnss.kicad_sch) | Position, time, backup supply and antenna clearance |
| [Radio](hardware/kicad/radio.kicad_sch) | LoRa module, control and antenna feed |
| [Power](hardware/kicad/power.kicad_sch) | Battery, switched rails and health sensing |
| [PCB](hardware/kicad/collar-rev-a.kicad_pcb) | One layout. Four layers and 1.6 mm are provisional. |

The [system baseline](docs/baseline.md) separates mission inputs from proposed hardware. Start the schematic blocks now. Wait for verified footprints, interfaces and mechanical constraints before routing.
