# GRBL version

This fork is based on [grbl 1.1f build 20170801](https://github.com/gnea/grbl/releases/tag/v1.1f.20170801).

# Writing binary image to a board

The simplest way to do this is on Mac or Windows is to use [st-link-v2 programer](https://www.st.com/en/development-tools/st-link-v2.html). You can buy it from one of the ST distributors for about $21 or you can get a clone from aliexpress or ebay for about $6. You can also use other stm32 programmer using similar steps as described.

## Connect the programer

You need to wire 4 pins for the programmer to work:

st-link v2 | stm32f103c8
------------ | -------------
Pin 20 - GND | GND
Pin 9 - CLK | CLK
Pin 7 - DIO | DIO
Pin 19 - 3.3V | 3.3V

![st-link-v2_pinout](https://github.com/djabi/grbl_stm32f103c8/blob/edge/wiki/st-link-v2_pinout.png)

You can do this with jumper wires to the programming header on the side of the Blue Pull.

## Flash the image
You can download the binary image from the [releases page](https://github.com/djabi/grbl_stm32f103c8/releases) or you can build your own following the steps latter in this page.

To program the image on Mac or Windows use [st-flash utility](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-programmers/stsw-link004.html) and run:

`st-flash write debug/grbl-stm32.bin 0x08000000`

Alternatively you can use the user interface version on Windows. Mac version of the utility doesn't have user interface.

On Linux you will need to use PyOCD as the st-flash doesn't support Linux. If anyone wants to add Linux instructions here, send me a pull request and I'll merge them.

# Building the binary

TODO: Add dependency requirements

Clone the repository to a directory

```
git clone https://github.com/djabi/grbl_stm32f103c8.git
```

Go inside the new directory
```
cd grbl_stm32f103c8
```

Run make
```
make
```

The compiled binary is inside `debug` directory

```
ls debug
grbl-stm32.bin  grbl-stm32.elf  grbl-stm32.map
```

# Default Pinout

The release image uses the following default pinout

![grbl_stm32_pinout](https://github.com/djabi/grbl_stm32f103c8/blob/edge/wiki/grbl_stm32_pinout.png) 

The pins are defined in [grbl/cpu_map.h](https://github.com/djabi/grbl_stm32f103c8/blob/edge/grbl/cpu_map.h) file. You can edit the definition and build a custom image if you need to.

Happy hacking

~djabi





