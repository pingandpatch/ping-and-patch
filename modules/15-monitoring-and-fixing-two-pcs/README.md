# Episode 15: Monitoring and fixing two PCs, Stage 1 recap

## Script

The network is down, and you have to fix it. Where do you start? Use the ping ladder. Climb one step at a time. First, ping yourself. That tests your own network software. Then ping the other PC by I P. That tests the cable and your addresses. Then ping it by name. The first step that fails shows you the problem. Now match the symptom to the cause. No link light? Check the cable. Host unreachable? Check the I P address and subnet. Timed out, but the cable is fine? The firewall may be blocking pings. Four built-in tools cover most problems. I P config shows your address. A R P dash A shows who you have found. Net stat shows open ports. And Wireshark shows the packets themselves. That completes stage one. You can connect two computers, address them, watch how they find each other, protect them, and fix them.  ping 127.0.0.1 ping 192.168.1.11 ping pc2 No link light Host unreachable Request timed out ipconfig /all arp -a netstat -an Wireshark That's it for this episode. See you in the next one.

## Commands in this episode

```
ping 127.0.0.1
ping <your own IP>
ping <other PC>
```

## Safety

Run scans and security tests only on your own lab machines.
