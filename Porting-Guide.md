## Prerequisite
* What's the CPU, does it have FPU?
* What's the RAM address and size?
* What's the ROM address and size, does it support execute in place(XIP)?
* How to use the timer? Is it a architecture timer coupled with CPU or a timer provides by SOC? What the base address and which IRQ it uses?
* How to use the uart? Is it 16500 compatible? What is its base address and which IRQ it uses?
* Is the debugger available?
* Is the flash driver available? Better in source code or a binary library compatible with the CPU configuration is required.

## Debugger
Bring up the debugger, check following primitives work well.
* read/write word from/to the SRAM and check the values are correct.
* read/write general registers.
* download a program to target

## bootC bring up

The bootC boot loader is designed to be an interrupt-free and single thread program. It's the easiest starting point porting the hyperC. 

* put platform dependent files in to bootC/bin/$PLT
* put platform dependent makefile target to bootC/bin/$PLT/Makefile.inc

The bootC build target is set by the Makefile variable PLT

### bootC: linking script
* bootC/bin/$PLT/ram.ld

Describe the memory layout.

It's usually done by copy from other platform and then patch with correct values. One tip is to put target dependent libraries in the GROUP primitive in the linking script and leave general flags in LDFAGS.

### bootC: platform initial 

src/$PLT/plt.c
```
///< platform sram
unsigned plt_ram;

///< platform sram size
unsigned plt_ram_sz;
```

### bootC: clock initial

src/$PLT/plt.c

* clk_init()
initial the clock and return the bus clock

### bootC: uart console

src/$PLT/uart.c
Three functions to implement to bring up the console

* uart_init
* uart_putc
* uart_getc

### bootC: tmr delay

src/$PLT/tmr.c

* void tmr_delay(int ms)

### bootC: target dependent Makefile target

* brd-dbg: start the openocd

* brd-console: start the console to the EVB

### bootC: startup file

src/$PLT/startup.S 

### bootC: flash (optional) 

src/$PLT/flash.c

```
///< page size 
unsigned flash_page;

///< flash size
unsigned flash_sz; 

///< flash erase block aligned requirement in bits, e.g. 4K == (1<<12), flash_align = 12
unsigned flash_align;
 
///< flash address offset
unsigned flash_off;

void _flash_init(void)
int _flash_erase(unsigned off, unsigned sz)
int _flash_write(unsigned off, unsigned sz, void *data)
int _flash_read(unsigned off, unsigned sz, void *data)
```
### bootC: first boot
```
ram   0x20000000, 0x00020000
flash 0x00000000, 0x00000000, page=0K

bootC>
5 
    h (help)
    g (go) addr
    d (dump) addr size
    x (xxd dump) addr size
    S (set) addr size pattern
    l (load) addr                                                               
    E (erase) flash-offset size                                                 
    f (flash read) flash-offset size addr                                       
    F (flash write) flash-offset size addr                                      
    U (update) partition-no(U help)                                             
    s (sleep) ms                   
```

## hyperCOS bring up

### hyperCOS: libsoc

Add following files to describe a SOC

libsoc/src/$SOC:

 * Makefile.inc
   
   SOC_INC: soc specific include path

   SOC_LIB: soc specific library

   SOC_CFG: soc specific compilation config

   SOC_ALL: the target to build for make all

   bin/$(SOC)/startup.o: # make target to build startup.o

 * plt.c  
   
   void plt_init(void);

   int _main(void); // extract the argc, argv and then pass to main

   int _vprintf(const char *fmt, va_list ap);
   int plt_print(const char *buf, int nbytes);

       print the console message

 * startup.S

 * soc.c

   unsigned clk_init(void); // initial the system clock and return the clock freq

   void soc_idle(int next_exprire); // the soc specific idle

   void soc_init(void);

   unsigned irq_mask(unsigned irq); 

   void irq_unmask(unsigned irq);

   void irq_sgi(unsigned irq); // software generated interrupt 

   int tmr_init_soc(unsigned *rtcs2tick, unsigned *hz);

   initial system tick and set the system clock freq to *hz, 
   and set the *rtc2tick to log2(rtcs_freq/tick_freq)

 * soc.c: tick-less(optional )

   It requires a extra timer, e.g. a rtc, to implement the tick-less idle. This timer shall statisfy: 

    1. its freq is equal or higher than the system tick in a 2s-order, 
    1. it does not stop during a soc idle

      e.g. *rtc2tick == 1 if rtcs ticks is 2 times higher than system ticks.

   unsigned soc_rtcs(); // return the rtcs counter value
   void tmr_tickless_soc(unsigned next_expire);// generate an interrupt after next_expire system ticks.

libsoc/bin/$SOC:

 * ram.ld: linking script for ram mode
 * rom.ld: linking script for rom mode

libsoc/bin/cfg-$SOC.sh

 * Define a function named cfg_$SOC which exports the SOC_INC, SOC_LIB shell variables

### hyperCOS: Hello World
  
 * Build the hello.elf.bin rom image
```
 $>cd libsoc
 $>export SOC=
 $>LSCRIPT=rom.ld make hello.elf.bin 
``` 
 * Create the hello rom image on the flash, either by a specific tool or the bootC flash command. 

 * Implement the boot(unsigned addr) function on bootC/src/$PLT/plt.c
```
void boot(unsigned addr)
{
    	char *arg, *p;
    	if (!addr)
         		addr = BASE_FLASH + 0x8000;
	    asm volatile ("bx  %0\n"::"r" (addr | 1));
}
```
 * Boot
```
bootC>go 0                                                                      
go 0x08008000                                                                   
argv[0] = app                                                                   
slow 256 00000000                                                               
fast 128                                                                        
fast 128                                                                        
slow 256 00000000                                                               
fast 128                                                                        
fast 128                                                                        
slow 256 00000000  
```
## lwIP: Add network driver
...TBD...