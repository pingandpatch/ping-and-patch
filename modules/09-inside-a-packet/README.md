# Episode 9: Inside a packet

## Script

In the last episode, a packet travelled between two PCs. But what is actually inside it? Your data is wrapped in layers, like nested envelopes. First, the transport layer adds ports. Then the I P layer adds the source and destination addresses. Finally, Ethernet adds the hardware addresses for the next hop. Why two addresses? The I P address says where the data is finally going. The MAC address only says who gets it on the next hop. You can see all of this in Wireshark. Start a capture, and ping the other PC. First, an ARP request and reply. Then the ping packets. Here is the catch. ARP has no password. If a third device lies, and says, I am that address, the PC believes it. That is called ARP spoofing.  aa:10:01  →  Broadcast aa:10:02  →  aa:10:01 192.168.1.10  →  192.168.1.11 192.168.1.11  →  192.168.1.10 That's it for this episode. See you in the next one.

## Safety

Run scans and security tests only on your own lab machines.
