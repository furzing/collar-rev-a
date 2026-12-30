# Editing the collar project

Use KiCad 10.0.x. The initial project was checked with 10.0.9. Use the same patch version where possible.

## Claim a task

Pick an open task in Issues. Assign yourself or comment that you are taking it. State which files you will edit and what you need from other tasks.

## Work locally

Clone once. Open the project file in KiCad.

```sh
git clone https://github.com/furzing/collar-rev-a.git
cd collar-rev-a
git switch main
git pull --ff-only
git switch -c task/gnss
```

Replace `gnss` with your task. Use one branch per change. Keep one editor at a time on each schematic, the board, project settings, shared symbol library, diagram source and workbook. Coordinate shared changes in the issue first.

- Edit your child sheet. Agree signal name, direction, voltage, pin pair and reset state with the task on the other end. Update the workbook's Interfaces tab. Add hierarchical labels. Integration updates the matching root pins and connections.
- Put new project symbols in `hardware/kicad/libraries/Collar.kicad_sym` and footprints in `Collar.pretty`. Use project-relative paths. Check pad numbers and pin 1 against the exact part drawing.
- Keep mechanical drawings in `mechanical/`, firmware in `firmware/` and reproducible results in `tests/`. Remove private paths, credentials and raw location data.
- Edit the Draw.io source and export all pages to the PDF in the same change. Keep labels clear of lines. Review the PDF at normal zoom.

## Check and submit

Run from the repository root with KiCad CLI on PATH. Create a local `build` folder first.

```sh
kicad-cli sch erc -o build/erc.txt hardware/kicad/collar-rev-a.kicad_sch
kicad-cli pcb drc -o build/drc.txt hardware/kicad/collar-rev-a.kicad_pcb
git status --short
git add hardware/kicad/gnss.kicad_sch
git diff --cached --stat
git commit -m "Add GNSS receiver and backup supply"
git push -u origin HEAD
```

Stage only the files you changed intentionally. Open a pull request into main and link the task. Ask the affected task to check the interface. Resolve conflicting KiCad edits in KiCad and re-run the checks.

The initial DRC reports a missing outline. Mechanical must supply a dimensioned drawing before Layout draws Edge.Cuts. This must be resolved before fabrication. A clean ERC on empty sheets proves only that the project loads.
