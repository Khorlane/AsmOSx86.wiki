See the wiki page on [Second-stage Bootloader](https://en.wikipedia.org/wiki/Bootloader#Second-stage_boot_loader) for more information.

Boot2.asm is the Kernel loader for AsmOSx86. Boot2.bat will invoke NASM and produces Boot2.bin, the second stage of our boot loader. Boot2.bin is copied to the floppy as a normal file and doesn't have the size restriction that the stage 1 boot sector has. 

