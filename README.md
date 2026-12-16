# Sachin Yadav

**Digital VLSI · RTL Design & Verification · Spartan-7 FPGA**

I’m an Electrical Engineering undergrad at SGSITS, Indore. I like taking an arithmetic operation and tracing how it becomes gates, carry chains, and a datapath I can test.

```verilog
// Final stage of my signed 4×4 radix-4 Booth multiplier
assign result = pp0 + pp1;
```

Those two rows start as overlapping three-bit windows of the multiplier. The RTL decodes each window, selects a multiple of the multiplicand, and aligns it before the final addition.

## On the bench

### [Comparative Study of Multipliers ↗](https://github.com/yadavsachinX/Comparative-Study-of-Multipliers)

| Datapath | What I built |
| --- | --- |
| **Array** | Parameterized unsigned multiplier that adds shifted partial-product rows in sequence. |
| **Compressor tree** | A 4×4 datapath that reduces the partial products to two rows with six full adders. |
| **Radix-4 Booth** | Signed 4×4 and 8×8 datapaths that recode the multiplier into digits from −2 to +2. |

## What I’m working on

- **Verification** · Self-checking testbenches and signed corner cases like `−8 × −1` on a 4-bit Booth datapath.
- **Synthesis** · Comparing LUT use and path delay across multiplier implementations in Vivado.

**Workbench** · Verilog / SystemVerilog · Vivado · Spartan-7 · Python
