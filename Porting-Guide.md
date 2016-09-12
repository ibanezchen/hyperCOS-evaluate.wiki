## Prerequisite
* What's the CPU, does it have FPU?
* What's the RAM address and size?
* What's the ROM address and size, does it support execute in place(XIP)?
* How to use the timer? Is it a architecture timer coupled with CPU or a timer provides by SOC? What the base address and which IRQ it uses?
* How to use the uart? Is it 16500 compatible? What is its base address and which IRQ it uses?
* Is the debugger available?
* Is the flash driver available? Better in source code or a binary library compatible with the CPU configuration is required.

## Debugger
Bring up the debugger, check following primitives. 
* read/write word from/to the SRAM and check the values are correct.
* read/write general registers.
* download a program to target

## bootC bring up
```
bootC> mkdir bin/$PLT
```
* put platform dependent files in to bootC/bin/$PLT
* put platform dependent makefile target to bootC/bin/$PLT/Makefile.inc

The bootC build target is set by the Makefile variable PLT

### bootC: linking script
* Describe the memory layout in linking script: bootC/bin/$PLT/ram.ld

It's usually done by copy from other platform and then update with correct memory maps.

### bootC: clock initial

src/$PLT/plt.c

* clk_init()
initial the clock and return the bus clock

### bootC: uart console
There are three functions to implement to bring up a console for bootC:

src/$PLT/uart.c
* uart_init
* uart_putc
* uart_getc

###

## Hello World

## libsoc
## Bring up the hyperCOS
## Add flash driver
## Add network driver