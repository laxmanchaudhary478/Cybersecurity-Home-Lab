# Used Commands

This folder contains Linux, Windows CMD, and PowerShell commands used during my Windows Server and Windows Client configuration lab.
ip addr (ip	Linux networking utility addr	Short for address; displays IP informatio)

hostname -I
What it does: Displays your Kali machine's IP address.

ip addr
What it does: Displays network interfaces and IP addresses.

ping -c 4 192.168.122.231
What it does: Sends four packets to Ubuntu to check connectivity.

ssh abinash1998@192.168.122.231
What it does: Remotely connects to your Ubuntu Server.

hostname
What it does: Displays the target computer's name.

nmap -sV 192.168.122.231
What it does:
- nmap – Scans network ports.
- -sV – Identifies running service versions.
- IP address – Your Ubuntu target.

nmap -p 22 --script ssh2-enum-algos 192.168.122.231
Command explanation:
- nmap – Network scanning tool.
- -p 22 – Scan SSH port.
- ssh2-enum-algos – Identify supported SSH algorithms.
- 192.168.122.231 – Your Ubuntu Server IP.

nmap -p 22 --script ssh-auth-methods 192.168.122.231
What this command does: Checks which SSH authentication methods the server offers, such as:
- Password authentication.
- Public key authentication.
This helps us understand how users can log in to the server.

nmap -sV -p 22 192.168.122.232
nmap	Network scanning tool
-sV	Detect service version
-p 22	Scan port 22 only
IP address	Your Ubuntu target

SSH Enumeration
Enumeration means collecting detailed information about a target system and its services.

nmap -p 22 --script ssh2-enum-algos 192.168.122.232
map	Network scanning tool
-p 22	Scan port 22
--script	Run an Nmap script
ssh2-enum-algos	Identify supported SSH algorithms
IP address	Ubuntu target





