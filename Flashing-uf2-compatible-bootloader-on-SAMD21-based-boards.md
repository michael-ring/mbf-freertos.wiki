# Flashing uf2 compatible bootloader on SAMD21 based boards

Lots of SAMD21 based boards come with a preinstalled bootloader that works with bossac.

However, adafruit has ported an uf2 compatible bootloader which makes it easy to flash software on the board with a simple drag of the binary to the device.

More information here:

[UF2 Bootloader Details](https://learn.adafruit.com/adafruit-feather-m0-express-designed-for-circuit-python-circuitpython/uf2-bootloader-details)

sources for bootloader can be found here:

[uf2-samdx1 bootloader code on Github](https://github.com/adafruit/uf2-samdx1)

To flash the new bootloader first use homebrew to install bossac:

`brew install bossac`

then build the bootloader code for your board based on the instructions given in the readme of the uf2-samdx1 repo.

`make BOARD=<boardname>`

then switch to the build/<boardname> directory and flash the update program:

`bossac -e -w -v -p /dev/cu.usbmodem101 update-bootloader-*.bin -o 0x2000`

the board will reboot and a new usb-drive will show up.

If anything goes wrong there is a solution to directly flash the bootloader with openocd and (for example) jlink Debugprobe:

First create a cfg file for openocd:

atmel.cfg:

```source [find interface/jlink.cfg]
transport select swd
set CHIPNAME at91samd21g18
source [find target/at91samdXX.cfg]

init
reset
halt
at91samd bootloader 0
at91samd chip-erase
reset
program bootloader-zero-3.11.0-20-gbb30130.bin
reset
```

then run this script with:

`/opt/homebrew/Cellar/open-ocd/0.10.0/bin/openocd --file atmel.cfg`

or 

`/usr/local/Cellar/open-ocd/0.10.0/bin/openocd --file atmel.cfg`


