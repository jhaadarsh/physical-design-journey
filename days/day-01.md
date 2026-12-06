# Day 1: What is a chip?

## Key ideas
- **Die shot**: a photo of the bare silicon inside a chip, with the packaging removed.
- **A chip** is a thin piece of silicon, often smaller than a fingernail, covered in **transistors**. A transistor is a tiny switch: on = 1, off = 0.
- Wire switches together and they make decisions (**logic**). Stack enough logic and you get a processor. A modern phone chip has around **20 billion** transistors.

## The chip is a city

| City | Chip |
|---|---|
| Buildings | **Cells**: small blocks of transistors, each doing one job |
| Roads and flyovers | **Wires**: routed on many stacked metal layers |
| Electricity grid | **Power network**: has to reach every cell |
| Master clock tower | **Clock**: keeps every cell in sync |
| Building codes | **Design rules**: set by the factory |

A **physical designer is the city planner**. They decide where every building goes, how the roads connect, that signals arrive on time, that power reaches everyone, and that every building code is followed.

## Where physical design fits (important)
1. **Spec**: what the chip should do
2. **RTL**: the behavior described in code (Verilog)
3. **Synthesis**: code becomes a **netlist** (a list of cells and how they connect)
4. **Physical design**: the netlist becomes a real layout (place, route, fix timing). This is us.
5. **Signoff**: final checks
6. **Tapeout**: the final layout file (**GDSII**) goes to the factory
7. **Fab**: the factory prints the chip on silicon

Before physical design, the chip is just code and a list of connections. After it, the chip is an exact picture of shapes a factory can build.

## RTL (Register Transfer Level)
- A **register** is a small storage box made of flip-flops. It holds a value until the next clock tick.
- On every clock tick, data **transfers** from register to register, passing through logic on the way.
- RTL describes that movement in code, such as Verilog:

```verilog
always @(posedge clk)
  count <= count + 1;   // every clock tick, count goes up by 1
```

- RTL says *what* the chip does. Synthesis turns it into real cells (the netlist). Physical design decides *where* those cells go on silicon.
- Physical designers don't usually write RTL, but they need to be able to read it.

## GDSII
- The final file of a chip design: an exact drawing of every shape that will be printed on the silicon.
- Only shapes (rectangles and polygons with nanometre coordinates), sorted into layers: metal 1, metal 2, transistor gates, and so on.
- The fab turns each layer into a photomask, a stencil used to print that layer onto the silicon.
- Netlist = list of cells and connections. GDSII = the final blueprint.
- GDS stands for Graphic Design System, a format from the 1970s. "Tapeout" comes from files once being shipped on magnetic tape.

## Physical design: input and output
- In: the netlist from synthesis (cells and connections, no positions yet)
- Out: the layout, saved as a GDSII file

## Words learned
Die shot · transistor · logic · cell · wire · power network · clock · design rules · RTL · register · synthesis · netlist · physical design · signoff · tapeout · GDSII · fab

## Revision questions
1. What is a transistor, in one line?
2. In the city analogy, what are cells, wires and the clock?
3. Write the 7 steps of the chip flow in order from memory.
4. What goes into physical design, and what comes out?
5. What does RTL stand for, and what does "transfer" refer to?
