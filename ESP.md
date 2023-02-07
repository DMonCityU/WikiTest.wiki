ESP stands for "Extended Stack Pointer", and it is a register in the x86 architecture used to keep track of the current location of the top of the stack. In the x86 architecture, the stack is a region of memory used to store function call information, including function arguments, return addresses, and local variables. The ESP register points to the current top of the stack and is updated as functions are called and return.

The ESP register is used by the CPU to determine the location of the data on the stack, and it is also used by some instructions to push and pop data onto and off of the stack. In addition to ESP, the x86 architecture also includes a register called EBP (Extended Base Pointer), which is used to keep track of the start of the current function's stack frame and to provide access to function arguments and local variables. Together, ESP and EBP are used to manage the x86 stack, allowing the CPU to keep track of the current state of the program and to manage function calls and returns.

---

[push](https://github.com/DMonCityU/WikiTest/wiki/push)

[pop](https://github.com/DMonCityU/WikiTest/wiki/pop)

[ret](https://github.com/DMonCityU/WikiTest/wiki/ret)