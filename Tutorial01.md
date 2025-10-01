# Boot1 - The Boot Sector

This is the boot sector for **AsmOSx86**. The source code file `Boot1.asm` is available in the repository.

To assemble it using NASM, run:

```bash
nasm -f bin Boot1.asm -o Boot1.bin -l Boot1.lst
```

## Boot1 Details
There are number of things about a Boot Sector program that **MUST** be just as you see in `boot1.asm`. Most of these are noted in `Boot1.asm`, but we'll cover them again for emphasis. The `BIOS Parameter Block` **MUST** begin 3 bytes from the start and **MUST** contain those fields. Unless you really know what you are doing, don't mess with any of this. The other thing that **MUST** be is: the length of `Boot1.bin` **MUST** be exactly 512 bytes. Lastly, the last two bytes **MUST** be `0xAA55`.

---
[◀️ Tutorial00](Tutorial00)  [🏠 Tutorial](Tutorial)  [Tutorial02 ▶️](Tutorial02)

---