pread64 is a [system call](https://github.com/DMonCityU/WikiTest/wiki/system-call) in Unix-like operating systems that reads data from a file descriptor (such as a file or network socket) at a specific offset without affecting the current file offset. It is similar to the read system call, but with the added ability to specify an offset. The pread64 function takes the following arguments:

[file descriptor](https://github.com/DMonCityU/WikiTest/wiki/file-descriptor)

[buffer](https://github.com/DMonCityU/WikiTest/wiki/buffer) to store the data read

number of bytes to read

offset from the beginning of the file

The pread64 system call returns the number of bytes read, which can be less than the number of bytes requested if the end of file is reached or if an error occurs.