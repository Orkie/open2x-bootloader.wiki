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

If you create an interpreters.ini file in the root of your SD card, the filer can also execute other file types. It works a little like the shebang in a UNIX file.

The file can have up to 128 interpreters registered, one per line. A line is of the format: <code>ext=/path/to/interpreter.o2x</code>

For example if you had for argument's sake a Python interpreter installed at /python/run.o2x, you might register an interpreter for .py files like this:
<pre>
<code>
py=sd:/python/run.o2x
</code>
</pre>

Which would allow you to select .py files directly from the filer. The path to the file you are trying to launch is passed to the interpreter in <code>argv[1]</code>.

## Command line

# See it running!
![Photo of open2x-bootloader running on F100s and F200](https://raw.githubusercontent.com/Orkie/open2x-bootloader/master/docs/running.jpg)