fclose() is a function in the C Standard Library that is used to close an open file stream. The function takes a pointer to a FILE structure as an argument and returns zero on success, or EOF on failure.

When a file stream is no longer needed, it is important to close it using fclose(). This frees up resources associated with the [file stream](https://github.com/DMonCityU/WikiTest/wiki/file-stream), such as [system file descriptors](https://github.com/DMonCityU/WikiTest/wiki/system-file-descriptors) and memory buffers, and ensures that any changes to the file are properly saved to disk.

Here is an example of how fclose() can be used in C:

#include <stdio.h>

int main(void)
{
    FILE *fp;

    fp = fopen("file.txt", "r");
    if (fp == NULL)
    {
        printf("Failed to open file\n");
        return 1;
    }

    // Read and process the file

    if (fclose(fp) != 0)
    {
        printf("Failed to close file\n");
        return 1;
    }

    return 0;
}

In this example, the file "file.txt" is opened for reading using [fopen](https://github.com/DMonCityU/WikiTest/wiki/fopen)(). If the file can be successfully opened, it is processed, and then closed using fclose(). If fclose() returns a non-zero value, an error has occurred and the program prints an error message.