#Set up wifi AP
In this example, we set a Wifi AP with 
Authentication: WPA_PSK_WPA2_PSK
SSID: hypercos
PASSWD: hypercos
```
cd libsoc
make clean && make net.elf.bin WIFI_SSID=hypercos PASSWD=hypercos