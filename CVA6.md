# CVA6

The instantiation of CVA6 in the tapasco environment is made up of three components: The core, the debug module and the timer module.

The core only features one AXI port for instruction and data memory and all other components. It is therefore connected to an AXI interconnect which maps the corresponding address segments to the
- instruction memory controller
- data memory controller
- timer module
- debug module

Finally, the debug module can act as a master and as a slave. It is therefore connected twice to the interconnect.

As CVA6 supports multiple cores, each instantiation also has the core id as an input (`hard_id_i[63:0]`). Make sure that this id is correct! Otherwise debugging will not work, as the commands from debug module won't reach the correct core.

![](cva6_pe.jpg)
