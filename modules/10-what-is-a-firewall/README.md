# Episode 10: What is a firewall and how to switch it on

## Script

What is a firewall, and how do you switch it on? A firewall is a guard at your computer's door. It checks every connection trying to come in, or go out. Then it follows rules: allow this, block that. Each rule has three parts. Which direction, which port, and allow or block. For example: allow web browsing, and block remote desktop from outside. Anything without a rule is blocked by default. On Windows, open Windows Security, then Firewall and network protection. You will see three profiles: domain, private, and public. Make sure the firewall is switched on for each one. Prefer the command line? Open Command Prompt as administrator. Type this to switch the firewall on for every profile. And this to check that it worked. On Ubuntu and similar systems, use U F W, the uncomplicated firewall. Set the default to block incoming. Allow S S H first, or you could lock yourself out of a remote machine. Then switch it on, and check the status. Always test your firewall. From the other PC, scan a port that should be blocked. If it says filtered, the guard is working. That's it for this episode. See you in the next one.

## Commands in this episode

```
netsh advfirewall set allprofiles state on
netsh advfirewall show allprofiles state
sudo ufw default deny incoming
sudo ufw allow 22/tcp
sudo ufw enable
sudo ufw status
nmap -p 3389 192.168.1.11
```

## Safety

Run scans and security tests only on your own lab machines.
