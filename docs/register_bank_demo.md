# AXI4-Lite control-bank milestone

The simulated device control bank stores enable=1, period=250 and sample_shadow=42 through testbench AXI master accesses. These are software-visible shadow values, not a running sensor, CPU or firmware implementation.

## Supported contract

- Tested DATA_WIDTH=32, ADDR_WIDTH=5; four reset-zero read/write words at byte addresses0/4/8/12.
- All 16 WSTRB masks are supported, including zero (no change). Upper aliases and unaligned accesses return SLVERR; invalid writes have no side effects, invalid reads return zero.
- AW and W may arrive in either order; this slave accepts them together once both are valid. B/R responses remain stable until consumed.
- Read and write may overlap. Different-address concurrency is checked. For this register-bank implementation only, simultaneous accepted AW/W/AR to the same word returns the pre-write snapshot on R; a later read sees the byte-masked update. This read-first collision behavior is an IP contract, not a universal AXI rule. Twelve cases cover four words and WSTRB 0/5/f with stalled B/R responses; multiple outstanding traffic, fairness and throughput remain unverified.

## Reproduce

`python -B scripts/run_portable.py --output <owned-run-directory>` uses installed Icarus. `--iverilog`/`--vvp` select existing executables. No installation or persistent PATH changes. Every normal run includes a deliberate observed-data corruption that must fail at the data checker, not a compiler/timeout failure. `--fault` deliberately fails the main command with exit1 and JSON FAIL; choose another output directory.

`tb/register_bank_tb.sv` independently models byte writes, checks all masks on all four words, error/no-side-effect behavior, AW-first/W-first, B/R stalls, request/response counts, 32 deterministic random pairs, different-address concurrency, same-cycle same-address read-first collisions and reset. Collision stimulus checks that all three request channels actually accept together, preserves the old expected value while R stalls, then checks byte-masked post-write readback. Native evidence: `sim_results/portable_regression.txt`; each raw result records the exact executed source hashes.

## RED to GREEN

1. Write to0x10 returned SLVERR but still changed register0 because the write-enable ignored decode validity. A subsequent legal read failed against the independent model.
2. Address0x02 was silently treated as register0 and returned OKAY. The focused alignment case failed at the response check.

RTL now validates the entire address for both directions, prevents invalid writes, clears invalid read data and initializes the saved write address at reset. The historical run passed167 writes/109 reads; the 2026-10-04 Ubuntu VMware Icarus12 successor adds collision tests without changing RTL:191 writes,133 reads,1,201 checks, four expected SLVERR and12 collisions. The data negative control compiles successfully and fails its intended checker. This is not a coverage percentage, UVM execution or SVA proof.

Open items: UVM/SVA execution, more reset phases and sustained or multiple-outstanding traffic.
