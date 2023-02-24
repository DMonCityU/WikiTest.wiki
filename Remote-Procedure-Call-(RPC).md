Remote Procedure Call (RPC) is a technique used in distributed systems for [inter-process communication (IPC)](https://github.com/DMonCityU/WikiTest/wiki/inter-process-communication-(IPC)) between programs running on different computers or networked devices.

RPC allows a program to call a function or procedure in another address space without knowing the implementation details of how the function is actually carried out or where it resides in the network. Instead, the caller specifies the function name and its parameters, and the RPC system takes care of the details of locating and invoking the function on the remote system.

The RPC system typically uses a network protocol to transmit the function call and its arguments, and to receive the result back from the remote system. Examples of RPC protocols include [Remote Procedure Call Protocol (RPCP)](https://github.com/DMonCityU/WikiTest/wiki/Remote-Procedure-Call-Protocol-(RPCP)) and Common Object Request Broker Architecture (CORBA).

RPC enables developers to build distributed applications that are modular, scalable, and easy to maintain. It is widely used in client-server systems, middleware, and web services.

---

Is this related to [web API](https://github.com/DMonCityU/WikiTest/wiki/web-API)'s? If so, how?

Yes, Remote Procedure Call (RPC) is related to web APIs. In fact, web APIs are a type of RPC system that is designed to work over the web.

Web APIs use the HTTP protocol to transport data between the client and the server. The client sends a request to the server in the form of an HTTP request, specifying the operation to be performed and any necessary parameters. The server processes the request and sends a response back to the client in the form of an [HTTP](https://github.com/DMonCityU/WikiTest/wiki/HTTP) response, typically in [JSON](https://github.com/DMonCityU/WikiTest/wiki/JSON) or [XML](https://github.com/DMonCityU/WikiTest/wiki/XML) format.

Like RPC, web APIs provide a way for applications to communicate with each other across different systems and platforms. However, web APIs are designed specifically for the web, and they typically have a more RESTful architecture, which emphasizes statelessness, resource-based design, and uniform interfaces.

In summary, web APIs are a type of RPC system that is designed for the web, and they use the HTTP protocol to transport data between the client and server.