## Introduction

The components in this repository were initially implementation during [this thesis](https://github.com/esa-tu-darmstadt/tapasco-riscv/files/5753870/thesis.pdf)
.
The goal is to enable GDB debugging of TaPaSCo packaged RISC-V PEs.
For this purpose the following architecture is neccessary:

![OpenOCD_Setup_Impl](https://user-images.githubusercontent.com/56924345/103345098-be193080-4a90-11eb-9eb2-08820acb7d97.png)


## Required Setup

1. TaPaSCo RISC-V PE with JTAG/DMI port
2. TaPaSCo version with AXI-to-DMI or AXI-to-JTAG module
3. Bitstream generated with feature `DmiDebug` or `JtagDebug`
4. TaPaSCo host application with RISC-V Debug Generator
5. OpenOCD patch and build with TaPaSCo driver
6. RISC-V version of GDB