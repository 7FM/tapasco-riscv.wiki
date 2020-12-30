## Introduction

RISC-V standardized debugging of cores with a [Debug Specification](https://github.com/riscv/riscv-debug-spec).
A core component of it is a Debug Module (DM) with features like run control, register and memory access.
In this [thesis](https://github.com/esa-tu-darmstadt/tapasco-riscv/files/5753870/thesis.pdf) TaPaSCo support for this Debug Module was implemented.
When everything is setup correctly full debug support in GDB was possible.
This includes the following features:
* Run Control
* Register Access
* Memory Access
* Breakpoints
* Downloading *.elf files

The image below shows the architecture of all components required to enable the features above.


![OpenOCD_Setup_Impl](https://user-images.githubusercontent.com/56924345/103345098-be193080-4a90-11eb-9eb2-08820acb7d97.png)


## Required Setup

1. TaPaSCo RISC-V PE with JTAG/DMI port
2. TaPaSCo version with AXI-to-DMI or AXI-to-JTAG module
3. Bitstream generated with feature `DmiDebug`
4. TaPaSCo host application with RISC-V Debug Generator
5. OpenOCD patch and build with TaPaSCo driver
6. RISC-V version of GDB

## Debug Specification Terminology

