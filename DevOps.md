DevOps - a means for improving and shortening the systems development life cycle.

# Tools

The environment for developing and exploring AsmOSx86 consists of the following components:
* [Microsoft Windows](https://en.wikipedia.org/wiki/Microsoft_Windows)
* [[NASM]] - the assembler.
* [[Bochs]] - IA-32 (x86) PC emulator used to test the OS.
* [[DOSBox]] - DOS-emulator.
* [[VirtualBox]] running [FreeDOS](https://en.wikipedia.org/wiki/FreeDOS).

# Leveraging the AsmOSx86 DevOps Environment
1. Make a change to `Kernel.asm`
2. Run `BuildKernelAndRun.bat` and **immediately** see the result of the changes

# Notes
It may seem strange that there is duplication of functionality in the tools selected. For example
* Bochs and VirtualBox are both [Virtual Machines](https://en.wikipedia.org/wiki/Virtual_machine)
* DOSBox is also a virtual machine has some basic DOS commands built-in
* FreeDOS provide a completes [MS-DOS](https://en.wikipedia.org/wiki/MS-DOS)-compatible environment including the [DEBUG](https://en.wikipedia.org/wiki/Debug_(command)) command

DOSBox copies the Kernel to the floppy

Bochs boots up using the floppy, starting AsmOSx86

VirtualBox and FreeDOS are ONLY used to write the Boot1.bin to the Boot Sector on the floppy. Feel free to accomplish this task by any other means, in which case, VirtualBox and FreeDOS are not needed.

