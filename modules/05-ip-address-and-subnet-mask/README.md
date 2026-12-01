# Episode 5: IP address and subnet mask

## Script

What is an I P address, and what does the subnet mask do? An I P address identifies a computer on a network. Four numbers, each from zero to two fifty five. The subnet mask splits the address in two. The first part is the street, the network. The last part is the house, the computer. Same street means they can talk directly. On Windows, open network settings and choose manual I P. Give the first computer ten, and the second one eleven. On Linux, use the I P command. Check with I P config. Then ping the other computer. If you get a reply, the network is working. That's it for this episode. See you in the next one.

## Commands in this episode

```
ipconfig
ping 192.168.1.11
sudo ip addr add 192.168.1.10/24 dev eth0   (Linux)
```

## Safety

Run scans and security tests only on your own lab machines.
