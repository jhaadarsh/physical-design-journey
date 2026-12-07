# Glossary

| Term | Meaning | Day |
|---|---|---|
| Die shot | Photo of the bare silicon inside a chip, packaging removed | 1 |
| Transistor | Tiny switch: on = 1, off = 0 | 1 |
| Logic | Switches wired together to make decisions | 1 |
| Cell | Small block of transistors that does one job (a "building") | 1 |
| Wire | Metal connection between cells, on stacked layers (a "road") | 1 |
| Power network | Grid that carries power (VDD) and ground (VSS) to every cell | 1 |
| Clock | Signal that keeps every cell in sync | 1 |
| Design rules | Factory's minimum widths and spacings for shapes | 1 |
| RTL | Register Transfer Level: code describing data moving between registers each clock tick | 1 |
| Register | Small storage made of flip-flops, holds a value until the next tick | 1 |
| Synthesis | Turns RTL into a netlist of real cells | 1 |
| Netlist | List of cells and how they connect | 1 |
| Physical design | Turning the netlist into a real layout: place, route, fix timing | 1 |
| Signoff | Final checks before tapeout | 1 |
| Tapeout | Sending the final layout to the factory | 1 |
| GDSII | The final layout file format | 1 |
| Fab | The factory that prints chips on silicon | 1 |
| Bit | One binary value, 0 or 1 | 2 |
| Binary | Number system with only 0 and 1 | 2 |
| Byte | 8 bits (256 values) | 2 |
| Logic gate | Small circuit: bits in, one bit out | 2 |
| NOT / AND / OR | Flip / both are 1 / at least one is 1 | 2 |
| NAND / NOR | AND / OR followed by NOT | 2 |
| XOR | 1 if the inputs differ | 2 |
| Truth table | Table of every input combination and its output | 2 |
| Universal gate | A gate (NAND) that can build any logic alone | 2 |
| Half adder | XOR for sum, AND for carry: adds two bits | 2 |
| Combinational logic | Output depends only on current inputs, no memory | 2 |
