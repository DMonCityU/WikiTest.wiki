awk is a powerful text processing utility used in Unix-like systems. It operates on files and can perform actions based on specified conditions. The main usage of awk is to search and manipulate text, but it can also perform basic calculations. awk commands consist of a pattern followed by an action. The pattern is matched against the input data and if it is true, the action is performed. The syntax of an awk command is as follows:

awk '/pattern/ { action }' input_file

For example, the following awk command will print the second field of each line in a file where the first field is equal to "error":

awk '$1 == "error" { print $2 }' input_file