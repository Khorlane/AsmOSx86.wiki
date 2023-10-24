See the wiki page on [Boot Sector](https://en.wikipedia.org/wiki/Boot_sector) and [First-stage Bootloader](https://en.wikipedia.org/wiki/Bootloader#First-stage_boot_loader) for more information.

`Boot1.asm` is the Boot Sector for AsmOSx86. `Boot1.bat` invokes NASM and produces `Boot1.bin` which is **exactly** 512 bytes long.

AsmOSx86 uses a 1.44 MB Floppy Image formatted as FAT with 512 byte sectors.

Here are the detailed instructions on how to create `floppy.img` and write `Boot1.bin` to the boot sector.

## Create a floppy image (best to have a clean start!)
- Open a Windows 10 command prompt and create a 1.44 MB floppy image

  `C:\> cd C:\Projects\AsmOSx86` (e.g.)

  `C:\> fsutil file createnew floppy.img 1474560`
- This creates a file of the correct size with nothing but binary zeros in it

## Format the floppy
- Start Virtual Box
  - with FreeDos
  - with floppy.img assigned to the Floppy Device
- From the FreeDos command prompt

  `C:\> format a:`
- The format command might complain about the floppy, saying stuff like:

  `Boot sector contents implausible, disk not yet FAT formatted`

  `Cannot find existing format - forcing full format`

- Give the volume a label: 

  `ASMOSX86`
- Don't be surprised if you have to format more than once to acheive success
- Shutdown the Virtual Box

  `C:\> shutdown`

## Copy AsmOSx86 files to the floppy
- Double click on `DosBox.bat`
- Copy the OS files to the floppy in this order (order 'might' not matter)

  `C:\> copy boot2.bin  a:`

  `C:\> copy kernel.bin a:`

  `C:\> copy boot1.bin  a:`

## Write the Boot Sector using Debug
- Start Virtual Box
  - with FreeDos
  - with `floppy.img` assigned to the Floppy Device
- From the FreeDos command prompt
  - Start Debug and load Boot1.bin into memory

    `C:\> Debug A:Boot1.bin`
- Ask Debug to tell you the memory address where it loaded Boot1.bin

  `C:\> D`
- Debug will display the first 128 bytes of Boot1.bin
  The first line will look 'something like' this:

  `06B0:0100  E9 AF 00 41 73 6D 4F 53-78 38 36 00 02 01 01 00 ...AsmOSx86.....`
- The first part '06B0:0100' is the address where Debug loaded Boot1.bin
  
  Note: the address you see, will (most likely) be different. **So don't just
        blindly use '06B0:0100'**
- Use the address from the 'D' command in the write command when writing
  Boot1.bin to the boot sector of the floppy
- The write command has this format

  `W [Address] [Drive] [First Sector] [Number of Sectors to Write]`
  - Address:                    06B0:0100 (the address that the 'D' command displayed)
  - Drive:                      0 (the A drive, our floppy, is assigned drive number 0)
  - First Sector:               0 (sector 0 on the floppy 'IS' the boot sector)
  - Number of Sectors to Write: 1 (we are writting 1 sector)
- Write the boot sector (Boot1.bin)

  `C:\> W 06B0:0100 0 0 1`
- Now the boot sector on the floppy contains the contents of Boot1.bin
- To quit Debug use the 'Q' command

  `C:\> Q`
- Shutdown the Virtual Box

  `C:\> shutdown`
