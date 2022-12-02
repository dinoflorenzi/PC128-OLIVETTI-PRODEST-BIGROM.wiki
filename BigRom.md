## **Schematic:**
![](https://github.com/dinoflorenzi/PC128-OLIVETTI-PRODEST-BIGROM/blob/main/MULTI%20PAGE%20VERSION/Schematic.jpg)
## **Working Logic**
The SST39SF040(U1) is a CMOS Multi-Purpose 4MBit Flash (MPF) manufactured with SST proprietary, high performance CMOS SuperFlash technology. The SST39SF040 writes (Program or Erase) with a 4.5-5.5V power supply, it has an 8 bit data bus and 19 bit bus address. The PC128 cartridge port has 8 bit data bus and 14 bit address bus connected directly to the flash busses. To drive the 5 high address bit of the flash and switching between 32 pages, the board use an IC 74ls373(U2), writing from 0xffe0 to 0xffff(system rom space).

