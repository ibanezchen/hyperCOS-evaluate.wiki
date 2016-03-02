# Debug on EVBs
* install openocd version >= 0.9.0
```
$>openocd -v 
Open On-Chip Debugger 0.9.0 (2015-09-02-10:42)
Licensed under GNU GPL v2
```
* if you are working on a ubuntu 15, install with
```
$>apt-get install openocd
```
* or build by source http://openocd.org/ to get a working openocd
* then get the board support library
```
$>git clone https://github.com/ibanezchen/liblinkit.git
```
* start the openocd
```
$>cd liblinkit
$>make brd-dbg
openocd -f bin/mt7687_cmsis.cfg -s bin
Open On-Chip Debugger 0.9.0 (2015-09-02-10:42)
Licensed under GNU GPL v2
For bug reports, read
	http://openocd.org/doc/doxygen/bugs.html
Load MT7687(CMSIS-DAP) configuration
Info : only one transport option; autoselect 'swd'
adapter speed: 500 kHz
Load MT7687(CMSIS-DAP) configuration done
Info : CMSIS-DAP: SWD  Supported
Info : CMSIS-DAP: Interface Initialised (SWD)
Info : CMSIS-DAP: FW Version = 1.0
Info : SWCLK/TCK = 0 SWDIO/TMS = 1 TDI = 0 TDO = 0 nTRST = 0 nRESET = 1
Info : CMSIS-DAP: Interface ready
Info : clock speed 500 kHz
Info : SWD IDCODE 0x2ba01477
Info : MT7687.cm4: hardware has 6 breakpoints, 4 watchpoints
```
* build the program
```
$>cd ../hyperCOS  # build hyperCOS with cortex M config
$>make clean
cfg_v7mTF
$>make
$>cd ../liblinkit
$>make
```
* load the program and start debug
```
$>make ddd
Initialize MT7687
Loading section .text, size 0x69f0 lma 0x20000000
Loading section .data, size 0x908 lma 0x200069f0
Start address 0x20000000, load size 29432
Transfer rate: 16 KB/sec, 9810 bytes/write.
```

* open the uart console for the board
```
$>sudo chmod 777 /dev/ttyACM0 
$>make brd-console
```
