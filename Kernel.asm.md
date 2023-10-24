# Kernel
Main functions:
* sets data segment and stack registers
* installs Interrupt Descriptor Table
* clears the screen
* prints AsmOSx86 version message
* Initializes the 8259 PIC
* Sets timer IDT, halts, waits for timer interrupt to fire
* Enters a loop that prints keyboard scan codes until `Q` is pressed
