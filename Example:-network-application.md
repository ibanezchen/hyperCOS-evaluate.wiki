#Set up wifi AP
In this example, we set a Wifi AP with 
* Authentication: WPA_PSK_WPA2_PSK
* SSID: hypercos
* PASSWD: hypercos
#Build the image
```
cd libsoc
make clean && make all LSCRIPT=rom.ld WIFI_SSID=hypercos WIFI_PASSWD=hypercos
make clean && make all 
```
#Create the image on the flash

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
* Transmit libsoc/hello.elf.bin with xmodem.

```
bootC>g
```
* Boot the image with the 'g' command
```
```
