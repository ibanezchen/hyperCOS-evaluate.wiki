## Say Ｈello 
* Install emulation suit and set the PATH

```
$>which qemu-system-arm
/opt/socware/prefix-gcc/bin/qemu-system-arm
```
* Clone the project
```
$>git clone https://github.com/ibanezchen/hyperCOS.git
$>cd hyperCOS
```
* select a configuration
```
$>source bin/cfg-lib.sh
$>cfg # press tab
cfg_clang  cfg_gcc    cfg_v5t    cfg_v5tT   cfg_v7aT   cfg_v7mTF
$>cfg_v7aT # cortexA thumb2
```
＊ Say hello
```
$>make && make hello
Hello      0   0 100     0      1
Hello      0   0 50     1      2
Hello    198   1 50     1    201
Hello    399   1 100     1    401
Hello    398   2 50     1    401

```
# Debug on emulation suite
```
$>cd hyperCOS/src-hello
$>make && make sim-dbg
# open another terminal 
$>$>cd hyperCOS/src-hello
$>make ddd
```
#Debug on EVBs
https://github.com/ibanezchen/liblinkit/wiki
