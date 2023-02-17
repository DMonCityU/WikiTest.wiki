A boot loader is a type of program that is responsible for loading and launching an operating system on a computer. When a computer is turned on, the boot loader is the first program that runs. Its main function is to load the operating system kernel into memory and transfer control to it.

The boot loader is typically stored in non-volatile memory, such as the [BIOS](https://github.com/DMonCityU/WikiTest/wiki/BIOS), [UEFI](https://github.com/DMonCityU/WikiTest/wiki/UEFI) or in a bootable device like a hard drive, flash drive or CD-ROM. The boot loader code is executed by the CPU when the system is powered on, and it has access to the system resources such as the memory, the hard drive, and the input/output devices.

The boot loader performs a series of steps to initialize the hardware and load the operating system, which includes:

Power-on self-test ([POST](https://github.com/DMonCityU/WikiTest/wiki/POST)) - The boot loader performs a series of diagnostic tests on the hardware components to ensure they are functioning properly.

Boot device selection - The boot loader determines the boot device from which to load the operating system. This can be a hard drive, CD-ROM, or USB drive.

Loading the operating system - The boot loader loads the operating system kernel into memory and transfers control to it.

Handoff to the operating system - Once the boot loader has loaded the operating system, it transfers control to the kernel, which takes over the operation of the system.

Different operating systems use different boot loaders. For example, the Windows operating system uses the Windows Boot Manager ([Bootmgr](https://github.com/DMonCityU/WikiTest/wiki/Bootmgr)) or the newer Windows Boot Loader ([Winload.exe](https://github.com/DMonCityU/WikiTest/wiki/Winload.exe)), while the Linux operating system typically uses the GRand Unified Bootloader ([GRUB](https://github.com/DMonCityU/WikiTest/wiki/GRUB)).