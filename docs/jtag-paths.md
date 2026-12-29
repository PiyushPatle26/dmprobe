# JTAG paths

Desk research from public sources, done before any hardware testing. Nothing here has been tried on a board yet. Milestone 1 confirms or corrects each entry, and this file is then updated with schematic references and transcripts.

Rule: only boards with a confirmed JTAG path are in scope.

## StarFive VisionFive 2 (JH7110, RISC-V). Candidate

- JTAG signals are on 40-pin header pins 35 to 40 (U74 TMS, TRSTN, TCK, TDI, TDO), set up by StarFive's U-Boot. One blog lists TMS 35, TRSTN 36, TCK 37, TDI 38, TDO 40. A U-Boot SPL patch gives a different GPIO numbering, so the pin mapping must be checked against the schematic before wiring.
- Community OpenOCD config exists (Sipeed RV-Debugger-Plus, FT2232-based). OpenOCD found five harts in one report.
- Reported problems: TRSTN not pulled up on the header (an external pull-up of about 10k was suggested), and a report that the connection broke once execution moved from SPL into OpenSBI.
- Sources: [StarFive FAQ, using J-Link](https://doc-en.rvspace.org/VisionFive2/FAQ/VisionFive_2/j_link.html), [forum: JTAG ports](https://forum.rvspace.org/t/jtag-ports/890), [forum: connecting to the JTAG port](https://forum.rvspace.org/t/connecting-to-visionfive-s-jtag-port-a-short-guide/514), [blog by retrage](https://retrage01.hateblo.jp/entry/2023/03/25/162637).

## TI SK-AM62B (AM625, AArch64). Candidate

- Onboard XDS110 emulator plus a 20-pin cTI connector for an external debugger.
- TI's Processor SDK documents OpenOCD with `ti_am625evm.cfg` and the `xds110` interface, with A53 and R5 cores exposed, and a TAP IDCODE of `0x0bb7e02f` on success.
- A PHYTEC guide says debugging is most reliable when the processor is already halted, for example at the U-Boot prompt, which matters for early-boot capture.
- Reported problem: a TI forum post describes an XDS110 failing to connect to A53_0 on a custom AM625 board. No resolution was shown. The SK-AM62B-specific OpenOCD config was not found, and the EVM config is the one used in examples.
- Sources: [TI SDK: debugging U-Boot and SPL with OpenOCD](https://texasinstruments.github.io/processor-sdk-doc/processor-sdk-linux-AM68/esd/docs/11_00/linux/Foundational_Components/U-Boot/Apps-SPL-Debug-OpenOCD.html), [PHYTEC phyCORE-AM62x JTAG guide](https://docs.phytec.com/projects/yocto-phycore-am62x/en/latest/interfaceguides/jtag.html), [TI E2E: AM625 XDS110 connect failure](https://e2e.ti.com/support/processors-group/processors/f/processors-forum/1515312/am625-xds110-connect-failure).

## BeagleBone Black (AM335x, ARM32). Candidate, mixed evidence

- A footprint for an optional 20-pin cTI JTAG header exists but the header is **not fitted**. It has to be soldered on. One source warns the pinout differs from the common ARM 20-pin connector.
- OpenOCD ships `am335x.cfg`. Some posts report success with FTDI-based adapters. Other posts report `JTAG-DP STICKY ERROR` and failure to initialise the APB-AP, and one says they had not heard of anyone using OpenOCD successfully on the board.
- Some of the positive reports may be about the older BeagleBone (white), which had an onboard FTDI JTAG circuit. This needs checking.
- Sources: [DigiKey forum: BeagleBone Black JTAG](https://forum.digikey.com/t/beaglebone-black-jtag/3320), [BeagleBoard forum: JTAG issues](https://forum.beagleboard.org/t/jtag-issues-on-beaglebone-black/19623), [RTEMS beagle BSP](https://docs.rtems.org/docs/6.1/user/bsps/arm/beagle.html).

## SiFive HiFive Unmatched (FU740, RISC-V). Candidate

- JTAG is available over the board's USB connector, shared with the serial console. A Zephyr OpenOCD config and a community gist exist. A SiFive forum thread describes unbricking the board through JTAG, which is directly relevant to recovery.
- Reported problems: a Debug Module version error that was attributed to a signal problem and fixed by lowering the JTAG clock, and odd breakpoint behaviour with current OpenOCD.
- Not checked: the exact onboard USB-JTAG chip, board availability and price. These need confirming before it is chosen.
- Sources: [Ubuntu discourse: debugging Unmatched via JTAG](https://discourse.ubuntu.com/t/debugging-sifive-hifive-unmatched-via-jtag/42633), [Zephyr board page](https://docs.zephyrproject.org/latest/boards/sifive/hifive_unmatched/doc/index.html), [SiFive forum: unbricking via JTAG](https://forums.sifive.com/t/dont-fear-the-bricking-unbricking-unmatched-via-jtag/5449).

## Not in the core scope (extension candidates)

These boards are not part of the funded work. They are candidates for the extension described in `docs/roadmap.md`, which diagnoses without JTAG.

### Milk-V Duo 256M (SG2002)

- The only JTAG guide is a community thread built around T-Head's CKLink adapter and DebugServer. It gives no OpenOCD configuration.
- The guide's pin diagrams are images, and the thread text does not give header pin numbers for the 256M.
- For the Duo 64M the guide needs a modified `fip.bin` and a strap pin. For the 256M a reply says the pinmux is JTAG by default and bl2 must be stopped, but no reply confirms it working on a 256M. One user reports the debug server detected nothing.
- One user reports that U-Boot reconfigures the JTAG pins and the debugger disconnects. A mailing-list post repeats that U-Boot reconfigures the pins as GPIO and says this must be avoided.
- Sources: [Milk-V community: JTAG debug guide for Duo](https://community.milkv.io/t/jtag-jtag-debug-guide-for-duo/1138), [NetBSD port-riscv post](https://mail-index.netbsd.org/port-riscv/2024/06/16/msg000112.html).

### Milk-V Mars (JH7110)

- No accessible JTAG path found. A user report says the header has no dedicated JTAG pins and that the pinmux must be set by code. No schematic or pinout was found.
