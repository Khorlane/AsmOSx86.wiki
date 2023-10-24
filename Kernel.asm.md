# Kernel
Main functions:
* sets data segment and stack registers
* installs Interrupt Descriptor Table
* clears the screen
* prints AsmOSx86 splash
* Initializes the 8259 PIC
* Sets timer IDT, halts, waits for timer interrupt to fire
* Enters a loop echos keyboard scan codes until the `Q` is pressed
