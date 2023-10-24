`Boot2.bin` reads `Kernel.bin` into memory.

This module relies very heavily on the BIOS to read the floppy, print messages, and wait for a keypress.

After loading `Kernel.bin` a jump is made to the `Kernel.bin` entry point and `Kernel.bin` begins execution.

`Boot2.bin' preforms these additional critical function that establishes the operating environment for AsmOSx86.
* installs Global Descriptor Table (GDT)
* enables the A20 line
* loads the kernel from floppy into low memory
* switches to x86 Protected Mode
* switches from 16 bit to 32 bit addressing
* copies the kernel to high memory
* jumps to the kernel


For quick reference, here are links to the other interrupts used in this module.
| Function            | Interrupt | Link                                                                              |
| --------------------| --------- | --------------------------------------------------------------------------------- |
| Print character     | 10h       | [BIOS INT 10h](https://en.wikipedia.org/wiki/INT_10H)                             |
| Read floppy         | 13h       | [BIOS INT 13h](https://en.wikipedia.org/wiki/INT_13H)                             |
| Wait for a keypress | 16h       | [BIOS INT 16h](https://en.wikipedia.org/wiki/INT_16H)                             |
| Read sector failure | 18h       | [BIOS INT 18h](https://en.wikipedia.org/wiki/BIOS_interrupt_call#INT_18h)         |
| Reboot              | 19h       | [BIOS INT 19h](https://en.wikipedia.org/wiki/BIOS_interrupt_call#Interrupt_table) |
