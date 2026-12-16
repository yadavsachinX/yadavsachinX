![Sachin Yadav — Digital VLSI, RTL design and verification. Signed 4-bit multiplier waveform.](assets/datapath.png)

I’m Sachin, an Electrical Engineering student at **SGSITS, Indore**. I build arithmetic circuits and write tests that push them into awkward corners. One of my favorites is `−8 × −1`. Both operands fit in four signed bits. The answer needs five.

[**Explore SAMAC**](https://github.com/yadavsachinX/custom-) · [**Compare multiplier architectures**](https://github.com/yadavsachinX/Comparative-Study-of-Multipliers)

## How much error comes from the data?

[**SAMAC · Approximate computing**](https://github.com/yadavsachinX/custom-)

I’m exploring how approximation and adaptive error recovery interact in a multiply–accumulate datapath. At approximation setting 4, the mean absolute error was **53% lower** on the FIR workload than on uniform random inputs.

| Workload | Mean absolute error | Samples |
|:---|---:|---:|
| Uniform random | 1,863.93 | 250,000 |
| FIR filter | 874.46 | 250,000 |

That difference is why I look at the input distribution alongside the hardware. The two rows compare workloads at the same setting. Measuring the effect of recovery requires a separate comparison with the same inputs.

[Multiplier RTL](https://github.com/yadavsachinX/custom-/blob/main/approx_multi_8x8.v) · [Recovery logic](https://github.com/yadavsachinX/custom-/blob/main/error_recovery.v) · [Archived measurements](https://github.com/yadavsachinX/custom-/blob/main/samac_mult_sweep_results.json)

## Three ways to build a multiplier

[**Comparative Study of Multipliers**](https://github.com/yadavsachinX/Comparative-Study-of-Multipliers)

The same four bits, `1111`, mean 15 in my unsigned array and −1 in my signed Booth design. Feed that pattern to both inputs and the products are **225** and **1**. That’s a quick way to catch a signedness mistake in a testbench.

| Architecture | What happens to the partial products |
|:---|:---|
| Array | Each adder folds another shifted row into a running sum. |
| Compressor tree | Six full adders reduce the 4×4 bit matrix to two rows. |
| Radix-4 Booth | Overlapping three-bit windows select 0, ±A or ±2A to generate four rows for an 8×8 product. |

---

**RTL** · Verilog / SystemVerilog &nbsp;&nbsp; **Verification** · Python / cocotb &nbsp;&nbsp; **FPGA** · Spartan-7 / Vivado
