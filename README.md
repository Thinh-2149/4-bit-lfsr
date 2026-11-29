# 4-Bit Maximal-Length LFSR in SystemVerilog

[Open the interactive lab](https://thinh-2149.github.io/systemverilog-lfsr-4bit/)

Reset seeds the register to 1. load takes precedence over enable. Seed zero is allowed and stays at zero; nonzero seeds traverse the same 15-state cycle.

## Reproduce

Run from this project directory. Fixtures contain 273 input and expected-output cases.

```sh
iverilog -g2012 -s test -o simulation rtl.sv test.sv
vvp simulation
yosys -p 'read_verilog -sv rtl.sv; synth -top circuit; check -assert; stat'
```

The testbench produces trace.vcd and trace.tsv. Run the simulator first, then run `node build.cjs` and open `dist/index.html` to view the lab with its recorded RTL samples. Opening `lab.html` directly enables the browser model for local use.
