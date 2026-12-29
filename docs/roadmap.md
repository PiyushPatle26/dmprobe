# Roadmap

Four months, two people, part time. Every milestone is tagged in this repository (`m1` to `m4`) and has a step-by-step document in `docs/` that a reviewer with the same hardware can follow to verify it. Raw logs and result tables are committed, not only summarised. Where a result is negative, for example a board that cannot be debugged at a given stage, it is documented with the same evidence.

## Milestone 1: Test rig and measured debug boundary

- Check the Milk-V Mars schematic for any accessible JTAG path.
- Build the rig: three boards, three FT2232H-class adapters, one reference probe, level translators, SOIC-8 clips, relay power switching, logic analyser.
- Bring up halt-and-capture on VisionFive 2 through labgrid.
- Measure where OpenOCD can still attach and halt on each board: BootROM, SPL, OpenSBI, U-Boot, Linux.

Deliverables: rig guide with parts list, debug boundary table with raw logs for the three boards, Mars schematic findings, and a comparison of the low-cost adapter against the reference probe.

## Milestone 2: Architecture-neutral core, RISC-V backend, diagnosis

- Define the backend interface against RISC-V and AArch64 together.
- Backend conformance test suite.
- RISC-V backend: halt through labgrid's OpenOCD path and capture state.
- AArch64 reference backend, validated on recorded captures.
- Boot stage matching against the flashed firmware's symbols.
- Fault-injection harness for the six fault points.

Deliverables: the core, both backends, a "write a new backend" guide, and a results table per fault point and board for diagnoses produced and diagnoses correct. A CI check fails if the core references a backend directly.

## Milestone 3: Unattended recovery

- Recovery strategy per board, with a verification step. A recovered board must pass a boot check, not just be reflashed.
- Recovery rate and recovery time per board and fault point.
- OpenOCD and flashrom patches prepared.
- End-to-end run: inject fault, detect timeout, diagnose, recover, continue the test.

## Milestone 4: Upstream submission and publication

- Submit to labgrid, OpenOCD and flashrom as applicable, and iterate on review.
- Publish the cross-board results: where the debug boundary sits and how much of an early boot failure can be diagnosed on each side of it.
- Final documentation and a reproducible hardware setup with its cost.
- Stretch boards only if capacity remains.

Merge into upstream depends on maintainers' timelines. Submitted patches and review state are listed in `docs/upstream.md`.
