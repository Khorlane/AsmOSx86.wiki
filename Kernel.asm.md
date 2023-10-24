# Kernel
Main functions:
* Sets data segment and stack registers
* Installs Interrupt Descriptor Table
* Clears the screen
* Prints AsmOSx86 version message
* Initializes the 8259 PIC
* Sets timer IDT, halts, waits for timer interrupt to fire
* Enters a loop that prints keyboard scan codes until `Q` is pressed
