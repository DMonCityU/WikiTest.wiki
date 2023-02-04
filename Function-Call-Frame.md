A function call frame is a portion of memory that is used to store information about a [function call](https://github.com/DMonCityU/WikiTest/wiki/function-call) in a computer program. It is created when a function is called and contains the following information:

[Return address](https://github.com/DMonCityU/WikiTest/wiki/Return-address): The address of the next instruction to be executed after the function returns.

[Parameter](https://github.com/DMonCityU/WikiTest/wiki/Parameter)s: The values of the parameters that are passed to the function.

[Local variable](https://github.com/DMonCityU/WikiTest/wiki/Local-variable)s: Variables that are defined within the function and are used only within that function.

The function call frame is stored on the [stack](https://github.com/DMonCityU/WikiTest/wiki/stack), which is a region of memory that is used to store temporary data and information about function calls. When a function is called, a new function call frame is created and [pushed](https://github.com/DMonCityU/WikiTest/wiki/push) onto the top of the stack. When the function returns, its function call frame is [popped](https://github.com/DMonCityU/WikiTest/wiki/pop) from the stack, and the return address is used to determine where to resume execution.

The function call frame is an important part of the call stack, which is used to keep track of the current execution point in a program. The call stack is used by the operating system and the CPU to manage function calls, and it is an essential component of many programming languages and operating systems.