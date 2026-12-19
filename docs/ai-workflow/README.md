# AI-assisted design workflow (Altium + Claude)

This page records how I used Claude (Anthropic's AI assistant) while designing the Flight Controller SoM Rev A in Altium Designer, what it actually did, where it was wrong, and how each of its outputs was checked. Every "plan" picture below is the original file Claude produced during the design in November 2026. Every "built" picture is rendered from the released files in this repo ([`jlcpcb/FC_SoM_RevA_Gerbers.zip`](../../jlcpcb/FC_SoM_RevA_Gerbers.zip) and [`FC_SoM_RevA_Schematic.pdf`](../../FC_SoM_RevA_Schematic.pdf)), so you can compare the two yourself.

**Status of the board:** Rev A is built and shipping, and not yet powered. Nothing on this page is a measured result. It describes a design process, not a validated product.

## Summary

| | |
|---|---|
| What I did | Requirements, architecture, part choices and limits, schematic capture, placement, most of the hand routing, every run of Altium and its DRC, and sign-off of every result |
| What Claude did | The pin assignment (MCU ball to peripheral to connector pin), reviews against datasheets, netlist cross-checks, a per-ball fanout plan, trial routes drawn as maps, generated Altium scripts that place tracks and vias, DRC triage, schematic re-layout, release-file checks |
| What the team did | Agreed the buses and interfaces (firmware and hardware together). A teammate checked the pinout by hand, pin by pin, before the order and found no errors. |
| How it saw the design | Only through files I exported: netlists, pick-and-place, the board saved as PCB ASCII or PcbDoc, DRC reports, PDFs. It parsed them with its own Python scripts. |
| What it could not do | Run Altium, run DRC, or test any script it wrote. Every script was first run by me on a copy of the board. |
| Routing progress | 20 signal nets complete on 12 Nov, 146 of 206 on 13 Nov (morning), all nets except deliberate test points by 14 Nov |
| DRC count during cleanup | 1,710 → 1,150 → 112 → 78 → 0 |

The layout phase was planned for three weeks and took about four days (my estimate, not logged; there were pauses between design days). I would not credit that to "AI routing". The speed came from planning every via and every lane before routing, and from getting a second read of the board file after each chunk.

## The workflow at a glance

Who did what, from requirements to the fab order. Blue is AI-generated, green is people, grey is a tool.

```mermaid
flowchart TD
    classDef ai fill:#DCEBFA,stroke:#1F77B4,color:#0B2545
    classDef human fill:#DFF3E1,stroke:#2CA02C,color:#12351A
    classDef tool fill:#EEEEEE,stroke:#888888,color:#222222

    R["Requirements and bus choices<br/>me + firmware team"]:::human
    P["Pin assignment<br/>ball / peripheral / connector pin<br/>Claude, from datasheet AF tables"]:::ai
    X["STM32CubeMX and<br/>ArduPilot hwdef generator"]:::tool
    A["Team agrees the interface<br/>pin tracker passed around"]:::human
    S["Schematic capture in Altium<br/>me"]:::human
    SR["Schematic and pin-function reviews<br/>Claude, against 14 datasheets"]:::ai
    F["Fanout and routing plan<br/>Claude, from the board file"]:::ai
    L["Placement and routing in Altium<br/>me, by hand and with generated scripts"]:::human
    D["Altium DRC"]:::tool
    M["Manual pin-by-pin check<br/>a teammate, no errors found"]:::human
    O["Release-file check, then order"]:::human

    R --> P --> X --> A --> S --> SR --> F --> L --> D --> M --> O
    SR -. fixes .-> S
    D -. violations .-> L
    X -. conflicts .-> P
```

## The loop

There is no Altium plug-in involved. Claude only ever saw files I exported, and I ran everything it produced. This loop repeated for each chunk of layout work:

```mermaid
flowchart LR
    classDef ai fill:#DCEBFA,stroke:#1F77B4,color:#0B2545
    classDef human fill:#DFF3E1,stroke:#2CA02C,color:#12351A
    classDef tool fill:#EEEEEE,stroke:#888888,color:#222222

    E["Export from Altium<br/>PCB ASCII, netlist, DRC report"]:::human
    C["Claude parses the files<br/>checks against plan and datasheets"]:::ai
    G["Output: a table, a map,<br/>or a script with a preview"]:::ai
    H["I route from the map, or run<br/>the script on a COPY"]:::human
    V["Repour and run Altium DRC"]:::tool

    E --> C --> G --> H --> V --> E
```

Rules I kept through the project:

1. **Altium DRC is the authority.** Claude's own clearance checks were useful but did not see copper pours or the rule set at first.
2. **Scripts run on a copy, one net first, then the bundle.** Each step is one undo.
3. **After any scripted change, export and have the file read back.** A script that "ran" is not proof that it changed anything (see Mistakes, below).
4. **Schematic edits must leave the netlist identical.** Design » Update PCB Document has to show an empty change list.

## 1. Before layout: reviews and cross-checks

| Date | Check | Input | What it found |
|---|---|---|---|
| Sept to Oct | Architecture, five revisions | My requirements, ArduPilot board definitions | Three peripheral over-subscriptions that prose had hidden: one UART unassigned, five I2C buses on a four-bus part, three CAN buses on a two-bus part |
| 6 Nov | Schematic review | Schematic PDF, MCU netlist, pin tracker | Six blockers, including VDDLDO tied to the core rail instead of 3V3, raw carrier voltage bypassing the eFuse on the payload connector, and an EEPROM write-control pin with no MCU connection |
| 11 Nov | SoM against carrier, pin by pin | Both netlists | I2C SCL/SDA swapped on two buses, USB D+ and D− labelled as the same net, payload connector with no grounds wired |
| 14 Nov | Pin-function review, every IC pin against its datasheet | Netlist from the saved board, 14 datasheets | No wiring errors. Two resistor-divider errors on the power path: eFuse over-voltage cut-off was 5.72 V while the parts behind it are rated 5.5 V, and the mux threshold could brown the board out above the eFuse under-voltage point. Both fixed with resistor values only. |

### Pin assignment

I did not assign the pins one by one, and I want that to be clear. The mapping from the 265 MCU balls to peripherals and to the 140 connector pins was generated by Claude from the STM32H757 datasheet alternate-function and ADC tables, then checked in STM32CubeMX and by running a draft through ArduPilot's hwdef generator, which is the only real DMA-conflict check before hardware.

```mermaid
flowchart LR
    classDef ai fill:#DCEBFA,stroke:#1F77B4,color:#0B2545
    classDef human fill:#DFF3E1,stroke:#2CA02C,color:#12351A
    classDef tool fill:#EEEEEE,stroke:#888888,color:#222222

    B["Bus list<br/>which UARTs, SPIs, I2Cs,<br/>CAN, PWM, ADC<br/>agreed with firmware"]:::human
    P["Pin map v1 to v3<br/>Claude"]:::ai
    C["CubeMX<br/>valid alternate functions"]:::tool
    W["hwdef generator<br/>DMA and timer conflicts"]:::tool
    T["Pin tracker<br/>one spreadsheet of record"]:::ai
    K["Team review<br/>firmware and carrier"]:::human
    M["Manual pin-by-pin check<br/>before the fab order"]:::human

    B --> P --> C --> W --> T --> K --> M
    W -. conflict .-> P
    K -. change request .-> P
```

| Step | Who |
|---|---|
| Which buses and how many (the requirement) | The team: firmware and hardware agreed this together |
| Which ball carries which signal, and which connector pin it lands on | Claude, in three iterations alongside the floorplan |
| Tool checks (CubeMX, hwdef generator) | Run on Claude's output |
| Circulating the tracker to agree the interface | The team |
| Final manual check of every pin, before the order | A teammate, independently of me and of Claude. No errors found. |

That last row is the one I would not skip. An AI-generated pin map checked by AI-written reviews is one source of truth checking itself. The independent human pass is what made me comfortable ordering.

Rules the pin map had to respect, which came out of those iterations: the first four PWM channels on non-complementary timer channels and grouped by timer, backup-domain pins only for slow signals, the `_C` analog pads treated as separate balls, and no debug-pin overlap.

### Netlist-against-tracker diff

A small tool came out of this stage that I would reuse on any board: a script that diffs the exported netlist against the pin-tracker spreadsheet. It caught pin drift, designator drift and net-name drift after each schematic change.

## 2. The planning workbook

With the parts placed, I exported the netlist, pick-and-place and board file and asked for one workbook that plans the layout before any track is drawn. It was rebuilt from the board file after each routing session, so its tick columns always reflected the real board. Its sheets:

| Sheet | Rows | What it answers |
|---|---|---|
| Strategy | 29 steps | What to do, in what phase, and what "done" looks like for each step |
| Routing order | 139 nets | The exact sequence to route, one net per row: fanout, layer, lane, where it ends |
| U1 Fanout | 265 balls | Via type, direction, X/Y and escape layer for every BGA ball |
| Connector vias | 140 pins | Via position and arrival layer for every pin of both DF17 connectors |
| Passives | 60 parts | Distance of each pull-up, filter and series resistor to its ball and its load, with a verdict |
| Ball map | 17 × 17 | The BGA as a grid, each cell showing net, layer and dogbone direction |
| Lane maps | drawings | Trial-route pictures (section 4) |

### Layout priority (Strategy sheet)

| Phase | Steps | Rule |
|---|---|---|
| A. Set up Altium | Rename layers L1 to L8, via templates, BGA room rules 0.1/0.1 mm, colour nets by lane, lock anchors | Nothing is placed until the rules and layer names are right |
| B. Finish placement | Every part on the board, fix the two passives that were 15 to 27 mm from their balls, lock everything under the BGA | Via sites were checked against the bottom-side parts, so moving a capacitor 0.2 mm can block one |
| C. BGA vias, no routing | 48 GND vias, 36 power vias, 80 signal vias, 43 unused balls left bare | All vias before any track. Unused balls are the spare channels. |
| D. Connector via fields | J5, J4, then GND and power pins | Vias on the MCU-facing side only, staggered |
| E. Critical routes | SMPS loop, crystal, USB pair, SDMMC | While the board is still empty |
| F. Bundles | Sensor side, J4 lanes, J5 lanes, debug side, out-of-order nets | Inner layers before outer |
| G. Power and finish | L4 pours, return-path vias, DRC, re-check against the guide | |

### Routing order (139 nets)

| # | Phase | Nets | Why at this point |
|---|---|---|---|
| 1 | SMPS loop | 2 | Highest current and noisiest; gets the shortest path first |
| 2 | Crystal | 2 | Shortest and most sensitive; stays on L1 inside a guard ring |
| 3 | USB pair | 2 | Needs one unbroken layer |
| 4 | SDMMC | 6 | Takes the east L6 channels first |
| 5 | Sensor-side parts | 19 | Short, fixed by the sensor positions |
| 6 to 9 | J4 lanes on L6, L3, L8, L1 | 10, 25, 2, 15 | Inner layers first: they have the least room under the BGA |
| 10 to 12 | J5 lanes on L6, L3, L1 | 10, 17, 17 | Same order |
| 13 | Debug side, LEDs, card detect | 8 | Slow and flexible; fill what is left |
| 14 | Leftovers | 4 | Multi-drop reset net and late parts |

### BGA fanout directions (U1 Fanout and Ball map sheets)

This is the workbook's per-ball plan drawn as a picture. Colour is the layer the net escapes on. A line is a dogbone and shows its direction; a dot inside the ball is a via-in-pad. The centre of each via is black if the released drill file has a hole at that coordinate.

![BGA fanout plan for all 265 balls with the released drill hits overlaid](img/09-bga-fanout-plan.png)

The decisions behind it:

- **Outer two rings leave on L1 with no via.** Everything deeper drops to L3 or L6.
- **Hybrid via pattern.** Via-in-pad on the 48 balls that have a same-net pad directly underneath (mostly decoupling capacitors), dogbones on the other 116. With dogbones only, 36 balls had all four dogbone sites covered by bottom-side capacitor pads.
- **Stay at 8 layers.** Based on a channel count per BGA edge against about 32 available. This estimate turned out to be optimistic (section 3).
- **Check against the release:** 161 of the 164 planned BGA vias are in the released drill file at the planned coordinates.

Parts of this plan were wrong and were revised during routing; see [section 3](#3-the-first-plan-was-wrong-and-how-that-was-caught).

### Connector via plan (Connector vias sheet)

![Connector via plan for J5 and J4 with the released drill hits overlaid](img/10-connector-via-plan.png)

- 0.35 mm pad, 0.2 mm hole, the same via as under the BGA, so the board has one small drill size.
- No via-in-pad: the via is wider than the 0.25 mm pad.
- Both rows put their vias on the MCU-facing side, alternating 0.95 mm and 1.6 mm from the pad centre. A single row at 0.5 mm pitch leaves 0.3 mm hole to hole, which is under the limit for different nets.
- 113 of the 127 planned connector vias are in the released drill file at the planned coordinates. The first version of this sheet had the far row closer in; I moved it out during routing and the guide was updated to match.

### Lanes

Each of the 95 connector nets was given a lane: connector, layer, and west-to-east position (for example `J4-L3-05`). Tracks on one layer cannot cross, so each net goes on a layer where its order at the BGA already matches its order at the connector. Crossings are solved by layer, not by detours. Five nets were out of order; three same-family pin swaps cut that to two.

### Passive placement audit (Passives sheet)

Every pull-up, filter and series resistor was measured against its ball and its load from the pick-and-place file.

| Part type | Rule checked | Count |
|---|---|---|
| ADC low-pass filter | Capacitor within 3.5 mm of the ADC ball, order ball, capacitor, resistor, connector | 5 R + 5 C |
| Chip-select pull-up | At the slave device, so the line is held high wherever the track is cut | 6 |
| I2C pull-up | Anywhere on the routed path, no branch longer than 2 mm | 8 |
| Series resistor (SD clock and others) | Within 5 mm of the driving ball | 4 |
| SD pull-ups | On CMD and D0 to D3, none on CLK | 6 |
| Crystal load capacitor | At the crystal | 2 |

The first pass flagged two parts: the SD clock series resistor and the reset capacitor were 15 to 27 mm from their balls. Both were moved to under 5 mm before fanout.

## 3. The first plan was wrong, and how that was caught

I started routing the south connector on L6 and got stuck. I sent a screenshot and the board file. Left is my Altium view; right is Claude's plot of the same file, with the planned pin pairings in red.

![My first L6 routes next to Claude's read of the board file](img/01-first-attempt.png)

The board file showed that I had followed the plan and the plan had two flaws:

1. **Lane order is not enough.** One net (FMU_CH4) was boxed in because its neighbour passed on the wrong side of its via. The guide gave an order but never said which side of each via to pass.
2. **The channel estimate counted the wrong row.** About 24 nets had to cross one via row that has about 13 gaps per layer. The earlier "22 of 32 channels" figure was not a routed trial.

The fix was to stop estimating and trial-route. Claude wrote a simple grid router (0.05 mm grid, the board's own 0.1/0.1 mm rules, existing vias and tracks as obstacles) and produced a map per connector per layer. I ripped up six tracks and routed from the maps.

## 4. Trial routes against the released board

Same window, same coordinates. Left: the trial route I routed from. Right: that copper layer in the released Gerbers.

**South connector (J4) on L3**

![J4 on L3, trial route next to released Gerber](img/02-j4-l3-plan-vs-built.png)

**South connector (J4) on L6**

![J4 on L6, trial route next to released Gerber](img/03-j4-l6-plan-vs-built.png)

A day after these maps, a read of the saved board showed 56 of the 57 proposed inner-layer routes on the board, each on the proposed layer. The maps came with a corner list per net (X, Y in mm), so hand routing was mostly copying coordinates.

## 5. Scripted routes

The remaining connector nets all started on outer-ring balls where the top layer was already walled in, so each needed a short top-layer stub, a new via, then an inner layer. Copying those by hand was slow, so I asked whether a script could place them. Claude generated DelphiScript files that add tracks and vias with nets assigned, one undo step per procedure, plus a preview picture of exactly what each script would place.

**J4, 13 nets: script preview against the released board**

![J4 script preview next to released Gerber](img/04-j4-script-vs-built.png)

**J5, 19 nets: script preview against the released board**

![J5 script preview next to released Gerber](img/05-j5-script-vs-built.png)

**Last 20 signal nets and 20 open ground pads: script preview**

![Preview of the final route script on four layers](img/06-final-routes-script-preview.png)

How much of the scripted copper survived: I measured it for this page. Of the 330 track segments in the J4 and J5 scripts, 154 are still in the released Gerbers at the same coordinates. The other half I moved or re-routed by hand in the two weeks that followed (clearance from the crystal and inductor, shorter paths, teardrops, a later magnetometer bus change). So the scripts got the board to "connected and rule-clean" quickly; they did not produce the final geometry.

## 6. DRC triage

The first DRC report I sent listed zero un-routed nets while 33 were still open. Claude noticed the mismatch from the board file: the batch checks for Clearance, Short-Circuit and Un-Routed Net were unticked. With them on, the count was 1,710.

| Step | Violations | What changed |
|---|---|---|
| Real DRC enabled | 1,710 | About 1,300 were template rules I never deleted, and a default via rule outranking the BGA rule |
| First cleanup | 1,150 | One real find in the noise: two vias of different nets on a floating connector shield pad, shorting 3V3 to ground |
| Rule fixes by hand | 112 | 49 waivable, 63 real |
| Waivers with written reasons | 78 | Judged against JLCPCB's published capabilities, fetched that day |
| Last routes, repour | 0 | |

Each violation was sorted into fix, fix the rule, or waive with a reason. Un-routed nets, antennae and shorts were never waived.

## 7. Schematic re-layout with a netlist proof

After the board was routed I wanted the schematic to read like a professional one, without touching the PCB. Three things were done:

- **Templates and title blocks** generated by script (logo, revision, status, sheet n of N, colour key).
- **Colour coding by signal family** (SPI, I2C, UART, CAN, analog, PWM, power rails) for labels, ports, harnesses and rail wires.
- **Re-layout of the three densest sheets**: both carrier connector sheets and the MCU I/O sheet. Claude read the SchDoc files, planned a new arrangement (blocks in framed columns, ports the same width, labels in justified columns), rendered a preview, and wrote the sheets only after an offline check that every pin kept its net.

Left: the offline preview. Right: the page in the released schematic PDF.

![J4 connector sheet, preview next to released PDF](img/07-schematic-j4-plan-vs-built.png)

![MCU I/O sheet, preview next to released PDF](img/08-schematic-mcu-io-plan-vs-built.png)

The check that makes this safe: before and after each write, every connection point was compared against the netlist in the board file. All 154 component pins on the two connector sheets and all 289 connection points on the MCU I/O sheet kept the same net, port and harness entry. Then I confirmed in Altium that Update PCB Document listed no changes.

## 8. Release checks

The last use was dull and valuable: opening every output file before upload. Across the export reviews this caught a pick-and-place file from the day before (34 parts at the wrong position or side), a Gerber zip with no drill files, and a schematic PDF that was 17 bytes long.

## Mistakes the AI made

I am listing these because they are the part that matters if you want to copy this workflow.

| Mistake | Effect | What caught it |
|---|---|---|
| Channel estimate presented as if it were a routing plan | South bundle did not fit as planned | Reading the board file after my first routes |
| Guide gave lane order but not which side of each via to pass | One net boxed in | Same |
| Mixed via-in-pad and dogbones on neighbouring balls; ground dogbones pointed into escape gaps | A pocket south-west of the BGA lost its channels | Trial router could not get through |
| Guessed Altium scripting property names for design rules, twice | Rule-cleanup script ran without error and changed nothing | Reading the saved file back; I made those edits by hand |
| Used an identifier that is reserved in older Pascal dialects | "Program name expected" on load | Altium refused to run it |
| Recommended length matching on SDMMC, then withdrew it when I asked whether it was needed | None; caught before routing | Asking "is this necessary?" and getting the timing numbers |
| Own clearance check did not parse pours | New vias landed in pours | Altium DRC after repour |

The pattern: its analysis of files it could read was reliable, and its statements about Altium's behaviour, which it could not test, were not. So I sent files instead of descriptions, and treated every script as untested until Altium said otherwise.

## What I would do the same way on the next board

1. Export early and often. PCB ASCII, netlist and DRC report after every chunk.
2. Ask for a trial route of the densest edge before freezing the via pattern, not an estimate.
3. Ask for a preview picture with every script, and compare the board with the preview afterwards.
4. Keep one tracker. Each time a new guide was produced, the old ones were archived the same day.
5. Ask for numbers behind every recommendation. Several "best practices" (length matching, series resistors on every connector pin, a ten-layer stack) disappeared once the calculation was on the table.

## Reproducing the pictures

- Plan and preview pictures are unmodified apart from being placed next to the built view.
- Built PCB views are plotted from the Gerber and drill files in `jlcpcb/`, shifted by (50, 50) mm so the axes match the Altium coordinates used in November (the release export uses a 0,0 board origin).
- Built schematic views are pages of `FC_SoM_RevA_Schematic.pdf`.
