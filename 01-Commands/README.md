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

Next exercise – SSH Host Key Enumeration

nmap -p 22 --script ssh-hostkey 192.168.122.232
What does it do?
It collects SSH public host keys and their fingerprints.

to ubuntu aerver
sudo ls -l /etc/ssh/ssh_host_*.pubStep 2 – Investigate SSH logs
What does this command do?
- sudo – Runs the command with administrator privileges.
- ls – Lists files.
- /etc/ssh/ – SSH configuration directory.
- *.pub – Finds public SSH host-key

Next exercise – Generate SSH fingerprints
for key in /etc/ssh/ssh_host_*.pub; do ssh-keygen -lf "$key"; done
Command	Meaning
for key in-Starts a loop
/etc/ssh/-SSH configuration directory
ssh_host_*.pub-Selects all public SSH host keys
do-Starts the loop action
ssh-keygen-SSH key management tool
-l-Displays the fingerprint
-f	-Specifies a key file
"""$key"""	-Uses the current key filename
done	-Ends the loop

ssh-keyscan -t ed25519 192.168.122.232 2>/dev/null | ssh-keygen -lf -
Purpose: Retrieve the Ubuntu Server's ED25519 public key remotely and calculate its fingerprint.

Next Exercise SSH Authentication and Login Testing
Step 1 – Connect to Ubuntu Server
ssh abinash1998@192.168.122.231
Then run following commands
whoami
hostnameStep 2 – Investigate SSH logs
echo "$SSH_CONNECTION"  

(What does SSH_CONNECTION show?)
It displays four values:
1. Client IP address (Kali).
2. Client port.
3. Server IP address (Ubuntu).
4. Server SSH port (normally 22).

Step 2 – Investigate SSH logs
On Ubuntu Server, run:
sudo journalctl -u ssh -n 20 --no-pager
Explanation:
Command	Meaning
sudo	Run with administrator privileges
journalctl	View system logs
-u ssh	Filter SSH service logs
-n 20	Display last 20 entries
--no-pager	Display directly in terminal

Next exercise – Identify successful and failed SSH logins
On your Ubuntu Server, run:
sudo journalctl -u ssh --since today --no-pager | grep -E 'Accepted|Failed|Invalid user'
What this command does:
- journalctl – Reads system logs.
- -u ssh – Filters SSH logs.
- --since today – Shows today's events.
- grep – Filters specific authentication events.
- Accepted – Successful login.
- Failed – Failed authentication.
- Invalid user – Attempt to log in with an unknown username.

sudo ss -lntp | grep ':22'
run this to ubuntu server
sudo	Runs the command with administrator privileges.
ss	Displays network socket information.
-l	Shows listening sockets.
-n	Displays numerical IP addresses and port numbers.
-t	Displays TCP connections only.
-p	Displays the process using the socket.
\|	Sends the output to another command.
grep ':22'	Filters results containing port 22.

Monitor active SSH connections
ssh abinash1998@192.168.122.231
On the Ubuntu VM's own console, run:
sudo ss -tnp state established '( sport = :22 )'
result will be something like
Recv-Q Send-Q Local Address:Port       Peer Address:Port
0      0      192.168.122.231:22       192.168.122.146:52878
meaning
Recv-Q 0	No data currently waiting in the receive queue.
Send-Q 0	No data currently waiting in the send queue.
192.168.122.231	Ubuntu Server IP address.
:22	Ubuntu SSH port.
192.168.122.146	Kali Linux IP address.
:52878	Temporary source port selected by Kali.

Observe SSH disconnection
on kali run 
exit
and ubuntu run same command again
sudo ss -tnp state established '( sport = :22 )'
result
Recv-Q  Send-Q  Local Address:Port  Peer Address:Port  Process
What does this mean?
- Kali disconnected from Ubuntu.
- No established SSH connection matching the filter remains.
- Your SSH service can still be running and listening on port 22.

Capture SSH network traffic using tcpdump
Step 1 – Open Kali Linux terminal
sudo tcpdump -i any -nn host 192.168.122.231 and tcp port 22
meaning
tcpdump	Network packet capture tool
-i any	Capture on all available interfaces
-nn	Don't resolve IP addresses or port names
host	Filter traffic involving this IP
tcp port 22	Capture SSH TCP traffic

Step-2 Generate SSH traffic
Keep the first Kali terminal running.
Open a second Kali terminal and execute:
ssh abinash1998@192.168.122.231
Enter your Ubuntu password, then disconnect:
exit 
Step 3 – Stop the capture
Return to your first Kali terminal and press:
Ctrl + C

Next exercise: Save and inspect SSH traffic
in first kali terminal run
sudo tcpdump -i eth0 -nn -s 0 -w ssh-session.pcap 'host 192.168.122.50 and port 22'
meaning
sudo	Run with administrator privileges
tcpdump	Capture network packets
-i eth0	Listen on network interface eth0
-nn	Don't resolve IP addresses or port numbers into names
-s 0	Capture the full packet
-w	Write captured packets to a file
ssh-session.pcap	Name of the capture file
host 192.168.122.231	Capture traffic involving Ubuntu Server
port 22	Capture SSH traffic

Connect to Ubuntu Server in next terminal then run
ssh abinash1998@192.168.122.50
to generate some traffic run
whoami
hostname
ip addr
ls
date
exit
Stop packet capture
return to terminal 1 then press control+c
Verify your PCAP file run 
ls -lh ssh-session.pcap
meaning
- ls = List files.
- -l = Detailed information.
- -h = Human-readable file size.

tcpdump -nn -r ssh-session.pcap
meaning
- -r = Read packets from a saved file.
- -nn = Display numeric IP addresses and ports.

Inspect TCP flags
tcpdump -nn -r ssh-session.pcap -v
meaning
[S]	SYN – starts connection
[S.]	SYN-ACK – server responds
[.]	ACK – acknowledges data
[P.]	PUSH + ACK – carries data
[F.]	FIN + ACK – closes connection

Count captured packets
tcpdump -nn -r ssh-session.pcap | wc -l
wc -l counts the number of packet lines displayed.

Check SSH connection details
tcpdump -nn -r ssh-session.pcap 'tcp[tcpflags] & (tcp-syn|tcp-fin) != 0'
meaning
tcpdump	Packet analysis tool
-nn	Display numeric addresses and ports
-r	Read saved PCAP file
tcp[tcpflags]	Examine TCP flags
& tcp-syn	Check whether SYN is set
!= 0	Display packets where SYN is present

Identify the complete TCP handshake
tcpdump -nn -r ssh-session.pcap 'tcp port 22'
meaning
tcpdump	Network packet capture and analysis tool
-nn	Do not resolve IP addresses or port numbers into names
-r	Read packets from an existing capture file
ssh-session.pcap	Your saved packet capture file
tcp	Filter for TCP protocol
port 22	Filter for SSH port 22

Next exercise: Inspect SSH encryption




