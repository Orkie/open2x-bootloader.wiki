Welcome to the open2x-bootloader wiki!

# Features
* Can load kernels from SD and NAND
* Slightly faster to boot than the GPH u-boot
* Configurable autoboot from NAND or SD
* Can load bare metal o2x binaries
* Can receive bare metal binaries via serial XMODEM
* Serial command line interface
* Supports all MMC and SD([XH]C)? cards I can obtain
* Can load patched u-boot from SD (download these [here](https://github.com/Orkie/patched-gph-uboot/releases/))

# How to install
To install the bootloader, copy it to the root of your SD card, and hold Start+Select while booting the GPH u-boot. The same binary works on F100 and F200 units.

If you wish to flash another bootloader, you'll need to do this through the GPH u-boot for now. Grab one of the patched binaries, and launch it from open2x-bootloader, while holding Start+Select.

# How to use
## Filer

It's pretty obvious how to use the filer - up/down to highlight files (left/right to skip a page at a time), B to run a file, X to navigate back one level.

You can run o2x and kernel img files directly from SD, you can also flash a kernel to NAND by highlighting it and pressing Y.

### interpreters.ini

## Command line

# See it running!
![Photo of open2x-bootloader running on F100s and F200](https://raw.githubusercontent.com/Orkie/open2x-bootloader/master/docs/running.jpg)