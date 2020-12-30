## Introduction

RISC-V standardized debugging of cores with a [Debug Specification](https://github.com/riscv/riscv-debug-spec).
A core component of it is a Debug Module (DM) with features like run control, register and memory access.
In this [thesis](https://github.com/esa-tu-darmstadt/tapasco-riscv/files/5753870/thesis.pdf) TaPaSCo support for this Debug Module was implemented.
When everything is setup correctly full debug support in GDB is possible.
This includes the following features:
* Run Control
* Register Access
* Memory Access
* Breakpoints
* Downloading *.elf files

The image below shows the architecture of all components required to enable the features above.
On the right most side one of the two [supported cores](Core-Support) are present in hardware together with the AXI-to-DMI Debug Transport Module (DTM).
A TaPaSCo [host application](Debug-Host-Application) connects to the DTM and provides debug functionality with a UNIX socket.
The debug functionality can be used independently or with [OpenOCD](OpenOCD).
The latter one makes it possible to connect GDB either in CLI or GUI mode.

![OpenOCD_Setup_Impl_DMI](https://user-images.githubusercontent.com/56924345/103346707-1baf7c00-4a95-11eb-8988-f352851e5f64.jpg)



## Required Setup

1. TaPaSCo RISC-V PE with DMI port
2. Bitstream generated with feature `DmiDebug`
3. TaPaSCo host application with RISC-V Debug Generator
4. OpenOCD patch and build with TaPaSCo driver
5. RISC-V version of GDB

## Debug Specification Terminology

* Debug Module (DM): Direct access to the RISC-V core. Features enabled through CSRs
* Debug Transport Module (DTM): Converts a transport protocol (e.g. JTAG, AXI) to DMI
* Debug Module Interface (DMI): Connects DTM and DM