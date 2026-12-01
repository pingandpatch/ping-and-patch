# Episode 6: Ports, TCP and UDP

## Script

What is a port, and what are T C P and U D P? An I P address finds the computer. A port finds the program. Think of the address as a building, and ports as numbered doors. Web uses 443, S S H uses 22, and Remote Desktop uses 3389. T C P is like a phone call. It connects first, then checks everything arrives. U D P is like a postcard. Fast, with no guarantee. Web pages use T C P. Video calls often use U D P. To see which doors are open, run netstat on Windows. Each listening line is a door waiting for visitors. On Linux, use S S with these letters. 80 443 22 3389 That's it for this episode. See you in the next one.

## Commands in this episode

```
netstat -an   (Windows)
ss -tuln   (Linux)
```

## Safety

Run scans and security tests only on your own lab machines.
