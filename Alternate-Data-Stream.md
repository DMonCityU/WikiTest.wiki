An alternate data stream (ADS) is a feature of the [NTFS](https://github.com/DMonCityU/WikiTest/wiki/NTFS) file system that allows multiple data streams to be associated with a single file. Each stream is a separate data sequence that can contain information different from the main file's data. ADS can be used to store additional metadata, security information, or other data related to a file, while keeping it separate from the file's actual content. For example, the [Zone Identifier information](https://github.com/DMonCityU/WikiTest/wiki/Zone-Identifier-information) used by Internet Explorer to specify the security level of a file is stored as an ADS. In most cases, the presence of ADS is not visible in standard file explorer applications, and users may not be aware of the additional data associated with a file. However, ADS can be accessed and manipulated using specialized tools or programming interfaces.

---

What do you mean by "data stream" in the context of alternate data streams?

In the context of alternate data streams, a data stream refers to a separate data block stored within a file that can contain additional information or metadata that is separate from the main data of the file. Alternate data streams were introduced in the NTFS file system and allow multiple data streams to be associated with a single file, with each stream being accessed independently of the other streams and the main file data. These streams can be used for various purposes, including storing metadata, hidden data, or alternate versions of a file.

---

What streams do .exe files usually contain?

Typically, .exe files contain a single data stream, which is the main executable code of the program. This stream contains the instructions and data that are necessary for the program to run. Some .exe files may also contain additional data streams, but this is not typical and most .exe files only have one stream. The use of alternate data streams in .exe files is not common, as .exe files are typically self-contained executables that do not require additional data streams. However, in some cases, .exe files may contain alternate data streams for storing metadata or other information related to the program or its execution.

---

What streams do .docx files usually contain?

.docx files, which are Microsoft Word document files in the Office Open XML format, typically contain the following alternate data streams:

A primary data stream, which holds the main contents of the document, including text, images, and formatting information.

A "Thumbs.db" stream, which may be created by Windows to store thumbnail images of the document and its contents, when viewing the file in a folder with the "View as icons" option enabled.

A "Zone.Identifier" stream, which may be created by Windows when downloading the file from the Internet to indicate the security zone it came from (e.g., the Internet, a local network, or a trusted zone).