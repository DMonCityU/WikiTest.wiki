The System Service Dispatch Table (SSDT) is a data structure in a Microsoft Windows operating system that contains pointers to the functions that implement system services, such as memory allocation, file I/O, and process creation.

The SSDT is used by the operating system to dispatch [system calls](https://github.com/DMonCityU/WikiTest/wiki/system-call) made by applications and other user-level programs. When a program makes a system call, it invokes a software interrupt, which transfers control to the operating system. The operating system then uses the SSDT to determine the appropriate function to handle the system call, and executes that function to fulfill the request.

The SSDT is an important component of the Windows operating system, as it provides a centralized and standardized way for programs to access system services. By using the SSDT, programs can rely on well-defined system interfaces and are less likely to be affected by changes to the operating system.

However, the SSDT can also be a target for malicious software, such as [rootkits](https://github.com/DMonCityU/WikiTest/wiki/rootkit) and [viruses](https://github.com/DMonCityU/WikiTest/wiki/virus), which can modify the [pointers](https://github.com/DMonCityU/WikiTest/wiki/pointer) in the SSDT to redirect system calls to malicious code. This can allow the attacker to gain control over the system and steal sensitive information, or perform other malicious actions. To prevent such attacks, security researchers and practitioners often focus on techniques for detecting and removing malicious modifications to the SSDT.

---

The System Service Descriptor Table (SSDT) and the System Service Dispatch Table (SSDT) are both tables used by the Windows operating system to handle system calls from user-mode applications, but they serve slightly different purposes.

The System Service Descriptor Table (SSDT) is a table of function pointers that contains the addresses of kernel functions that are used to handle system calls. When an application makes a system call, the operating system looks up the address of the appropriate kernel function in the SSDT and transfers control to that function.

The System Service Descriptor Table (SSDT) is used primarily by the Windows kernel to handle system calls, and is not intended to be modified by third-party software.

On the other hand, the System Service Dispatch Table (SSDT) is a table used by Windows driver developers to provide a mapping between a driver's dispatch function and the corresponding system service routine in the kernel. When a driver calls a system service routine, the operating system uses the SSDT to determine which dispatch function should be called to handle the request.

The System Service Dispatch Table (SSDT) is part of the Windows Driver Kit (WDK) and is intended to be modified by driver developers to support custom system services. However, modifying the SSDT can have security implications, and should only be done with care and proper authorization.