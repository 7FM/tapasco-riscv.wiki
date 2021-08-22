# CVA6

## Overview

The instantiation of CVA6 in the TaPaSCo environment is made up of three components: The core, the debug module and the timer module.

The core only features one AXI port for instruction and data memory and all other components. It is therefore connected to an AXI interconnect which maps the corresponding address segments to the
- instruction memory controller
- data memory controller
- timer module
- debug module

Finally, the debug module can act as a master and as a slave. It is therefore connected twice to the interconnect.

As CVA6 supports multiple cores, each instantiation also has the core id as an input (`hard_id_i[63:0]`). Make sure that this id is correct! Otherwise debugging will not work, as the commands from the debug module won't reach the correct core.

## Address Mapping

The current address segmentation is listed below and is configurable in the corresponding script in `specific_tickle/`:

| Segment | Offset | Length |
|------|--------------------|--------|
| IMEM | 0x0000000000000000 | 0x3FFF | 
| DMEM | 0x0000000000004000 | 0x7FFF | 
| RVController | 0x0000000011000000 | 0x00010000 | 
| Debug | 0x0000000012000000 | 0x0000000000001000 | 
| Timer (CLINT) | 0x0000000013000000 | 0x00000000000C0000 | 
| DMA | 0x0001000000000000 | 0xFFFFFFFFFFFF | 

## Debug Memory Access

The RISC-V debug specification defines multiple ways of reading and writing from/to memory through the debug module. However, CVA6 only supports burst read and write access! 

__Warning__: Reading is bugged for bursts of multiple words. The current fix is only reading a single word burst (see: https://github.com/7FM/riscv-openocd/commit/e5311996673686a466fecea7e49f248d602ba918).
Write bursts are bugged too and cause duplicate writes at the end of each burst.
This was mitigated by filtering out certain requests that triggered undesired write actions (see: https://github.com/7FM/riscv-openocd/commit/f189fd2c477f07386e062d75b7f8af6473919f34#).
Both problems also occurred in SCR1. We therefore suspect, that there is a problem with the OpenOCD implementation for TaPaSCo.

![](cva6_pe.jpg)
