A Virtual Function Table (VFT) is a data structure used in object-oriented programming languages, such as C++. It is a table of function pointers that is associated with a class, and it provides a way to access the virtual functions of an object.

In C++, a virtual function is a member function of a class that can be overridden by derived classes. The VFT provides a mechanism for the program to dynamically dispatch calls to the correct implementation of a virtual function, based on the type of the object being referred to.

When a class has one or more virtual functions, the compiler generates a VFT for the class. Each object of the class has a pointer to its class's VFT, and the VFT contains pointers to the implementation of the virtual functions for that class. When a virtual function is called, the program looks up the implementation of the function in the object's VFT, and the call is dispatched to that implementation.

The use of a VFT allows for [dynamic polymorphism](https://github.com/DMonCityU/WikiTest/wiki/dynamic-polymorphism), where a single function call can be dispatched to different implementations, depending on the type of the object being referred to. This is one of the key features of object-oriented programming and enables the creation of flexible and extensible software systems.

In summary, a Virtual Function Table (VFT) is a data structure used in C++ and other object-oriented programming languages to support dynamic polymorphism and dynamic dispatch of virtual function calls.