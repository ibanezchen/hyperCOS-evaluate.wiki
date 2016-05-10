##Build hyperCOS with cortex M config
```
$>cd $ws && git clone https://github.com/ibanezchen/hyperCOS.git
$>cd $ws/hyperCOS
$>source bin/cfg-lib.h
$>cfg_v7mTF
$>make clean && make
```
##Install official board libraries
``` 
$>cd $ws && git clone https://github.com/ibanezchen/liblinkit.git
$>cd $ws/liblinkit
$>make install
```
##Build javascript library
``` 
$>cd $ws && git clone https://github.com/ibanezchen/jerryscript.git
$>cd $ws/jerryscript && make -f targets/hyperc/Makefile all
```
##Build the application
```
$>cd $ws && git clone https://github.com/ibanezchen/libsoc.git
$>cd $ws/libsoc
$>make clean && make hello-javascript.elf.bin
```
##Create the image on the flash

```
ram   0x20000000, 0x00040000
flash 0x10000000, 0x00400000, page=16K

bootC>
6 
    h (help)                                                                                                                                         
    g (go) addr                                                                                                                                      
    d (dump) addr size                                                                                                                               
    S (set) addr size pattern                                                                                                                        
    l (load) addr                                                                                                                                    
    E (erase) flash-offset size                                                                                                                      
    f (flash read) flash-offset size addr                                                                                                            
    F (flash write) flash-offset size addr                                                                                                           
    U (update) partition-no(U help)                                                                                                                  
                                                                                                                                                     
bootC>                                                                                                                                               
bootC>U 2
```
* Transmit libsoc/hello-javascript.elf.bin with xmodem.

```
bootC>g
```
* Boot the image with the 'g' command
```
go 0x1007c000                                                                   
             Hello, World!
```