For examining internal signals it can be useful to debug the core in a simulated environment. The following sections describe how to setup a system where gdb can be used to communicate with a simulated version of the core. The setup is similar to the one shown in [this diagram](Debug-General-Information). However, instead of the `TaPaSCo Application` forwarding the signals to the AXI interface of a live device, they are sent to the [Verilator](https://github.com/verilator/verilator.git) simulated core.

### Building & Installing Verilator in place

1. Building [Verilator](https://github.com/verilator/verilator.git) in place
    * `git clone https://github.com/verilator/verilator.git`
    * `cd verilator`
    * ```export VERILATOR_ROOT=`pwd` ```
    * `autoconf`
    * `./configure`
    * `make -j$(nprocs)`
    * `cd ..`
2. Add the compiled [Verilator](https://github.com/verilator/verilator.git) binaries to your PATH
    * ```export PATH=`pwd`/verilator/bin:$PATH```
3. Check the selected C++ standard in `verilator/include/verilated.mk`:
    * to build the testbench at least the C++17 standard is required -> modify `CFG_CXXFLAGS_STD_NEWEST` accordingly if an older standard is set, i.e. change `-std=gnu++14` to `-std=gnu++17`


### Build & Run the SCR1 or CVA6 Verilator Testbench
1. Build & install [Verilator](https://github.com/verilator/verilator.git)
2. [Install OpenOCD & C Cap'n Proto](OpenOCD)
3. Set CAPN_PATH: i.e. ```export CAPN_PATH=`pwd`/c-capnproto```
4. Compile Testbench
    * `cd tapasco-riscv/debugging/logdbg`
    * `cd scr1_sim` or `cd cva6_sim`
    * `make preparebuild`
    * `make scr1` or `make cva6`
    * `make sim`
5. Start testbench: `./sim_build/scr1_top_tb_axi_dmi/Vscr1_top_tb_axi_dmi -o` or `./sim_build/ariane_custom_tb_top/Variane_custom_tb_top -o`
6. Connect with [OpenOCD](OpenOCD) to the created socket `/tmp/riscv-debug.sock`
7. Start debugging with i.e. gdb
8. When done: stop the testbench with CTRL+C

### Testbench Options
| Option | Description |
| ------ | ----------- |
| -o     | Start socket `/tmp/riscv-debug.sock` for [patched OpenOCD](OpenOCD) |
| -t `<trace.vcd>` | Create a gtkwave compatible .vcd trace of the debug session |
| -v `<N>` | Set the verbosity level. Currently unused. |
| -s `<N>` | Set count of cycles to execute before recording a trace or starting the socket for OpenOCD. Should not be required. |