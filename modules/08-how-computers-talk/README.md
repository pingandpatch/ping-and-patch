# Episode 8: How two computers talk

## Script

How do two computers actually talk to each other? Plug in a cable and, surprisingly, nothing happens. They still don't know who, or where, the other one is. First, each computer gets an I P address, like a street address. When both share the same network, they can finally find each other. Next, one computer shouts: who has this address? The other replies with its hardware address. This is called A R P. Here is how to ping. Open Command Prompt on Windows, or Terminal on Linux and Mac. Type ping, a space, and the other computer's I P address. Press Enter. Replies with a time mean the connection works. Request timed out means something is wrong. Even with just two machines, switch the firewall on, and allow only what you need. That's it for this episode. See you in the next one.

## Commands in this episode

```
ping 192.168.1.11
arp -a
```

## Safety

Run scans and security tests only on your own lab machines.
