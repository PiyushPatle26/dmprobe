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
backend (riscv, aarch64, ...)
   |
   v
OpenOCD (via labgrid's existing path)
```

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

Examples of what differs between architectures: RISC-V exposes `mcause`, `mepc`, `mtval` and `mtvec` and has harts. AArch64 exposes `ESR_ELx`, `ELR_ELx` and `FAR_ELx` and has exception levels. The interface is designed against both so that it is not shaped by RISC-V assumptions.

## Rules we hold ourselves to

- The core contains no architecture-specific code. A CI check fails if the core imports or references a backend module directly.
- Every backend passes the same conformance suite.
- Adding a backend must not require a change to the core. If it does, the interface is wrong and we fix it, and note the change here.

## What is validated

RISC-V is validated on real hardware. The AArch64 backend is a reference implementation validated on recorded captures. It shows that the interface holds a second architecture, and it is not a claim of hardware-validated AArch64 support.

## Open questions

- How a backend declares the boundary of its own debug availability, so the core can report "outside the debug boundary" instead of reporting a failed capture.
- Whether symbol matching belongs in the core or in the backend, given that firmware layouts differ by architecture.
