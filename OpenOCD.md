## Building OpenOCD

1. Clone into [RISC-V OpenOCD](https://github.com/riscv/riscv-openocd)
2. Apply tapasco-openocd.patch
3. Clone and compile [C Cap'n Proto](https://github.com/opensourcerouting/c-capnproto)
4. Move library c-capnproto/.libs/libcapnp_c.la into riscv-openocd/src/jtag/drivers/
5. Move library c-capnproto/.libs/libcapnp_c.so into riscv-openocd/src/jtag/drivers/-libs
6. Build OpenOCD with:
    * `./bootstrap`
    * `./configure --enable-tapascojtag`
    * `sudo make install`
