## Prerequisites

1. TaPaSCo RISC-V PE with DMI port (See [supported cores](Core-Support))
2. Bitstream generated with feature `DmiDebug`
3. TaPaSCo host application with RISC-V Debug Generator
4. OpenOCD patch and build with TaPaSCo driver
5. RISC-V version of GDB

## Step by Step Guide

### TaPaSCo RISC-V PE with DMI port

Currently supported is Piccolo and SweRV core (See [supported cores](Core-Support)).

* Execute `make piccolo32_pe`,`make piccolo64_pe` or `make swerv_pe` this creates the DMI version
* Be aware that the import during this command does not override the old version in tapasco_workspace/core
* Make sure that the DMI/JTAG port was properly inserted by opening the PE in vivado 
  * tapasco-riscv/piccolo32_pe/piccolo32_pe.xpr
  * tapasco-riscv/swerv_pe/swerv_pe.xpr



### Bitstream generated with feature `DmiDebug

* `tapasco --maxThreads 4 compose [piccolo32_pe x 1] @50MHz -p vc709 --deleteProjects false --features 'DmiDebug {enabled: true}'`

### TaPaSCo host application with RISC-V Debug Generator

Currently the RISC-V debug generator is only available in Rust.

The debug generator is provided in the Rust library in software/riscv_debug_generator.
An example application that uses it is in software/riscv_debug_generator_example.
The example software expects two arguments.
The first is the binary *.bin file that is executed on the RISC-V core.
The second one is PE ID of the RISC-V core.


### OpenOCD patch and build with TaPaSCo driver

* Download [RISC-V version](https://github.com/riscv/riscv-openocd) of OpenOCD
* Apply the TaPaSCo patch to it: `git apply PATH_TO_THIS_REPO/software/tapasco-openocd.patch`
* `./bootstrap`
* `./configure --enable-tapascojtag`
* `sudo make install`
* Start OpenOCD with config file `openocd -f PATH_TO_THIS_REPO/software/tapasco.cfg`

### RISC-V version of GDB

* Open `riscv32-unknown-elf-gdb`, add `-f FILE_NAME.elf` for source code level debugging
* Connect to OpenOCD with `target remote localhost:3333`
