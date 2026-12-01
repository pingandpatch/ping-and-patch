# Stage 1: voice-over scripts (Episodes 1 to 15)

Voice: male (Kokoro am_michael). Captions are drawn on the videos. Watch order is the episode number.

## Episode 1: The hook: is your door open?

Attackers don't break in first. They knock on every door, to see which one is open. Here is a scan of an unprotected computer. Two doors are wide open. Now switch the firewall on, and scan again. The doors are shut. That is the power of one setting. In this series, you will learn how, step by step. From two computers, to a whole company network, and the cloud. Subscribe, so you don't miss an episode. Next, we build your own lab.

Reel description: Attackers knock on every door. See how one setting shuts them, and follow the series from two PCs to enterprise. Subscribe! #cybersecurity #networking #firewall
Follow @pingandpatch on Instagram. Code and notes: github.com/pingandpatch

## Episode 2: Build your lab with virtual machines

Want to practise networking, but you only have one computer? A virtual machine is a computer running inside your computer. So one laptop can become two, or even ten, computers. First, install VirtualBox. It is free. Second, create two machines, Windows or Ubuntu. Third, put both on the same internal network. Before you experiment, take a snapshot. If something breaks, restore it in seconds. That's it for this episode. See you in the next one.

Reel description: No second computer? Build a two-PC lab on one laptop with VirtualBox. #networking #homelab #virtualbox
Follow @pingandpatch on Instagram. Code and notes: github.com/pingandpatch

## Episode 3: Command line basics

Every networking tool starts in the command line. Here is how to use it. On Windows, press the Windows key, type c m d, and press Enter. On Linux, press Control, Alt and T. Three commands to start. Who am I shows who you are logged in as. I P config shows your address. And C D moves between folders. Commands that change the system need administrator rights. On Windows, right click and choose Run as administrator. On Linux, put sudo in front of the command. That's it for this episode. See you in the next one.

Reel description: Open a terminal, run whoami, ipconfig and cd, and learn what admin and sudo mean. #commandline #networking
Follow @pingandpatch on Instagram. Code and notes: github.com/pingandpatch

## Episode 4: Clients, servers, LAN and internet

Who asks, who answers, and what is a local network? A client is the device that asks. A server is the device that answers. Opening a website is a request, and the page is the response. Computers in one place, joined together, form a L A N. The router connects your L A N to the internet. Your own two computers are a tiny L A N. That's it for this episode. See you in the next one.

Reel description: Who asks, who answers, and what a LAN is. #networking #basics
Follow @pingandpatch on Instagram. Code and notes: github.com/pingandpatch

## Episode 5: IP address and subnet mask

What is an I P address, and what does the subnet mask do? An I P address identifies a computer on a network. Four numbers, each from zero to two fifty five. The subnet mask splits the address in two. The first part is the street, the network. The last part is the house, the computer. Same street means they can talk directly. On Windows, open network settings and choose manual I P. Give the first computer ten, and the second one eleven. On Linux, use the I P command. Check with I P config. Then ping the other computer. If you get a reply, the network is working. That's it for this episode. See you in the next one.

Reel description: IP addresses, the subnet mask, setting them on Windows and Linux, and testing with ping. #ipaddress #subnetting
Follow @pingandpatch on Instagram. Code and notes: github.com/pingandpatch

## Episode 6: Ports, TCP and UDP

What is a port, and what are T C P and U D P? An I P address finds the computer. A port finds the program. Think of the address as a building, and ports as numbered doors. Web uses 443, S S H uses 22, and Remote Desktop uses 3389. T C P is like a phone call. It connects first, then checks everything arrives. U D P is like a postcard. Fast, with no guarantee. Web pages use T C P. Video calls often use U D P. To see which doors are open, run netstat on Windows. Each listening line is a door waiting for visitors. On Linux, use S S with these letters. 80 443 22 3389 That's it for this episode. See you in the next one.

Reel description: What a port is, TCP vs UDP, and how to see open ports. #ports #tcp #udp
Follow @pingandpatch on Instagram. Code and notes: github.com/pingandpatch

## Episode 7: DNS: names to addresses

How does a website name become an address? People remember names. Computers need numbers. D N S is the phone book that turns names into addresses. Your computer asks a D N S server for the address. The server replies with the number. Then your computer connects to it. Test it with n s lookup. It shows the address D N S found. Here is a classic fault. Ping by number works, but ping by name fails. That means the problem is D N S, not your connection. That's it for this episode. See you in the next one.

Reel description: How DNS turns names into IP addresses, nslookup, and a classic DNS fault. #dns #networking
Follow @pingandpatch on Instagram. Code and notes: github.com/pingandpatch

## Episode 8: How two computers talk

How do two computers actually talk to each other? Plug in a cable and, surprisingly, nothing happens. They still don't know who, or where, the other one is. First, each computer gets an I P address, like a street address. When both share the same network, they can finally find each other. Next, one computer shouts: who has this address? The other replies with its hardware address. This is called A R P. Here is how to ping. Open Command Prompt on Windows, or Terminal on Linux and Mac. Type ping, a space, and the other computer's I P address. Press Enter. Replies with a time mean the connection works. Request timed out means something is wrong. Even with just two machines, switch the firewall on, and allow only what you need. That's it for this episode. See you in the next one.

Reel description: How two computers talk: IP addresses, ARP and ping, with the firewall switched on. #networking #ping #arp
Follow @pingandpatch on Instagram. Code and notes: github.com/pingandpatch

## Episode 9: Inside a packet

In the last episode, a packet travelled between two PCs. But what is actually inside it? Your data is wrapped in layers, like nested envelopes. First, the transport layer adds ports. Then the I P layer adds the source and destination addresses. Finally, Ethernet adds the hardware addresses for the next hop. Why two addresses? The I P address says where the data is finally going. The MAC address only says who gets it on the next hop. You can see all of this in Wireshark. Start a capture, and ping the other PC. First, an ARP request and reply. Then the ping packets. Here is the catch. ARP has no password. If a third device lies, and says, I am that address, the PC believes it. That is called ARP spoofing.  aa:10:01  →  Broadcast aa:10:02  →  aa:10:01 192.168.1.10  →  192.168.1.11 192.168.1.11  →  192.168.1.10 That's it for this episode. See you in the next one.

Reel description: What is really sent when two computers talk. #networking #packets
Follow @pingandpatch on Instagram. Code and notes: github.com/pingandpatch

## Episode 10: What is a firewall and how to switch it on

What is a firewall, and how do you switch it on? A firewall is a guard at your computer's door. It checks every connection trying to come in, or go out. Then it follows rules: allow this, block that. Each rule has three parts. Which direction, which port, and allow or block. For example: allow web browsing, and block remote desktop from outside. Anything without a rule is blocked by default. On Windows, open Windows Security, then Firewall and network protection. You will see three profiles: domain, private, and public. Make sure the firewall is switched on for each one. Prefer the command line? Open Command Prompt as administrator. Type this to switch the firewall on for every profile. And this to check that it worked. On Ubuntu and similar systems, use U F W, the uncomplicated firewall. Set the default to block incoming. Allow S S H first, or you could lock yourself out of a remote machine. Then switch it on, and check the status. Always test your firewall. From the other PC, scan a port that should be blocked. If it says filtered, the guard is working. That's it for this episode. See you in the next one.

Reel description: Windows settings, the netsh command, Linux ufw, and an nmap test. Scan only your own lab machines. #firewall #cybersecurity
Follow @pingandpatch on Instagram. Code and notes: github.com/pingandpatch

## Episode 11: Securing a single computer

Even one computer on a network can be attacked. So how do you protect it? Every service listens on a port. And every open port is a door. File sharing, remote desktop, a web server. Attackers scan for open doors first. The host firewall is your door guard. Turn it on, and allow only the ports you really use. Everything else stays closed. Next, patching. Software has bugs, and attackers use the published ones. Keep updates on, and remove software you do not use. And use least privilege. Work as a standard user, and only become administrator when you must. Then malware cannot change the whole system. In the lab, scan the port before and after the firewall. If the door closed, you did it right. That's it for this episode. See you in the next one.

Reel description: Open ports, firewall, patching and least privilege. #cybersecurity #hardening
Follow @pingandpatch on Instagram. Code and notes: github.com/pingandpatch

## Episode 12: Everyday security habits

Four simple habits stop most attacks. Habit one: long, unique passwords. Never reuse one password across sites. A password manager remembers them for you. Habit two: multi factor authentication. Even if your password leaks, the attacker still needs your phone. Habit three: install updates and keep backups. Follow the three, two, one rule. Three copies, on two kinds of storage, with one kept off site. Habit four: stop and think before you click. Check the sender, the urgency, and the link. If in doubt, don't click. Go to the site yourself. 3 2 1 That's it for this episode. See you in the next one.

Reel description: Passwords, MFA, updates and backups, and phishing. #cybersecurity #passwords #mfa
Follow @pingandpatch on Instagram. Code and notes: github.com/pingandpatch

## Episode 13: Encryption and HTTPS

Why does the padlock in your browser matter? Encryption scrambles data so only the right key can read it. Without the key, an attacker sees only gibberish. Plain H T T P is like a postcard. Anyone along the way can read it. H T T P S is a sealed envelope. Look for the padlock and https in the address bar. A certificate proves the site is who it claims to be. Then both sides agree a secret key, and everything is encrypted. That's it for this episode. See you in the next one.

Reel description: Why the padlock matters. #encryption #https #cybersecurity
Follow @pingandpatch on Instagram. Code and notes: github.com/pingandpatch

## Episode 14: Reading logs

When something goes wrong, where does your computer write down what happened? A log is your computer's diary. It records who did what, and when. On Windows, open Event Viewer, then Windows Logs, then Security. Event 4624 is a successful sign in. Event 4625 is a failed sign in. On Linux, read the authentication log. Many failed passwords from one address look like someone guessing. Three things worth checking first. Repeated failed sign ins. New accounts you did not create. And activity at odd hours. That's it for this episode. See you in the next one.

Reel description: Event Viewer, auth.log, and what to look for first. #logs #soc #cybersecurity
Follow @pingandpatch on Instagram. Code and notes: github.com/pingandpatch

## Episode 15: Monitoring and fixing two PCs, Stage 1 recap

The network is down, and you have to fix it. Where do you start? Use the ping ladder. Climb one step at a time. First, ping yourself. That tests your own network software. Then ping the other PC by I P. That tests the cable and your addresses. Then ping it by name. The first step that fails shows you the problem. Now match the symptom to the cause. No link light? Check the cable. Host unreachable? Check the I P address and subnet. Timed out, but the cable is fine? The firewall may be blocking pings. Four built-in tools cover most problems. I P config shows your address. A R P dash A shows who you have found. Net stat shows open ports. And Wireshark shows the packets themselves. That completes stage one. You can connect two computers, address them, watch how they find each other, protect them, and fix them.  ping 127.0.0.1 ping 192.168.1.11 ping pc2 No link light Host unreachable Request timed out ipconfig /all arp -a netstat -an Wireshark That's it for this episode. See you in the next one.

Reel description: The ping ladder, common faults, and a Stage 1 recap. Next: Stage 2, the switch. #troubleshooting #networking
Follow @pingandpatch on Instagram. Code and notes: github.com/pingandpatch
