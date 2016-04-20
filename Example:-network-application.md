##Set up the WIFI AP
In this example, we set a Wifi AP with 
* Authentication: WPA_PSK_WPA2_PSK
* SSID: hypercos
* PASSWD: hypercos

## build hyperCOS with cortex M config
```
$>cd $ws && git clone https://github.com/ibanezchen/hyperCOS.git
$>cd $ws/hyperCOS
$>source bin/cfg-lib.h
$>cfg_v7mTF
$>make clean && make
```
## install official board libraries
``` 
$>cd $ws && git clone https://github.com/ibanezchen/liblinkit.git
$>cd $ws/liblinkit
$>make install
```
##build the application
```
$>cd $ws && git clone https://github.com/ibanezchen/libsoc.git
$>cd $ws/libsoc
$>make clean && make all LSCRIPT=rom.ld WIFI_SSID=hypercos WIFI_PASSWD=hypercos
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
* Transmit libsoc/hello.elf.bin with xmodem.

```
bootC>g
```
* Boot the image with the 'g' command
```
[T: 121494 M: common C: INFO F: config_init L: 115]: sta_ip_mode 1                                                                      
[T: 121498 M: common C: INFO F: config_init L: 133]: MacAddr 00:0c:43:76:87:22                                                                       
[T: 121503 M: common C: INFO F: nvram_handler_init L: 230]: 0.4 Apr 18 2016 14:56:20                                                                 
[T: 122017 M: common C: INFO F: wifi_scan_init L: 202]: WiFi scan init: SSID=MTK_AP                                                                                                                         
[T: 125055 M: common C: INFO F: wpa_supplicant_task L: 34]: wpa_supplicant_task: Set OpMode(=1)                                                      
[T: 125105 M: wifi C: ERROR F: wifi_wlan_evt_handler L: 1061]: Supplicant is not ready to receive event from interface(=0) yet.                      
[T: 125111 M: inband C: WARNING F: inband_evt_handler L: 421]: WARN! u2PacketType(0xe000), ucEID(0x30), ucSeqNum(0x0) not handled!                   
[T: 125327 M: common C: INFO F: common_read L: 593]: common_read:1 key:Ssid                                                                          
[T: 125331 M: common C: INFO F: common_read L: 593]: common_read:1 key:SsidLen                                                                       
[T: 125335 M: common C: INFO F: common_read L: 593]: common_read:1 key:AuthMode                                                                      
[T: 125338 M: common C: INFO F: common_read L: 593]: common_read:1 key:EncrypType                                                                    
[T: 125342 M: common C: INFO F: common_read L: 593]: common_read:1 key:SharedKeyLen                                                                  
[T: 125346 M: common C: INFO F: common_read L: 593]: common_read:1 key:SharedKey                                                                     
[T: 125350 M: common C: INFO F: common_read L: 593]: common_read:1 key:DefaultKeyId                                                                  
[T: 125354 M: common C: INFO F: common_read L: 593]: common_read:1 key:WpaPskLen                                                                     
[T: 125357 M: common C: INFO F: common_read L: 593]: common_read:1 key:WpaPsk                                                                        
[T: 127238 M: common C: INFO F: common_read L: 593]: common_read:1 key:PSMode                                                                        
[T: 127243 M: wifi C: ERROR F: wifi_wlan_evt_handler L: 1061]: Supplicant is not ready to receive event from interface(=0) yet.                      
========= Supplicant Ready =======                                                                                                                   
[T: 131202 M: common C: INFO F: network_dhcp_start L: 375]: In station mode.                                                                         
[T: 131207 M: minisupp C: ERROR F: mtk_ctrl_get_sta_qos_bit L: 1788]: mtk_ctrl_get_sta: this bss (00:00:00:00:00:00) doesn't exist.                  
[T: 131213 M: common C: INFO F: network_dhcp_start L: 380]: STA mode dhcp                                                                            
[T: 131573 M: minisupp C: ERROR F: mtk_ctrl_get_sta_qos_bit L: 1788]: mtk_ctrl_get_sta: this bss (00:00:00:00:00:00) doesn't exist.                  
[T: 132208 M: inband C: WARNING F: inband_evt_handler L: 421]: WARN! u2PacketType(0xe000), ucEID(0x76), ucSeqNum(0x0) not handled!                   
[T: 133363 M: common C: INFO F: ip_change_call_back L: 214]: ************************                                                                
[T: 133367 M: common C: INFO F: ip_change_call_back L: 215]: DHCP got IP:192.168.1.16                                                                
[T: 133371 M: common C: INFO F: ip_change_call_back L: 216]: ************************                                                                
TCP_server_test start                                                                                                                                

```
##Connect
```
host-machine$>telnet 192l168.1.16 6500
Trying 192.168.1.16...
Connected to 192.168.1.16.
Escape character is '^]'.
Hello
Hello
```
And then the console shows following message
```
TCP_server_test start                                                                                                                                
TCP server waiting for data...                                                                                                                       
TCP server received data:Hello                                                      
```