strace is a Linux utility that is used to trace system calls and signals. It runs a specified command and monitors the system calls and signals it makes, printing a trace of each one to standard error. This is useful for debugging, understanding how a program works, and identifying any issues that may be causing it to behave unexpectedly.


strace ./hello

[execve](https://github.com/DMonCityU/WikiTest/wiki/execve)("./hello", ["./hello"], 0x7ffdbc179ae0 /* 20 vars */) = 0

[brk](https://github.com/DMonCityU/WikiTest/wiki/brk)(NULL) 
                              = 0x561308b3e000

[arch_prctl](https://github.com/DMonCityU/WikiTest/wiki/arch_prctl)(0x3001 /* ARCH_??? */, 0x7ffdf4ef8700) = -1 EINVAL (Invalid argument)

[access](https://github.com/DMonCityU/WikiTest/wiki/access)("/etc/ld.so.preload", R_OK)      = -1 ENOENT (No such file or directory)

[openat](https://github.com/DMonCityU/WikiTest/wiki/openat)(AT_FDCWD, "/etc/ld.so.cache", O_RDONLY|O_CLOEXEC) = 3

[fstat](https://github.com/DMonCityU/WikiTest/wiki/fstat)(3, {st_mode=S_IFREG|0644, st_size=30025, ...}) = 0

[mmap](https://github.com/DMonCityU/WikiTest/wiki/mmap)(NULL, 30025, PROT_READ, MAP_PRIVATE, 3, 0) = 0x7fa59bfd1000
close(3)                                = 0

openat(AT_FDCWD, "/lib/x86_64-linux-gnu/libc.so.6", O_RDONLY|O_CLOEXEC) = 3

[read](https://github.com/DMonCityU/WikiTest/wiki/read)(3, "\177ELF\2\1\1\3\0\0\0\0\0\0\0\0\3\0>\0\1\0\0\0\300A\2\0\0\0\0\0"..., 832) = 832

[pread64](https://github.com/DMonCityU/WikiTest/wiki/pread64)(3, "\6\0\0\0\4\0\0\0@\0\0\0\0\0\0\0@\0\0\0\0\0\0\0@\0\0\0\0\0\0\0"..., 784, 64) = 784

pread64(3, "\4\0\0\0\20\0\0\0\5\0\0\0GNU\0\2\0\0\300\4\0\0\0\3\0\0\0\0\0\0\0", 32, 848) = 32

pread64(3, "\4\0\0\0\24\0\0\0\3\0\0\0GNU\0\30x\346\264ur\f|Q\226\236i\253-'o"..., 68, 880) = 68

fstat(3, {st_mode=S_IFREG|0755, st_size=2029592, ...}) = 0

mmap(NULL, 8192, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x7fa59bfcf000

pread64(3, "\6\0\0\0\4\0\0\0@\0\0\0\0\0\0\0@\0\0\0\0\0\0\0@\0\0\0\0\0\0\0"..., 784, 64) = 784

pread64(3, "\4\0\0\0\20\0\0\0\5\0\0\0GNU\0\2\0\0\300\4\0\0\0\3\0\0\0\0\0\0\0", 32, 848) = 32

pread64(3, "\4\0\0\0\24\0\0\0\3\0\0\0GNU\0\30x\346\264ur\f|Q\226\236i\253-'o"..., 68, 880) = 68

mmap(NULL, 2037344, PROT_READ, MAP_PRIVATE|MAP_DENYWRITE, 3, 0) = 0x7fa59bddd000

mmap(0x7fa59bdff000, 1540096, PROT_READ|PROT_EXEC, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x22000) = 0x7fa59bdff000

mmap(0x7fa59bf77000, 319488, PROT_READ, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x19a000) = 0x7fa59bf77000

mmap(0x7fa59bfc5000, 24576, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x1e7000) = 0x7fa59bfc5000

mmap(0x7fa59bfcb000, 13920, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_FIXED|MAP_ANONYMOUS, -1, 0) = 0x7fa59bfcb000
close(3)                                = 0

arch_prctl(ARCH_SET_FS, 0x7fa59bfd0540) = 0

mprotect(0x7fa59bfc5000, 16384, PROT_READ) = 0

mprotect(0x561306cce000, 4096, PROT_READ) = 0

mprotect(0x7fa59c006000, 4096, PROT_READ) = 0

[munmap](https://github.com/DMonCityU/WikiTest/wiki/munmap)(0x7fa59bfd1000, 30025)           = 0

fstat(1, {st_mode=S_IFCHR|0620, st_rdev=makedev(0x88, 0), ...}) = 0

brk(NULL)                               = 0x561308b3e000

brk(0x561308b5f000)                     = 0x561308b5f000

[write](https://github.com/DMonCityU/WikiTest/wiki/write)(1, "hello world!\n", 13hello world!
)          = 13

[exit_group](https://github.com/DMonCityU/WikiTest/wiki/exit_group)(13)                          = ?

+++ exited with 13 +++

This output shows the system calls that are executed when you run the "./hello" program on your system using the "strace" utility.

The first system call is "execve", which is used to execute the specified file ("./hello"). The subsequent calls are related to loading shared libraries, setting up memory maps, and setting the architecture-specific fs register to point to the thread-local storage.

"strace" is a debugging tool that traces system calls and signals. It shows how a process interacts with the operating system by printing out each system call along with its arguments and return values.