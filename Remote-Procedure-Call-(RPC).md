Remote Procedure Call (RPC) is a technique used in distributed systems for [inter-process communication (IPC)](https://github.com/DMonCityU/WikiTest/wiki/inter-process-communication-(IPC)) between programs running on different computers or networked devices.

RPC allows a program to call a function or procedure in another address space without knowing the implementation details of how the function is actually carried out or where it resides in the network. Instead, the caller specifies the function name and its parameters, and the RPC system takes care of the details of locating and invoking the function on the remote system.

The RPC system typically uses a network protocol to transmit the function call and its arguments, and to receive the result back from the remote system. Examples of RPC protocols include [Remote Procedure Call Protocol (RPCP)](https://github.com/DMonCityU/WikiTest/wiki/Remote-Procedure-Call-Protocol-(RPCP)) and Common Object Request Broker Architecture (CORBA).

RPC enables developers to build distributed applications that are modular, scalable, and easy to maintain. It is widely used in client-server systems, middleware, and web services.