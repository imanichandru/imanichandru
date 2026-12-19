[![Manikandan — RTL design, design verification and FPGA. Open my interactive portfolio.](assets/cover.svg)](https://imanichandru.github.io/)

I build memory controllers and bus interfaces in Verilog and SystemVerilog. I use simulation to find out what happens when clocks drift, data changes or memory returns the wrong word.

**[Explore the interactive portfolio ↗](https://imanichandru.github.io/)** &nbsp; · &nbsp; [27 simulation results](https://github.com/imanichandru/Projects/blob/main/RESULTS.md) &nbsp; · &nbsp; [Browse source code](https://github.com/imanichandru/Projects)

## Selected projects

<p>
<a href="https://imanichandru.github.io/#fpga/max10/09_ddr3_from_scratch/README.md"><img width="49%" src="assets/ddr3.svg" alt="DDR3 controller &amp; PHY — 64 read positions · 0 model violations"></a>
<a href="https://imanichandru.github.io/#dv/apb-uvm/README.md"><img width="49%" src="assets/apb.svg" alt="APB verification with UVM — 2 runs · 10 matches per run"></a>
<br>
<a href="https://imanichandru.github.io/#soc/agilex3/README.md"><img width="49%" src="assets/agilex.svg" alt="HPS to FPGA accelerator — 2,560 blocks · Python reference"></a>
<a href="https://imanichandru.github.io/#rtl/edo-dram/README.md"><img width="49%" src="assets/edo.svg" alt="EDO DRAM controller — 7 simulation stages · SPI readback"></a>
</p>

## Inspect a DDR3 memory fault

My [Avalon-MM tester](https://github.com/imanichandru/Projects/tree/main/fpga/max10/06_ddr3) checks 4,096 words under variable wait states. Expand a run below or [compare the bit patterns in the interactive demo](https://imanichandru.github.io/#demo).

<details>
<summary><strong>One corrupted word</strong> · Which bit changed?</summary>

The tester reported exactly one mismatch at word `0x123`. The XOR mask below shows the low 16 bits. Only bit 4 differs.

```text
Bit     15              0
XOR     0000000000010000
Mask    0x0010
```

</details>

<details>
<summary><strong>Stuck data line</strong> · Why did 2,049 comparisons fail?</summary>

The model held data bit 13 low. The first failing address was `0x000` and the first XOR mask was `0x2000`. Writes that expected a one on that line exposed the fault.

```text
Bit     15              0
XOR     0010000000000000
Mask    0x2000
```

</details>

<details>
<summary><strong>Address aliasing</strong> · Same error count, different cause</summary>

The model ignored address bit 9, so words `0x000` and `0x200` shared storage. This run also recorded 2,049 mismatches. Its first 64-bit XOR mask was `0x0000000A0000000A`, which distinguishes it from the stuck data line.

</details>

<details>
<summary><strong>Reproduce the tests</strong> · Icarus Verilog and Vivado XSim</summary>

From the [Projects](https://github.com/imanichandru/Projects) repository root, use Python 3.10+ with Icarus Verilog on PATH for the memory and FIFO benches. Run the second command from a Vivado command environment.

```sh
python tools/check.py ddr3-bist ddr3_from_scratch fifo
python tools/check_xsim.py apb adder edo
```

[Read the simulation scope and hardware limitations](https://github.com/imanichandru/Projects/blob/main/RESULTS.md)

</details>

## More work

[Asynchronous FIFO](https://imanichandru.github.io/#fpga/agilex3/async-fifo/README.md) · [SPI built-in self-test](https://imanichandru.github.io/#rtl/spi-bist/README.md) · [STM32 and Raspberry Pi](https://imanichandru.github.io/#embedded/stm32-spi/README.md) · [SystemVerilog constraints](https://github.com/imanichandru/Constraints)

**Tools** · SystemVerilog, UVM, SVA, Quartus Prime, Vivado XSim, Icarus Verilog, SDC, Tcl, C and Python
