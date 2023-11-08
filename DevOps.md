DevOps - a means for improving and shortening the systems development life cycle. 

The environment for developing and exploring AsmOSx86 consists of the following components:
* [Microsoft Windows](https://en.wikipedia.org/wiki/Microsoft_Windows)
* [[NASM]] is the assembler.
* [[Bochs]] is an IA-32 (x86) PC emulator used to test the OS.
* [[DOSBox]] is a DOS-emulator.
* [[VirtualBox]] running [FreeDOS](https://en.wikipedia.org/wiki/FreeDOS).

Using the AsmOSx86 DevOps environment, we can
1. Change to Kernel.asm
2. Run BuildIt.bat and immediately see our changes

# Notes
It may seem strange that there is duplication of functionality in the tools selected. For example
* Bochs and VirtualBox
* DOSBox and FreeDOS

The VirtualBox / FreeDOS combo is ONLY used to write the Boot1.bin to the Boot Sector on the floppy. Feel free to accomplish this task by any other means, in which case, VirtualBox and FreeDOS are not needed.

