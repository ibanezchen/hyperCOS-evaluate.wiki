The environment variables list below are used through the compilation process.


### PREFIX
where all libraries and header files are installed
### COPTS
the cortex compilation options
### SOC
the target platform name
### SOC_INC
the target platform specific include path
### SOC_LIB
the target platform specific libraires


These variables are usually set by a bash function defined in cfg-$SOC.sh, e.g.
```
$>cd $ws/libapp
$>source ../prefix/arm-nonoe-eabi/bin/cfg-linkit.sh
$>cfg_linkit 
```