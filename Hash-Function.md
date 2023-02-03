A hash function is a mathematical function that takes in an input (or "message") and returns a fixed-size string of characters, which is typically a "digest" that is unique to the unique values of the input. Hash functions are used for various purposes, including:

Data Integrity Verification: Hash functions can be used to verify the integrity of a message or a file by comparing the hash of the original data with the hash of the received data. If the hashes are the same, the data has not been altered in transit.

Password Hashing: Hash functions are often used to store passwords securely. Instead of storing the plaintext password, the hash of the password is stored in a database. When a user attempts to log in, the entered password is hashed and compared to the stored [hash](https://github.com/DMonCityU/WikiTest/wiki/hash). If the hashes match, the user is [authenticated](https://github.com/DMonCityU/WikiTest/wiki/Authentication).

Indexing Data: Hash functions can be used to index large amounts of data for efficient searching and retrieval.

Hash functions have several important properties, including deterministic output, meaning the same input will always produce the same output, and a small change in the input results in a significant and unpredictable change in the output. These properties make hash functions well-suited for use in cryptography and data structures such as hash tables.

Well-known examples of hash functions include [MD5](https://github.com/DMonCityU/WikiTest/wiki/MD5), [SHA-1](https://github.com/DMonCityU/WikiTest/wiki/SHA-1), [SHA-2](https://github.com/DMonCityU/WikiTest/wiki/SHA-2), and [SHA-3](https://github.com/DMonCityU/WikiTest/wiki/SHA-3).