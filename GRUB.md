GRUB (GRand Unified Bootloader) is a popular boot loader used in many Linux and Unix operating systems. It is a flexible and configurable boot loader that can boot multiple operating systems installed on a computer.

When a computer is powered on, the [BIOS](https://github.com/DMonCityU/WikiTest/wiki/BIOS) (Basic Input/Output System) loads and initializes the hardware. The BIOS then loads the first sector of the boot device into memory and jumps to that code to start the boot process.

In the case of a system with GRUB installed, the BIOS loads the first sector of the boot device (usually the [MBR](https://github.com/DMonCityU/WikiTest/wiki/MBR), or Master Boot Record) which contains the GRUB boot loader code. GRUB then loads its configuration file, which contains information about the different operating systems installed on the system and how to boot them.

GRUB provides a command line interface that allows the user to select the operating system to boot, configure [boot options](https://github.com/DMonCityU/WikiTest/wiki/boot-options), and access system recovery tools.

Once an operating system is selected, GRUB loads the operating system's kernel into memory and passes control to the kernel, which then continues the boot process.