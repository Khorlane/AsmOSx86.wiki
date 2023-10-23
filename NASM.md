# Netwide Assembler (NASM)
See the wiki page on [NASM](https://en.wikipedia.org/wiki/Netwide_Assembler) for more information.

AsmOSx86 uses NASM to generate a flat binary file. For example this command `nasm -f bin Kernel.asm -o Kernel.bin -l Kernel.lst` uses `Kernel.asm` to produce a listing `Kernel.lst` and a flat binary file(`-f bin`), `Kernel.bin`.