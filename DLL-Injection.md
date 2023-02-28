DLL injection is a technique used in software development, debugging, and some malicious activities to inject a dynamic-link library (DLL) into the address space of a running process. DLLs are libraries of code and data that can be used by multiple programs simultaneously, and they are loaded into the memory space of a process when the program starts.

In DLL injection, a DLL is loaded into a process after it has already started running. This can be done by writing a custom program or by using a third-party tool. Once the DLL is loaded, it can intercept function calls and modify the behavior of the program.

DLL injection can be used for legitimate purposes, such as debugging or adding functionality to a program. However, it can also be used for malicious purposes, such as injecting malware into a process or stealing data. Because of this, DLL injection is considered a security risk, and some anti-malware software and operating systems have protections in place to prevent it.

It is important to note that DLL injection can be used both for good and bad purposes, and it is not inherently malicious. However, like any powerful tool, it can be misused and cause harm.

---

How is DLL Injection used by [rootkits](https://github.com/DMonCityU/WikiTest/wiki/rootkit)?

DLL injection is commonly used by rootkits to gain control over a system and hide their presence from the operating system and other security tools. Rootkits are types of malware that are designed to allow an attacker to maintain persistent access to a compromised system while remaining undetected.

To achieve this goal, rootkits use various techniques, including DLL injection, to gain access to a system and hide their presence. The rootkit may inject a DLL into a legitimate process, such as Explorer.exe or a system service, to hide its files, registry keys, or network connections. This can be done by modifying the process's import address table (IAT) or function table (FT), which specifies the location of the DLL's functions in memory.

Once the DLL is injected, it can be used to intercept system calls, such as file or network I/O, and modify their behavior to hide the rootkit's activities. Additionally, the DLL can be used to communicate with a command and control (C&C) server to receive instructions and update its code or configuration.

Because DLL injection allows a rootkit to hide its presence and evade detection, it is a common technique used by advanced persistent threats (APTs) and other sophisticated attackers. To defend against DLL injection, security tools may use various techniques, including kernel patch protection, code signing, and memory protection, to prevent unauthorized changes to the system and detect malicious activity.