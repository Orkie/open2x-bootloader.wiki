Welcome to the open2x-bootloader wiki!

To install the bootloader, copy it to the root of your SD card, and hold Start+Select while booting the GPH u-boot. The same binary works on F100 and F200 units.

# Features
* Can load kernels from SD and NAND
* Slightly faster to boot than the GPH u-boot
* Configurable autoboot from NAND or SD
* Can load bare metal o2x binaries
* Can receive bare metal binaries via serial XMODEM
* Serial command line interface
* Supports all MMC and SD([XH]C)? cards I can obtain
* Can load patched u-boot from SD (download these [here](https://github.com/Orkie/patched-gph-uboot/releases/))

# See it running!
![Photo of open2x-bootloader running on F100s and F200](https://raw.githubusercontent.com/Orkie/open2x-bootloader/master/docs/running.jpg)