## Required Setup

1. TaPaSCo RISC-V PE with JTAG/DMI port
2. TaPaSCo version with AXI-to-DMI or AXI-to-JTAG module
3. Bitstream generated with feature `DmiDebug` or `JtagDebug`
4. TaPaSCo host application with RISC-V Debug Generator
5. OpenOCD patch and build with TaPaSCo driver
6. RISC-V version of GDB

## Step by Step Guide

### TaPaSCo RISC-V PE with JTAG/DMI port

Currently supported is Piccolo and SweRV core.

If not yet merged checkout https://github.com/esa-tu-darmstadt/tapasco-riscv/pull/3

* Execute `make piccolo32_pe` or `make swerv_pe` this creates the DMI version, for JTAG see below
* Be aware that the import during this command does not override the old version in tapasco_workspace/core
* Make sure that the DMI/JTAG port was properly inserted by opening the PE in vivado 
  * tapasco-riscv/piccolo32_pe/piccolo32_pe.xpr
  * tapasco-riscv/swerv_pe/swerv_pe.xpr


### TaPaSCo version with AXI-to-DMI or AXI-to-JTAG module

If not yet merged checkout https://github.com/kmeinhar/tapasco/pull/1


### Bitstream generated with feature `DmiDebug` or `JtagDebug`

* `tapasco --maxThreads 4 compose [piccolo32_pe x 1] @67MHz -p vc709 --deleteProjects false --features 'DmiDebug {enabled: true}'`
* `tapasco --maxThreads 4 compose [piccolo32_pe x 1] @67MHz -p vc709 --deleteProjects false --features 'JtagDebug {enabled: true}'`

### TaPaSCo host application with RISC-V Debug Generator

### OpenOCD patch and build with TaPaSCo driver

### RISC-V version of GDB
