Debugging symbols are additional information that is included in a compiled program to aid in the process of debugging. This information typically includes variable and function names, as well as information about the structure of the code, such as line numbers and the relationships between functions. Debugging symbols are typically stored in a separate file, such as a "[.pdb](https://github.com/DMonCityU/WikiTest/wiki/.pdb)" file in Windows, and are used by debugging tools, such as the Visual Studio debugger, to provide more information about the state of the program being debugged. This information is usually stripped out of release builds of software in order to reduce the size of the final binary.

---

Where can I find them?

The location of debugging symbols depends on the operating system, development environment, and the build process used to create the software. Some common places where you might find debugging symbols include:

In a separate file with a ".pdb" extension (Windows)
In a separate file with a "[.debug](https://github.com/DMonCityU/WikiTest/wiki/.debug)" extension (Unix-based systems)
Embedded within the executable or library file
On a [symbol server](https://github.com/DMonCityU/WikiTest/wiki/symbol-server), which is a centralized repository of debugging symbols that is used by debugging tools to automatically download the necessary symbols while debugging
In general, debugging symbols are not included in the final release build of software and are only included in debug builds or builds specifically created for the purpose of debugging. To obtain debugging symbols for a particular software product, you may need to contact the vendor or download them from a symbol server provided by the vendor.