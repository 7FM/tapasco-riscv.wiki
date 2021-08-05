1. Piccolo
  * Currently no memory support

2. SweRV
  * Full debugging support with ICCM and DCCM (special linker script required: use `make CORE=swerv CCM=1` in firmware example)

3. SCR1
  * Full debugging support with TCM (special linker script required: use `make CORE=SCR1 CCM=1` in firmware example)
  * WARNING: SCR1 requires a minimal IRQ handler (as implemented in `feature/CVA6/programming/examples/PE/rv_pe.h`) in order to issue a final interrupt for `TaPaSCo`. Otherwise even a faulty memory access can make the core unresponsive.

4. CVA6
  * Full debugging support but abuses DMEM as CCM/TCM replacement:
    - instead of IMEM, the lower half of DMEM is used for the program
    - upper half of DMEM is used as intended
    - special linker script required: use `make CORE=CVA6 CCM=1 RV64=1` in firmware example
