A Pre-Shared Key (PSK) is a shared secret key used to establish a secure connection between two parties in a cryptographic system. It is a form of authentication that is used in many different types of systems, including wireless networks, VPNs, and other encrypted communication systems.

In a PSK system, both parties (typically a client and a server) share the same secret key, which is used to encrypt and decrypt data exchanged between them. The key is usually a random string of characters, chosen by one of the parties and then securely shared with the other party.

When a client attempts to connect to a server using a PSK, the server checks the validity of the key provided by the client. If the key matches the server's copy of the PSK, the connection is established and data can be exchanged securely. If the key does not match, the connection is rejected.

PSKs are often used in situations where it is impractical to use a more complex authentication mechanism, such as public key cryptography. For example, in a wireless network, all users may share a common PSK that is used to secure the network. This is often referred to as a "WPA-PSK" or "WPA2-PSK" network.

However, PSKs have some limitations and security risks. One of the main risks is that if the PSK is compromised or leaked, an attacker can use it to decrypt and intercept all communication between the parties. To mitigate this risk, PSKs should be changed periodically, and strong encryption methods should be used to protect the key during storage and transmission.