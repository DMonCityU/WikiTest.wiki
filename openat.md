openat is a system call in Unix-like operating systems. It is used to open a file relative to a directory file descriptor, rather than relative to the current working directory. The signature of the openat function is as follows:

int openat(int dirfd, const char *pathname, int flags, ... /* mode_t mode */);

The first argument, dirfd, is the directory file descriptor to use as the starting point for resolving the path pathname. The second argument, pathname, is the path of the file to be opened. The third argument, flags, specify how the file should be opened and can be any combination of O_RDONLY, O_WRONLY, O_RDWR, etc. The optional fourth argument, mode, is used to set permissions for the file if it is being created.

openat is useful in situations where the current working directory may not be known, or may change during the execution of a program. For example, it can be used to open files in a directory without changing the current working directory.