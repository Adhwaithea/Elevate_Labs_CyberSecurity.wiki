
Steps:
----------------
1.Scaning the ip-range of my network.

Starting Nmap 7.98 ( https://nmap.org ) at 2025-11-13 15:14 +0530
Nmap scan report for 192.168.xx.x
Host is up.
Nmap done: 256 IP addresses (1 host up) scanned in 11.46 seconds

2.Scanning the Open ports on the network.

Starting Nmap 7.98 ( https://nmap.org ) at 2025-11-13 15:15 +0530
Nmap scan report for 192.168.xx.x
Host is up (0.000071s latency).
Not shown: 996 closed tcp ports (reset)
PORT     STATE SERVICE
135/tcp  open  msrpc
139/tcp  open  netbios-ssn
445/tcp  open  microsoft-ds
2869/tcp open  icslap

Nmap done: 256 IP addresses (1 host up) scanned in 11.60 seconds
________________________________________________________________________________________

Common Services running on these ports: 
 
 Port No.   Protocol	   Service		                  Description
----------------------------------------------------------------------------------------------------------------------

1.135	       TCP       Remote Procedure Call           Manages communication between processes

2.139	       TCP       NetBIOS Session Service         Legacy session service for file and printer sharing

3.445	       TCP       SMB (Server Message Block)      Used for file sharing and printer sharing (Microsoft-DS)
