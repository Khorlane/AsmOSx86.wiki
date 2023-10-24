`Boot1.bin` is the boot sector which uses [BIOS INT 13h](https://en.wikipedia.org/wiki/INT_13H) to read `Boot2.bin` into memory. 

After loading `Boot2.bin` a jump is made to the `Boot2.bin` entry point and `Boot2.bin` begins execution.
