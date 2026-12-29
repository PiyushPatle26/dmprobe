# dmprobe

Architecture-neutral pre-console boot failure diagnosis and recovery for [labgrid](https://github.com/labgrid-project/labgrid). RISC-V backend first.

> **Status: early development.** Nothing here is functional yet. The sections below describe what is being built and how it will be verified. The status table is updated as work lands.

When firmware fails before the serial console starts, automated testing reports only that the board stopped responding. The board is reflashed and the processor state at the moment of failure is lost. dmprobe keeps that state and uses it.

## What it will do

1. **Diagnostic driver.** On boot timeout, halt the processor through the OpenOCD path labgrid already provides, then read hart ID, PC, mcause, mtval, mepc, mtvec and memory around the fault.
2. **Boot stage strategy.** Match the captured state against the symbols and addresses of the firmware actually flashed, so the report names the stage that failed (SPL, OpenSBI, U-Boot, kernel) instead of listing register values.
3. **Recovery strategy.** Restore a known-good image by the most reliable open method for each board, verify it, and continue testing without a person. SPI NOR access over the debug transport is a fallback where the hardware supports it.
4. **Board-specific labgrid integration** for four JTAG-capable boards across three architectures (VisionFive 2, SiFive HiFive Unmatched, TI SK-AM62B, BeagleBone Black), each recording its measured debug boundary.

## What it is not

Not another test framework. labgrid, LAVA and Boardswarm already handle orchestration. dmprobe adds a diagnosis and recovery layer to labgrid, and the goal is to upstream it into labgrid, OpenOCD and flashrom.

## The debug availability boundary

Every board has a point in boot after which an external debugger can't be used. The boot sequence runs BootROM, SPL, OpenSBI, U-Boot, Linux, and the debugger becomes usable somewhere along it. That point differs between boards, and often depends on the firmware being tested. Failures before it leave evidence. Failures after it leave almost none. dmprobe measures where the boundary sits on each supported board and publishes the results in `results/`.

## Architecture support

The core workflow (halt on timeout, capture, stage matching, report, recovery) is architecture-neutral. Everything architecture-specific lives in a backend: how to halt, which registers and memory to read, how to decode the exception state, and which symbols identify a boot stage. A conformance suite checks every backend. See [docs/architecture.md](docs/architecture.md).

| Backend | Planned validation |
|---|---|
| RISC-V | On hardware: VisionFive 2, HiFive Unmatched |
| AArch64 | On hardware: TI SK-AM62B, if debug access allows. Recorded captures otherwise |
| ARM32 | On hardware: BeagleBone Black, if debug access allows. Recorded captures otherwise |

Each backend's README states which validation method was actually used.

## Target boards

Only boards with a confirmed JTAG path are in scope.

| Board | SoC | Role |
|---|---|---|
| StarFive VisionFive 2 | JH7110 (RISC-V) | Baseline. JTAG is available through the 40-pin header once the board software configures the pins |
| SiFive HiFive Unmatched | FU740 (RISC-V) | Second vendor. Onboard USB JTAG, OpenOCD config available |
| TI SK-AM62B | AM625 (AArch64) | First non-RISC-V architecture. Onboard XDS110, TI documents OpenOCD use |
| BeagleBone Black | AM335x (ARM32) | Second non-RISC-V architecture. JTAG header must be soldered on. OpenOCD reliability to be confirmed |

Megrez and Vega are stretch targets, considered only if the first four are done and a JTAG path is confirmed for them.

## Extension: boards without JTAG

Outside the planned milestones, and pursued only if capacity allows: boards with no usable JTAG interface, such as the Milk-V Mars and Milk-V Duo 256M. A console-only backend builds the diagnosis from serial log markers and, where possible, from observing the SPI flash bus with a logic analyser, and the recovery strategy is reused unchanged. Comparing these results to the JTAG boards shows how much of an early boot failure can be diagnosed with no debugger. See [docs/roadmap.md](docs/roadmap.md) and [docs/jtag-paths.md](docs/jtag-paths.md).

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
| 2 | Architecture-neutral core, three backends, diagnosis | planned |
| 3 | Unattended recovery | planned |
| 4 | Upstream submission and publication | planned |

Details in [docs/roadmap.md](docs/roadmap.md).

## Planned layout

```
src/dmprobe/
  backend/        architecture backend interface and conformance suite
    riscv.py
    aarch64.py
    arm32.py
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
