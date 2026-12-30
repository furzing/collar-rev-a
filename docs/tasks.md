# Rev A tasks

Choose a task in [Issues](https://github.com/furzing/collar-rev-a/issues). The numbers identify tasks, not the order of work. D1-D9 refer to the [Decisions tab](engineering.xlsx). Start tasks 1-8 and plan the tests in parallel. Wait for the mechanical drawing and circuit review before routing.

## 1. Integration — Connect the root schematic

Coordinate the four child sheets. Check proposed signals against the Interfaces tab. Add root sheet pins and wires only after both ends agree.

**Check with** MCU, GNSS, Radio and Power for voltage, direction, pin pair and reset behavior.

**Completion criteria**
All child labels match the root. Save the ERC report and resolve every unexplained warning.

## 2. MCU — Design the controller and clock

Draw the STM32L476RGT6 power pins, decoupling, reset, boot, clock and SWD circuits in mcu.kicad_sch. Reserve UART, SPI, interrupts, enable lines and health inputs.

**Check with** Firmware for wake sources and flash needs. GNSS for timing. Power for sleep states. Radio for interrupt count.

**Completion criteria**
Publish the pin map, boot defaults and clock plan. Check alternate functions and debug access.

## 3. GNSS — Design position and time acquisition

Draw the SAM-M10Q supply, backup path and UART in gnss.kicad_sch. Decide whether a time pulse is needed. Document antenna clearance.

**Check with** MCU for UART and timer pins. Power for startup and backup. Mechanical for sky view. Firmware for timeout.

**Completion criteria**
Provide the schematic, antenna constraints and acquisition current test plan. Close D6.

## 4. Radio — Verify the radio and design the RF path

Confirm the exact module marking and supply before committing a footprint. Draw SPI, chip select, reset, interrupt lines, matching provision and antenna feed in radio.kicad_sch.

**Check with** Comms for channel and power reference. Power for peak current and switch timing. Layout for feed geometry.

**Completion criteria**
Close D1 and D2. Record measured output and current at +20 dBm and identify the antenna test connection.

## 5. Power — Correct the power budget and design the rails

Read docs/power-review.md. Restore the model inputs. Draw battery protection, regulation, load switching, test points and sensing in power.kicad_sch.

**Check with** Radio for measured current. Firmware for state durations. Comms for D3. Mechanical for battery space. Systems for D9.

**Completion criteria**
Deliver both energy cases, rail peak loads, sleep current and a schematic. Explain each health field under D4.

## 6. Firmware — Define the collar state machine and packet tests

Define first boot, three daily fixes, persistent queue, timed slots, ACK validation, schedule updates and missed-pass recovery. Keep test code in firmware/.

**Check with** Comms for D3, D5 and D8. MCU for clock and storage. Power for sleep and low-battery behavior.

**Completion criteria**
Provide test vectors for one full pass, a dropped ACK, restart, missing time and a full five-day queue.

## 7. Mechanical — Define the board envelope and release interface

Create a dimensioned drawing in mechanical/. Include holes, origin, heights, antenna and battery space, cable exits, access and keep-outs.

**Check with** GNSS and Radio for antenna clearances. Power for cell dimensions and charging. Systems for the release mechanism.

**Completion criteria**
Close D7. Supply the dimensioned outline and a list of any release connections for Layout.

## 8. Parts — Verify symbols, footprints and BOM

Check the exact manufacturer part, package and availability for each proposed component. Build project library entries and populate hardware/bom.csv.

**Check with** Each circuit task for part selection. Layout for assembly limits and pad geometry.

**Completion criteria**
For each part, link the drawing and check pin numbering, polarity, courtyard and footprint at actual size.

## 9. Layout — Place and route the prototype board

Wait for the outline, interfaces, footprints and fabricator stack-up. Edit only collar-rev-a.kicad_pcb. Import the netlist from the integrated schematic. Plan the return plane, RF path and test access.

**Check with** Mechanical for D7. Parts for verified footprints. Radio for antenna feed. Power for peak current and return paths.

**Completion criteria**
Review placement first. Before release, verify outline, connectivity, clearances and DRC. Review manufacturing outputs separately.

## 10. Bring-up — Prepare and run prototype tests

Use the Bench tests tab. Plan current-limited startup, rail measurements, programming, GNSS, radio, queue recovery and three-collar timing. Store evidence in tests/.

**Check with** Power for limits. Firmware for test builds. Comms for expected packets and timing. Layout for accessible pads.

**Completion criteria**
Record board revision, firmware commit, setup, measured values and pass or fail for T1-T10. Link failures to follow-up issues.
