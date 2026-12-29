# dmprobe

Architecture-neutral pre-console boot failure diagnosis and recovery for [labgrid](https://github.com/labgrid-project/labgrid). RISC-V backend first.

> **Status: early development.** Nothing here is functional yet. The sections below describe what is being built and how it will be verified. The status table is updated as work lands.

When firmware fails before the serial console starts, automated testing reports only that the board stopped responding. The board is reflashed and the processor state at the moment of failure is lost. dmprobe keeps that state and uses it.

## What it will do

1. **Diagnostic driver.** On boot timeout, halt the processor through the OpenOCD path labgrid already provides, then read hart ID, PC, mcause, mtval, mepc, mtvec and memory around the fault.
2. **Boot stage strategy.** Match the captured state against the symbols and addresses of the firmware actually flashed, so the report names the stage that failed (SPL, OpenSBI, U-Boot, kernel) instead of listing register values.
3. **Recovery strategy.** Restore a known-good image by the most reliable open method for each board, verify it, and continue testing without a person. SPI NOR access over the debug transport is a fallback where the hardware supports it.
4. **Board-specific labgrid integration** for VisionFive 2, Milk-V Mars and Milk-V Duo 256M, each recording its measured debug boundary.

## What it is not

Not another test framework. labgrid, LAVA and Boardswarm already handle orchestration. dmprobe adds a diagnosis and recovery layer to labgrid, and the goal is to upstream it into labgrid, OpenOCD and flashrom.

## The debug availability boundary

Every board has a point in boot after which an external debugger can't be used. The boot sequence runs BootROM, SPL, OpenSBI, U-Boot, Linux, and the debugger becomes usable somewhere along it. That point differs between boards, and often depends on the firmware being tested. Failures before it leave evidence. Failures after it leave almost none. dmprobe measures where the boundary sits on each supported board and publishes the results in `results/`.

## Architecture support

The core workflow (halt on timeout, capture, stage matching, report, recovery) is architecture-neutral. Everything architecture-specific lives in a backend: how to halt, which registers and memory to read, how to decode the exception state, and which symbols identify a boot stage. A conformance suite checks every backend. See [docs/architecture.md](docs/architecture.md).

| Backend | Planned validation |
|---|---|
| RISC-V | On hardware: VisionFive 2, Duo 256M, with Mars as the control case |
| AArch64 | Reference backend, on recorded captures. Not a claim of hardware-validated AArch64 support |

## Target boards

| Board | SoC | Role |
|---|---|---|
| StarFive VisionFive 2 | JH7110 | Baseline. JTAG is available through the 40-pin header once the board software configures the pins |
| Milk-V Mars | JH7110 | Control case. No accessible JTAG path has been found so far |
| Milk-V Duo 256M | SG2002 | Second vendor |

Megrez and Vega are stretch targets, bought only if the first three are done.

## Evaluation method

Firmware is broken deliberately at six known points: SPL entry, DRAM setup, OpenSBI handoff, U-Boot relocation, device tree loading and kernel entry. Every injected failure therefore has a known correct answer. For each board we measure:

- how often a diagnosis is produced
- how often it is correct
- how often the board recovers unattended
- how long recovery takes

Negative results are reported with the same evidence as positive ones.

## Status

| Milestone | Scope | Status |
|---|---|---|
| 1 | Test rig and measured debug boundary | planned |
| 2 | Architecture-neutral core, RISC-V backend, diagnosis | planned |
| 3 | Unattended recovery | planned |
| 4 | Upstream submission and publication | planned |

Details in [docs/roadmap.md](docs/roadmap.md).

## Planned layout

```
src/dmprobe/
  backend/        architecture backend interface and conformance suite
    riscv.py
    aarch64.py
  diagnose.py     diagnostic driver
  stage.py        boot stage matching against firmware symbols
  recover.py      recovery strategy
boards/           per-board OpenOCD configs and labgrid environment files
inject/           fault-injection harness
results/          raw logs and result tables
docs/             rig guide and per-milestone documentation
tests/            hardware-free tests using recorded captures
```

Directories are created as the work that needs them lands.

## Upstreaming

Everything here is intended to go upstream. Patches for labgrid, OpenOCD and flashrom will be tracked in `docs/upstream.md` once there are any.

## Authors

Shaurya Rane and Piyush Patle.

## Licence

To be decided before the first code release.
