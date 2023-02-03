uniq is a Unix command-line utility that is used to eliminate duplicate lines from a sorted text file. The uniq command compares adjacent lines in a file and removes duplicates, leaving only one instance of each unique line. The output of uniq is written to the standard output.

uniq operates on a sorted file and assumes that duplicate lines are adjacent. If the input file is not sorted, the sort command can be used to sort the file before processing it with uniq.

uniq has several options, including -c, which adds a count of the number of times each unique line appears in the file, and -d, which only outputs the duplicate lines. The uniq command is often used in combination with other commands, such as sort and grep, to manipulate and analyze data.