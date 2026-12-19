![Manikandan | RTL Design, Design Verification and FPGA](assets/waveform.svg)

I build digital systems in Verilog and SystemVerilog and test how they behave across clock domains, memory interfaces and software-controlled buses.

[Explore my projects](https://github.com/imanichandru/Projects) · [Simulation results](https://github.com/imanichandru/Projects/blob/main/RESULTS.md) · [SystemVerilog constraints](https://github.com/imanichandru/Constraints)

## Selected engineering work

| Project | What I tested |
|---|---|
| [DDR3 controller and PHY](https://github.com/imanichandru/Projects/tree/main/fpga/max10/09_ddr3_from_scratch) | A 64-position calibration sweep followed by a memory test. The behavioral model recorded 104 refreshes and zero protocol violations. |
| [APB verification with UVM](https://github.com/imanichandru/Projects/tree/main/dv/apb-uvm) | Random and incrementing transactions through an 8-bit peripheral, with monitors, a scoreboard and assertions. |
| [Agilex 3 SoC accelerator](https://github.com/imanichandru/Projects/tree/main/soc/agilex3) | AXI4-Lite register access, asynchronous FIFOs and AES-CBC output compared against a Python reference. |
| [SPI to EDO DRAM](https://github.com/imanichandru/Projects/tree/main/rtl/edo-dram) | Seven simulation stages from memory initialization to SPI readback through the top-level pins. |

## A fault I can reproduce

In my [DDR3 BIST simulation](https://github.com/imanichandru/Projects/tree/main/fpga/max10/06_ddr3), corrupting one bit at word `0x123` produced exactly one mismatch. The tester recorded the address and an XOR mask of `0x10`, identifying bit 4. Separate runs exercised a stuck data line and address aliasing.

## Tools and platforms

- **RTL and verification** · Verilog, SystemVerilog, UVM, SVA, Icarus Verilog, Vivado XSim
- **FPGA** · MAX 10, Agilex 3, Quartus Prime, SDC, Tcl
- **Embedded** · STM32, ESP32, Raspberry Pi, C and Python
