# AMBA APB4 Design and UVM Verification

A parameterizable 32-bit AMBA APB4 master/slave design written in Verilog, verified with a
constrained-random UVM testbench. The project implements the APB4 signal set — including
write strobes (PSTRB), protection-type support (PPROT), and a PREADY-based wait-state
mechanism — and targets the Digilent Basys3 FPGA board for synthesis.

## Table of Contents
1. [Overview](#overview)
2. [Block Diagram](#block-diagram)
3. [Design Description](#design-description)
4. [Verification Environment](#verification-environment)
5. [Repository Structure](#repository-structure)
6. [Tools](#tools)
7. [How to Simulate](#how-to-simulate)
8. [Documentation](#documentation)

---

## Overview

This repository contains:

- **RTL design** — an APB master interface and an APB slave interface, integrated by a
  wrapper module, connected through a SystemVerilog interface (`apb_int`).
- **UVM testbench** — a full verification environment (agent, driver, monitor, scoreboard,
  functional coverage, sequences) driven by constrained-random stimulus.
- **Simulation scripts** — a ModelSim/Questa `.do` script that compiles, elaborates, and
  runs the test with coverage enabled.
- **FPGA constraints** — a Xilinx Vivado XDC file for the Digilent Basys3 board.

### Key Features

- Full APB4 signal set: `PADDR`, `PWDATA`, `PRDATA`, `PSTRB`, `PPROT`, `PSEL0/PSEL1`,
  `PENABLE`, `PWRITE`, `PREADY`.
- Three-state FSM in the master: `IDLE` → `SETUP` → `ACCESS`, per the APB protocol.
- Byte/half-word/word write strobe generation (`PSTRB`) based on transfer size and
  address alignment.
- Two peripheral select lines (`PSEL0`, `PSEL1`) decoded from the transaction address.
- Wait states via `PREADY`: the slave deasserts `valid` to stall the transfer.
- A reference model in the scoreboard that independently mirrors the APB FSM and checks
  every APB signal each cycle.

---

## Block Diagram

The DUT wrapper (`apb_top_design`) connects the master and slave through the `apb_int`
SystemVerilog interface. The UVM testbench drives and samples the same interface.

```mermaid
block-beta
  columns 3

  block:tb:3
    columns 3
    SEQ["apb_main_sequence / apb_rst_sequence"] SQ["apb_sequencer"] DRV["apb_driver"]
  end
  block:envrow:3
    columns 3
    MON["apb_monitor"] SB["apb_scoreboard"] COV["apb_coverage"]
  end

  VIF["apb_int (virtual interface)"]:3

  block:dut:3
    columns 2
    M["apb_master_interface"] S["apb_slave_interface"]
  end

  SEQ --> SQ --> DRV
  DRV --> VIF
  VIF --> M
  M --> S
  S --> M
  VIF --> MON
  MON --> SB
  MON --> COV
```

TLM connectivity: the monitor broadcasts transactions on an analysis port; the agent
re-broadcasts them, and the environment connects that port to both the scoreboard
(`sb_exp`) and the functional coverage collector (`cov_exp`).

---

## Design Description

All design files live in [`rtl/`](rtl/). Address and data buses are 32 bits wide;
`PSTRB` is 4 bits.

### `apb_master_interface` (`rtl/apb_master_interface.v`)

The APB master (active manager) implemented as a two-always-block FSM:

- **States:** `IDLE` (2'b00), `SETUP` (2'b01), `ACCESS` (2'b10).
- **Transaction start:** the external `process` control input mimics a simple
  load/store encoding — `7'b0000011` requests a read, `7'b0100011` requests a write.
- **SETUP phase:** registers `PADDR`, `PWDATA`, `PPROT`, and asserts exactly one of
  `PSEL0`/`PSEL1` by address decode: address `4000` selects slave 0, address `4001`
  selects slave 1; any other address selects neither.
- **ACCESS phase:** asserts `PENABLE` and holds until `PREADY` is sampled high.
- **Write strobes:** for writes, `PSTRB` is generated from `data_size`
  (`2'b00` = byte, `2'b01` = half-word, `2'b10` = word), shifted to match the
  `PADDR[1:0]` byte lane.
- **Read capture:** `PRDATA` is registered into `read_data` when `PREADY` is high on a read.

### `apb_slave_interface` (`rtl/apb_slave_interface.v`)

The APB slave (peripheral):

- **PREADY generation:** `assign PREADY = PENABLE && valid && PRESETn && (PSEL0 || PSEL1);`
  the `valid` input models a peripheral that is not always ready, so the master
  stretches the ACCESS phase (wait states) while `valid` is low.
- **Write path:** on a write with `PREADY` high, write data is captured masked with
  `PSTRB` (byte-enables honored per lane).
- **Read path:** `PRDATA` is driven combinationally from the `read_data` input while `PREADY` is high.

### `apb_top_design` (`rtl/apb_top_design.sv`)

A wrapper that instantiates the master and slave and wires all APB signals between
them through the `apb_int` interface.

### `apb_int` (`rtl/apb_int.sv`)

SystemVerilog interface carrying the APB bus plus the internal stimulus/observation
signals (`address`, `process`, `data_size`, `valid`, `rst_n`, `master_in`, `slave_in`,
etc.). It is shared by the design wrapper and the testbench, which is why it lives in
`rtl/` and is compiled before the testbench files.

---

## Verification Environment

All testbench files live in [`tb/`](tb/). The entry point is `tb/apb_top.sv`, which
generates the clock (40 time units period), instantiates `apb_int` and
`apb_top_design`, publishes the virtual interface through `uvm_config_db`, and calls
`run_test("apb_test")`.

| Component | File | Role |
|---|---|---|
| `apb_test` | `tb/apb_test.sv` | Top-level test; runs the reset sequence followed by the main sequence; passes the config object down to the agent |
| `apb_env` | `tb/apb_env.sv` | Contains the agent, scoreboard, and coverage collector; wires the analysis port to both |
| `apb_agent` | `tb/apb_agent.sv` | Active agent: sequencer + driver + monitor, plus a config object carrying the virtual interface |
| `apb_driver` | `tb/apb_driver.sv` | Drives randomized stimulus fields onto the interface, one item per clock (negedge) |
| `apb_monitor` | `tb/apb_monitor.sv` | Samples every interface signal at each negedge and broadcasts a transaction on its analysis port |
| `apb_scoreboard` | `tb/apb_scoreboard.sv` | Self-checking golden reference: mirrors the APB FSM and predicts all 12 APB/output signals, comparing them every cycle; reports mismatches with `uvm_error` and tracks match/mismatch counters |
| `apb_coverage` | `tb/apb_coverage.sv` | Functional covergroup: `valid`, `rst_n`, address (4000 / 4001 / others), operation (load / store / others), transfer size (byte / half-word / word), plus crosses of `valid`×`rst_n` and address×operation |
| `apb_sequence_item` | `tb/apb_sequence_item.sv` | Transaction object with constrained-random fields: `rst_n` and `valid` asserted ~90% of the time, address split ~45% slave-0 / ~45% slave-1 / ~10% other, operation split ~45% load / ~45% store / ~10% other, size evenly split byte/half-word/word |
| `apb_rst_sequence` | `tb/apb_rst_sequence.sv` | Drives one item with `rst_n = 0` to exercise reset behavior |
| `apb_main_sequence` | `tb/apb_main_sequence.sv` | Long constrained-random loop creating and randomizing sequence items |
| `apb_config_obj` | `tb/apb_config_obj.sv` | `uvm_object` holding the virtual interface handle, passed from test to agent via `uvm_config_db` |
| `apb_sequencer` | `tb/apb_sequencer.sv` | `uvm_sequencer` between sequences and driver |

Coverage is collected both as class-based functional covergroups and as tool code
coverage: `do.do` compiles with `+cover -covercells` and simulates with `-cover`,
saving a merged database to `apb_top.ucdb` at the end of the run.

---

## Repository Structure

```
APB4/
├── rtl/                        # Design under test
│   ├── apb_top_design.sv       # Master + slave wrapper
│   ├── apb_master_interface.v  # APB master FSM
│   ├── apb_slave_interface.v   # APB slave with PREADY wait states
│   └── apb_int.sv              # SV interface shared by design and TB
├── tb/                         # UVM verification environment
│   ├── apb_top.sv              # TB top: clock, DUT instantiation, run_test
│   ├── apb_test.sv             # UVM test
│   ├── apb_env.sv              # UVM environment
│   ├── apb_agent.sv            # UVM agent
│   ├── apb_driver.sv           # Driver
│   ├── apb_monitor.sv          # Monitor
│   ├── apb_scoreboard.sv       # Scoreboard / golden reference
│   ├── apb_coverage.sv         # Functional coverage
│   ├── apb_sequence_item.sv    # Transaction + constraints
│   ├── apb_sequencer.sv        # Sequencer
│   ├── apb_rst_sequence.sv     # Reset sequence
│   ├── apb_main_sequence.sv    # Main random sequence
│   └── apb_config_obj.sv       # Config object (virtual interface)
├── sim/
│   └── do.do                   # ModelSim/Questa simulation script
├── constraints/
│   └── Constraints_basys3.xdc  # Vivado pin/timing constraints (Basys3)
├── docs/
│   └── AMBA_APB.pdf            # AMBA APB protocol reference document
└── README.md
```

---

## Tools

- **Simulation:** Siemens ModelSim / Questa Sim (using the UVM 1.x library shipped with the simulator).
- **Synthesis / FPGA:** Xilinx Vivado, targeting the Digilent Basys3 Artix-7 board
  (`constraints/Constraints_basys3.xdc`).
- **Language:** SystemVerilog (IEEE 1800) with the Universal Verification Methodology (UVM, IEEE 1800.2).

---

## How to Simulate

1. Open ModelSim/Questa.
2. From the simulator prompt, change into the `sim/` directory of this repository:
   ```tcl
   cd <repo path>/sim
   do do.do
   ```
   (or launch `vsim -do do.do` from a shell in `sim/`).

The script (`sim/do.do`):

1. `vlib work` — creates the work library.
2. `vlog ../rtl/*.v ../rtl/*.sv ../tb/*.sv +cover -covercells` — compiles the RTL and
   UVM testbench with coverage instrumentation.
3. `vsim -voptargs=+acc work.apb_top -classdebug -uvmcontrol=all -cover` — elaborates
   the `apb_top` top module with UVM debugging enabled.
4. Adds all `apb_int` interface signals to the wave window.
5. Saves coverage to `apb_top.ucdb` on exit and runs the simulation to completion
   (`run -all`).

The scoreboard prints a match/mismatch count per checked sample and raises a
`UVM_ERROR` on any mismatch. Coverage results can be inspected from the `.ucdb` with
`vsim -viewcov apb_top.ucdb`.

---

## Documentation

`docs/AMBA_APB.pdf` is the AMBA APB protocol reference used when implementing the
master and slave (signal definitions, setup/access phase timing, write strobes, and
protection-type support).
