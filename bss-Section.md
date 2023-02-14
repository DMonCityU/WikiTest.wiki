The BSS (Block Started by Symbol) section is a portion of memory used to store uninitialized global and static variables in a program.

When a program is compiled and linked, the BSS section is reserved in memory, but its contents are not initialized to any specific value. Instead, the operating system or runtime environment sets the contents of the BSS section to zero when the program is loaded into memory.

The BSS section is typically used to store global and static variables that are not initialized at the time they are declared. By using the BSS section to store these uninitialized variables, the size of the final executable file can be reduced, as uninitialized data does not need to be stored in the executable file.

In some systems, the BSS section is also known as the uninitialized data section or the uninitialized data segment.