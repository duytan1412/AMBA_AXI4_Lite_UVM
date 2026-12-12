# AMBA AXI4-Lite Slave Register Bank — RTL and Verification

An AXI4-Lite slave with four memory-mapped registers in SystemVerilog, with two verification environments:

- a **self-checking testbench that runs on open-source Icarus Verilog** with one command, including a fault-injection run that proves the data checker can fail — run on 2026-12-12, results below;
- a **UVM environment** (agent, scoreboard, coverage collector, protocol interface) written for a commercial simulator — source only, **not yet run** (see status below).

Target audience: reviewers of a junior Design Verification / digital design profile.

## Design under test

[`rtl/axi4_lite_slave.sv`](rtl/axi4_lite_slave.sv) — 32-bit data, 5-bit address.

| Property | Behaviour |
|---|---|
| Registers | Four read/write words at `0x00`, `0x04`, `0x08`, `0x0C`, reset to zero |
| Byte strobes | All 16 `WSTRB` masks, including zero (no change) |
| Write acceptance | `AW` and `W` may arrive in either order; both are accepted together once both are valid |
| Error response | Unaligned or out-of-range address returns `SLVERR`; an invalid write has no side effect, an invalid read returns zero |
| Responses | `B` and `R` stay valid and stable until the master accepts them |
| Same-cycle read/write of one register | The read returns the value before the write (a property of this IP, not an AXI rule) |

## Quick start

Requirements: Python 3 and [Icarus Verilog](https://github.com/steveicarus/iverilog) (`iverilog`, `vvp`) on `PATH`.

```bash
python scripts/run_portable.py --output out
```

If Icarus is not on `PATH`, pass `--iverilog <path>` and `--vvp <path>`. The runner installs nothing and writes only to the chosen output directory (`out/` is git-ignored). It exits non-zero on any compile error, simulation error, timeout or missing pass marker.

## What the regression checks

[`tb/register_bank_tb.sv`](tb/register_bank_tb.sv) keeps its own byte-level model of the registers and compares every read against it, including the zero data returned for invalid addresses.

| Area | Checks |
|---|---|
| Data integrity | Every `WSTRB` mask on every register, 32 deterministic random write/read pairs |
| Address decode | Out-of-range and unaligned accesses return `SLVERR` and leave the registers unchanged |
| Channel ordering | `AW` before `W`, `W` before `AW`, stalled `B` and `R` responses |
| Concurrency | Simultaneous read and write on different registers, and on the same register |
| Bookkeeping | Request and response counts match; reset returns all registers to zero |

The runner then reuses the same build with `+FAULT`, which corrupts the read value seen by the checker. That run must stop at the `register data` checker.

## Results

Run on 2026-12-12, Icarus Verilog 13.0 (Windows build). Full log with tool versions and source hashes: [`sim_results/portable_regression.txt`](sim_results/portable_regression.txt).

| Metric | Value |
|---|---|
| Writes / reads | 191 / 133 |
| Checks passed | 1,201 |
| Expected `SLVERR` responses | 4 |
| `AW`-first / `W`-first writes | 39 / 33 |
| Stalled `B` / `R` cycles | 395 / 343 |
| Same-register read/write collisions | 12 |
| Fault-injection runs detected | 1 of 1 |

### Bugs this testbench found

1. A write to `0x10` returned `SLVERR` but still changed register 0, because the write enable ignored the address decode.
2. Address `0x02` was treated as register 0 and returned `OKAY`.

Both were fixed by validating the whole address for reads and writes. Details: [`docs/register_bank_demo.md`](docs/register_bank_demo.md).

## UVM environment

| Component | File |
|---|---|
| Interface: active immediate assertions (`AWADDR`, `WDATA`, `ARADDR`, `BRESP`, `RDATA` stable while waiting for `READY`; `VALID` signals low in reset); 5 concurrent SVA properties for `VALID` held until `READY`, currently commented out | [`tb/if/axi4_lite_if.sv`](tb/if/axi4_lite_if.sv) |
| Transaction | [`tb/uvm/axi4_lite_transaction.sv`](tb/uvm/axi4_lite_transaction.sv) |
| Driver, monitor, agent | [`tb/uvm/axi4_lite_driver.sv`](tb/uvm/axi4_lite_driver.sv), [`tb/uvm/axi4_lite_monitor.sv`](tb/uvm/axi4_lite_monitor.sv), [`tb/uvm/axi4_lite_agent.sv`](tb/uvm/axi4_lite_agent.sv) |
| Scoreboard | [`tb/uvm/axi4_lite_scoreboard.sv`](tb/uvm/axi4_lite_scoreboard.sv) |
| Coverage collector (`cg_axi4_lite`: address, strobe, operation, response) | [`tb/uvm/axi4_lite_coverage.sv`](tb/uvm/axi4_lite_coverage.sv) |
| Sequences and tests: `base_test`, `axi_error_test`, `axi_burst_like_test`. Known gap: `axi_error_test` targets `0x100`, which the 5-bit address bus truncates to the valid `0x00`, and the scoreboard does not check `resp`, so this test does not yet verify `SLVERR` | [`tb/uvm/axi4_lite_test_lib.sv`](tb/uvm/axi4_lite_test_lib.sv) |

Command templates for a simulator with UVM 1.2 support (never executed). `tb/uvm/tb_top.sv` `include`s the RTL, the interface and the UVM classes, so only the top file is compiled:

```bash
# VCS
vcs -full64 -sverilog -ntb_opts uvm-1.2 +incdir+tb/uvm +incdir+tb/if tb/uvm/tb_top.sv -l sim_results/compile.log
./simv +UVM_TESTNAME=base_test -l sim_results/base_test.log

# Xcelium
xrun -sv -uvm +incdir+tb/uvm +incdir+tb/if tb/uvm/tb_top.sv +UVM_TESTNAME=axi_error_test -l sim_results/axi_error_test.log
```

**Status: the UVM tests have not been run for this revision** — no commercial simulator was available, so this repository contains no UVM log and makes no coverage claim. The verification plan is in [`docs/vplan.md`](docs/vplan.md).

## Repository layout

```text
rtl/axi4_lite_slave.sv      DUT
tb/register_bank_tb.sv      Self-checking testbench (Icarus)
tb/if/axi4_lite_if.sv       Interface and protocol assertions
tb/uvm/                     UVM environment (VCS / Xcelium / Questa)
tb/axi4_lite_simple_tb.sv   Early smoke testbench (see Limitations)
scripts/run_portable.py     One-command regression with fault injection
scripts/run_regression.ps1  UVM command template
scripts/check_claims.py     Blocks unsupported wording in the docs
sim_results/                Log of the latest portable regression
docs/                       Verification plan, design notes, SVA examples
```

Further reading: [valid/ready SVA examples](docs/valid_ready_sva_examples.md), [how to tell a checker bug from a DUT bug](docs/checker_vs_dut_bug_note.md).

## Limitations

- The portable regression is directed and deterministic; it produces no coverage numbers.
- The 5 concurrent SVA properties are commented out in the interface; the covergroup exists as source only until the UVM flow is run.
- One outstanding transaction per direction; no throughput or fairness checks. Only the default parameters are tested.
- `make sim` builds the early smoke testbench together with the interface, whose immediate assertions use `$stable`; Icarus Verilog 13.0 compiles this but refuses to run it. Use `scripts/run_portable.py` instead. `make lint` works.
- CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) only lints the RTL and interface with Icarus.

## Author and license

Bi Duy Tan — [github.com/duytan1412](https://github.com/duytan1412). Released under the [MIT License](LICENSE).
