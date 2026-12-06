# Roadmap

Day numbers count learning sessions, not calendar dates. Revision days don't move the counter. Every 7th day is a review day.

## Phase 0: Foundations (Days 1–10)
- What a chip is, how it is made, where physical design fits
- Binary, logic gates, flip-flops, what a clock does
- Goal: explain the chip flow in 2 minutes

## Phase 1: Transistors, technology nodes, standard cells (Days 11–30)
- The CMOS transistor as a switch, the inverter
- **Technology nodes**: what 3 nm vs 2 nm means at the transistor level
- **Power, performance, area (PPA)**: what improves, and what it costs, when the node shrinks
- **Standard cells**: how one is built, why smaller cells help
- Delay, power, why wires matter
- Just enough Verilog to read a netlist, Linux command line, basic Tcl

## Phase 2: Static timing analysis (Days 31–47)
- Setup and hold, slack, clock skew, critical paths
- The most important concept in physical design, so lots of small problems by hand

## Phase 3: The physical design flow, hands-on (Days 48–78)
- Floorplanning, power planning, placement, clock tree synthesis, routing
- Hands-on with OpenLane / OpenROAD on the SkyWater 130 nm kit, viewing layouts in KLayout
- Each step: one concept day, one lab day

## Phase 4: Signoff (Days 79–95)
- DRC, LVS, IR drop, electromigration, crosstalk
- ECOs, the late-stage fixes

## Phase 5: AI for physical design automation (Days 96–105)
- Where the time goes between RTL and tapeout
- What can be automated with AI so a team can ship more than one chip a year
- Tapeout cadence and why it is slow

## Phase 6: Capstone (Days 106–125)
- A small design (counter first, then a tiny RISC-V CPU) from RTL to GDSII
- Walk through it with an industry physical designer and get critique

## Market and industry track (weekend reads, alongside Phases 1–5)
- Data centers: CPU vs SoC, who is power hungry, who is area hungry, which application needs what
- General-purpose CPU, SoC and NoC: what the market needs to operate
- Why Nvidia is so successful
- Why only TSMC fabricates the leading chips
- What kinds of chips go into defense, and what goes into other applications
- The biggest technology concern in the market today
