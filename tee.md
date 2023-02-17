tee is a command-line utility in Unix-like operating systems that allows users to read from standard input and write to standard output and files simultaneously. The name comes from the T-splitter used in plumbing, which splits one pipeline into two.

For example, you can use the tee command to take the output of a command and write it to a file, while also displaying the output on the screen. The basic syntax for using tee is:

command | tee filename

This will take the output of command and write it to filename, while also displaying the output on the screen. You can also append the output to an existing file by using the -a flag, like this:

command | tee -a filename

There are also other options available to tee, such as redirecting standard error to a file or specifying a buffer size.