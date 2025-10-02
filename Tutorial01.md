# The Boot Sector

## Introduction
In this section we will dive deep into the boot sector program which is a set of instructions located in the first sector of a storage device (like a hard drive or floppy) that is responsible for starting a computer's operating system (OS). This is our stage 1 bootloader which sole purpose is load our stage 2 bootloader.

Reminder: The startup sequence is: first - the Boot Sector program boot1, second - boot1 loads boot2, and third - boot2 loads kernel.

## Installing NASM
<details>
  <summary>Installing NASM</summary>

First off, in the repo you'll find `nasm.exe` which is version 2.16.02rc1. This all you really need to complete this tutorial. You can confirm the version by opening a terminal window, ensuring you are in the project folder, and issue this command `./nasm -v`.

If want to install the latest and greatest version of NASM, here's some instructions that worked at the time of this writing.
Navigate to `https://www.nasm.us/` and click on Download (menu at top of the page). Click the release of your choice, find your OS and click it (e.g. wind64) and finally download something like this `nasm-3.00rc18-installer-x64.exe`.

</details>

> ⚠️ **Caution:**  
> Always be careful when downloading and installing software from the internet. Stick to official sources or trusted repositories to avoid malware, corrupted files, or malicious installers. Never run executables from unknown origins, and verify checksums when available. Your system’s security — and your project’s integrity — depend on it.

## Boot1
This is the boot sector for **AsmOSx86**. The source code file `Boot1.asm` is available in the repository.

To assemble it using NASM, run:

```bash
nasm -f bin Boot1.asm -o Boot1.bin -l Boot1.lst
```

## Boot1 Details
There are number of things about a Boot Sector program that **MUST** be just as you see in `Boot1.asm`. Most of these are noted in the code, but we'll cover them again for emphasis. The `BIOS Parameter Block`(BPB) **MUST** begin 3 bytes from the start and **MUST** contain those fields. The length of `Boot1.bin` **MUST** be exactly 512 bytes. Lastly, the last two bytes **MUST** be `0xAA55`.

⚠️ Warning: Unless you fully understand what you're doing, avoid modifying the BIOS Parameter Block (BPB). It's tightly coupled to how the BIOS interprets the boot sector, and careless changes can break boot compatibility.

---
[◀️ Tutorial00](Tutorial00)  [🏠 Tutorial](Tutorial)  [Tutorial02 ▶️](Tutorial02)

---