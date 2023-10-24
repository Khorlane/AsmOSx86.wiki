# Kernel
Main functions:
* Sets data segment and stack registers
* Installs [Interrupt Descriptor Table](https://en.wikipedia.org/wiki/Interrupt_descriptor_table)
* Clears the screen [VGA text mode](https://en.wikipedia.org/wiki/VGA_text_mode)
* Prints AsmOSx86 version message
* Initializes the [8259 PIC](https://en.wikipedia.org/wiki/Intel_8259)
* Sets timer IDT, halts, waits for the [8253 PIT](https://wiki.osdev.org/Programmable_Interval_Timer) timer interrupt to fire 
* Enters a loop that prints keyboard [scancodes](https://en.wikipedia.org/wiki/Scancode) until `Q` is pressed


