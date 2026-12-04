Day 05 – TCP, UDP, Ports and Protocols 🌐

Topics Learned

1. What is TCP?

TCP (Transmission Control Protocol) is used to send data reliably between devices.

- Ensures data is delivered correctly.
- Checks for missing data.
- Maintains the correct order of data.

Example: Web browsing and file transfers.

2. What is UDP?

UDP (User Datagram Protocol) sends data without establishing a connection.

- Faster than TCP in many situations.
- Does not guarantee delivery.
- Useful for real-time communication.

Example: Online gaming and video calls.

3. TCP vs UDP

TCP| UDP
Connection-oriented| Connectionless
Reliable delivery| No delivery guarantee
Generally slower| Generally faster
Maintains data order| No order guarantee

4. What is a Port Number?

A port number helps identify which application or service should receive network data on a device.

Common port numbers:

Port| Protocol / Service
20, 21| FTP
22| SSH
23| Telnet
25| SMTP
53| DNS
80| HTTP
443| HTTPS

5. What is a Network Protocol?

A network protocol is a set of rules that allows devices to communicate with each other.

Examples:

- HTTP – Used for web communication.
- HTTPS – Secure web communication.
- FTP – Used for file transfer.
- DNS – Converts domain names into IP addresses.
- SSH – Provides secure remote access.

Practical Commands

netstat -an

Displays active network connections and listening ports.

netstat -ano

Displays connections with their process IDs (PID).

What I Learned

- Understood TCP and UDP.
- Learned the difference between both protocols.
- Understood the purpose of port numbers.
- Learned common network ports and protocols.
- Practised using the netstat command.
