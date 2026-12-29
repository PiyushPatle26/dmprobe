# Roadmap

Four months, two people, part time. Every milestone is tagged in this repository (`m1` to `m4`) and has a step-by-step document in `docs/` that a reviewer with the same hardware can follow to verify it. Raw logs and result tables are committed under `results/`, not only summarised. Where a result is negative, for example a board that cannot be debugged at a given stage, it is documented with the same evidence.

## Starting point in labgrid

- `OpenOCDDriver` runs a fresh `openocd` process per call with the gdb, telnet and tcl ports disabled, and discards the output. It only offers `load()` and `execute()`.
- `FlashromDriver` binds to a `Flashrom(programmer=...)` resource, which can carry an `ft2232_spi` programmer.
- `GraphStrategy` supports declarative state graphs with failure edges. `UBootStrategy` is a linear chain.

So capture is designed as a single-shot OpenOCD invocation, the first patch makes `execute()` return its output, and recovery is a `GraphStrategy`.

## Milestone 1: Rig, labgrid baseline and measured debug boundary

- Confirm the JTAG path of every candidate board from schematics or reference manuals before it is bought. Boards without a confirmed path are dropped.
- FT2232H rig: JTAG on channel A, SPI on channel B, level translation, relay power, TRSTN pull-up where needed. Compare against a reference probe.
- labgrid environment per board (exporter, `USBDebugger`, `Flashrom`, serial, relay).
- Debug-access matrix: park each board at each boot stage, then record `chain`, `examine`, `halt`, `dram` for each. The boundary has a lower and an upper edge.
- First patch to labgrid: `OpenOCDDriver.execute()` returns output.
- Decision record: single-shot capture against a persistent tcl-port session.

## Milestone 2: Architecture-neutral core, three backends, stage identification

- `CpuState`, `ExceptionInfo`, `Diagnosis` data model and `Backend` interface.
- RISC-V, AArch64 and ARM32 backends with a shared conformance suite built from recorded OpenOCD transcripts, and a CI check that the core never imports a backend.
- Stage matcher using ELF symbols and DWARF, including U-Boot relocation via `gd->reloc_off`.
- Serial-log evidence fusion for failures outside the debug boundary, reported separately.
- Fault-injection harness: `park` and `trap` faults at six boot points, with known ground truth.
- Evaluation with control runs to measure false triggers.

## Milestone 3: Unattended recovery

- Per-board recovery path inventory: SPI NOR via flashrom, SD via USB-SD-Mux, BootROM serial where supported, OpenOCD load.
- `RecoveryStrategy` as a `GraphStrategy`, with bounded retries that escalate between paths.
- Three-layer verification: flash read-back hash, boot to shell, firmware version check.
- Recovery rate and time breakdown per board and fault point.
- labgrid patch series, and OpenOCD and flashrom fixes, prepared and build-tested.

## Milestone 4: Upstream submission and publication

- Submit to labgrid, OpenOCD and flashrom as applicable, and iterate on review. Review rounds are recorded in `docs/upstream.md`.
- Cross-board results report, including limits and which results used recorded captures.
- One-command reproduction of the evaluation and of all hardware-free tests.
- Stretch boards only if capacity remains.

## Extension: boards without a usable JTAG interface

Not part of the four milestones and not promised. Pursued after Milestone 3 if capacity allows. Boards: Milk-V Mars and Milk-V Duo 256M.

- Console-only backend that declares no debug boundary, so the core builds the diagnosis from other evidence and reuses the recovery strategy unchanged.
- Log-marker stage map per board.
- SPI bus observation with a logic analyser (sigrok, already wrapped by labgrid) to see the last flash offset read.
- Research on software-enabled JTAG through the pinmux, written up whatever the result.
- The same fault-injection harness, with results reported separately and the limits stated: without JTAG a `trap` fault cannot be told from a `park` fault.

Merge into upstream depends on maintainers' timelines. Submitted patches and review state are listed in `docs/upstream.md`.
