# Elevate-Lab-Task-1
From the Elevate Lab Task 1 i learned that How to Scan Network ip which you are connected after finding that using the NMAP tool or wireshark for finding open ports Like TCP ports which hackers used to get the access through thats ports.It helps me to  clearing the Networking basics 
Below is the My practical Result
C. Administrator: Command Prompt
Host is up (0.00030s latency).
Not shown: 997 closed tcp ports (reset)
PORT STATE SERVICE
135/tcp open msrpc
139/tcp open
445/tcp open
netbios-ssn
microsoft-ds?
VERSION
Microsoft Windows RPC
Microsoft Windows netbios-ssn
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
Service detection performed. Please report any incorrect results at https://nmap.org/submit/.
Nmap done: 1 IP address (1 host up) scanned in 7.51 seconds
C:\Windows\System32>tcp.flags.syn==1
'tcp.flags.syn' is not recognized as an internal or external command, operable program or batch file.
C:\Windows\System32>tcp.flags.syn==1 && ....
'tcp.flags.syn' is not recognized as an internal or external command, operable program or batch file.
C:\Windows\System32>nmap -sS -SV 192.168.0.0/24 -oN scan.txt -ox scan.xml Starting Nmap 7.993 (https://nmap.org) at 2026-12-10 19:45 +0530
Nmap scan report for 192.168.0.1
Host is up (0.0049s latency).
Not shown: 996 closed tcp ports (reset)
PORT
22/tcp
STATE SERVICE VERSION
open ssh
53/tcp 80/tcp open http
Dropbear sshd 2012.55 (protocol 2.0)
open tcpwrapped
TP-LINK TD-W8968 http admin
Portable SDK for UPnP devices 1.6.19 (Linux 2.6.36; UPnP 1.0)
1900/tcp open upnp
MAC Address: 0C:80:63:61:A0:40 (TP-Link Technologies)
Service Info: OS: Linux; Device: WAP; CPE: cpe:/o: linux: linux_kernel, cpe:/h:tp-link:td-w8968, cpe:/o: linux: linux_kernel: 2.6.36
Nmap scan report for 192.168.0.101
Host is up (0.098s latency).
Not shown: 999 filtered tcp ports (no-response)
PORT
STATE SERVICE VERSION
2869/tcp open http Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
MAC Address: 52:7E:37:7D:D9:67 (Unknown)
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
Nmap scan report for 192.168.0.102
Host is up (0.0011s latency).
Not shown: 997 closed tcp ports (reset)
PORT STATE SERVICE
135/tcp open msrpc
139/tcp open netbios-ssn
445/tcp open microsoft-ds?
VERSION
Microsoft Windows RPC
Microsoft Windows netbios-ssn
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
Service detection performed. Please report any incorrect results at https://nmap.org/submit/.
Nmap done: 256 IP addresses (3 hosts up) scanned in 92.07 seconds
o
X
