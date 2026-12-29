# Architecture

This is the intended design. It will change as the first implementation teaches us what is wrong with it. Changes are recorded here.

## Principle

The workflow is architecture-neutral. Architecture knowledge lives only in backends.

```
labgrid target
   |
   |  boot timeout
   v
core: halt -> capture -> match stage -> report -> recover -> verify
   |
   | backend interface
   v
backend (riscv, aarch64, arm32, ...)
   |
   v
OpenOCD (via labgrid's existing path)
```

## How it fits into labgrid

Based on labgrid commit `9ea444bf`:

- `OpenOCDDriver` starts a new `openocd` process for every call, with gdb, telnet and tcl ports disabled, and discards the output. Capture is therefore a single-shot invocation: `init`, halt, read registers and memory, print machine-parsable lines, `shutdown`. A halted core's state is static, so nothing is lost by not keeping a session. The first upstream patch makes `execute()` return the output.
- The diagnostic is a driver exposing a diagnosis protocol. Names are provisional.
- Recovery is a `GraphStrategy` (off, diagnosing, recovering, verifying, shell, with failure edges), reusing `FlashromDriver`, `OpenOCDDriver`, `USBSDMuxDriver` and the HID relay driver.
- `USBDebugger` already matches FT2232H adapters, so the resource layer needs no change.

## Data model

- `CpuState`: architecture, core id, `pc`, `sp`, general registers, a dictionary of architecture-specific system registers, and memory windows.
- `ExceptionInfo`: numeric cause, cause name, faulting address, interrupt flag.
- `Diagnosis`: stage, symbol, offset, confidence, evidence list, core id.

## Stage matching

A per-board `stages.yaml` lists each stage's firmware ELF, link address and relocation rule. The matcher resolves the program counter to a stage and function using ELF program headers and symbol sizes. For U-Boot after relocation it reads `gd` through the backend's register, finds `offsetof(gd_t, reloc_off)` from DWARF, reads `reloc_off` from target memory and subtracts it. If that is not possible it says so and lowers confidence instead of guessing. When the board is outside the debug boundary, the last serial-log marker is used, and such diagnoses are reported separately from hardware captures.

## What the core does

- Detects boot timeout and asks the backend to halt the target.
- Asks the backend for a state capture, then stores it as an artifact.
- Matches the captured location against the firmware actually flashed, using symbols and address ranges, to name the failed boot stage.
- Produces a report.
- Runs the recovery strategy, verifies the board, and returns control to the test.

## What a backend supplies

- How to halt and resume the processor, including selecting a core or hart.
- Which registers and which memory to capture.
- How to decode the exception state into a cause and a faulting address.
- Which symbols and address ranges identify each boot stage for that architecture and firmware.
- Any architecture-specific OpenOCD commands.

Examples of what differs between architectures: RISC-V exposes `mcause`, `mepc`, `mtval` and `mtvec` and has harts. AArch64 exposes `ESR_ELx`, `ELR_ELx` and `FAR_ELx` and has exception levels. ARM32 has processor modes, banked registers, `DFSR`/`DFAR`/`IFSR` and an exception vector table. The interface is designed against all three so that it is not shaped by RISC-V assumptions.

## Rules we hold ourselves to

- The core contains no architecture-specific code. A CI check fails if the core imports or references a backend module directly.
- Every backend passes the same conformance suite.
- Adding a backend must not require a change to the core. If it does, the interface is wrong and we fix it, and note the change here.

## What is validated

RISC-V (VisionFive 2, HiFive Unmatched), AArch64 (SK-AM62B) and ARM32 (BeagleBone Black) are validated on hardware where debug access allows. A backend whose board turns out not to be debuggable is validated on recorded captures instead, and its README says so.

## Boards without JTAG

A console-only backend implements the same interface but captures nothing and declares its debug boundary as none. The core then marks the diagnosis as log-inferred, built from serial markers and, where available, SPI bus observation, and runs the same recovery strategy. This keeps the layering rule intact: the core does not know whether a backend can halt a processor.

## Open questions

- How a backend declares the boundary of its own debug availability, so the core can report "outside the debug boundary" instead of reporting a failed capture.
- Whether symbol matching belongs in the core or in the backend, given that firmware layouts differ by architecture.
