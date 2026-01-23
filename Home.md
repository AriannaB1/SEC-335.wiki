Welcome to the SEC-335 wiki!

# SEC-335 Notes

Definition of Pen testing - defined as a legal and authorized attempt to locate and successfully exploit computer systems for the purpose of making those systems more secure

## Types of Security Assessments
* Vulnerability scanning/assessment
* Identifies potential vulnerabilities
* Identify and fix potential vulnerabilities
* Penetration testing
* Identifies and exploits vulnerabilities to verify 
* Identify and fix proven vulnerabilities
* Not trying to evade detection 
* Red teaming
* Attempts to emulate a specific adversary/threats

## Transparent vs Opaque Box Testing

### Transparent Box
* AKA white box, open box
* Testers have knowledge of target systems/networks
* Work with and/or get documentation from system administrators 

### Opaque Box
* AKA black box, closed box
* Tests have no knowledge of target systems/networks 
* Simulate what an attacker would do

## Phases of Pen Testing

### Reconnaissance
* Identify potential targets
* No integration with environment yet!	

### Scanning
* Scan for live hosts (web applications, databases, etc.)
* Identify potential vulnerabilities (misconfigurations, missing patches, password spraying)

### Exploitation
* Attempt to exploit vulnerabilities found in scanning phase

### Post-exploitation and maintaining access
* Maintain persistence, pivot, escalate privileges

### Reporting
* Difference between attackers and testers!

# Reconnaissance

### Active vs passive recon
* Passive - open-source intelligence (OSINT), publicly available information 
* Active - interacting directly with the target - Need permission if going beyond public access

### Goals of recon
* Network information 
* Systems
* Web applications
* Security tools
* People
* partners

# Active Recon/Scanning
## Scanning goals
### Looking for specific systems and applications to target
* Finding live hosts 
    * ICMP and/or TCP/UDP network scans
* Finding open ports on live hosts
    * TCP/UDP port scans
* Gather information about firewalls and IDS/IPS
    * Examining results and output from scanning tools

### Finding Live Hosts
* ICMP - internet control messaging protocol 
    * Layer 4 - carried over IP at layer 3
    * Health and maintenance protocol
    * Not intended to carry user data, just system messages
* Ping is the most directly used ICMP command

# Ping Sweep
### Scanning method using ICMP to look for live shots across entire networks
* Pros 
    * Simple and can be an effective first pass to enumerate live hosts
* Cons
    * Noisy and can be obvious to system defenders
    * Many network security devices block ICMP
    * Not all systems respond to an echo request 

# TCP/UDP Scanning

### How do you find live hosts if ICMP is blocked? - TCP or UDP!
* Pros
    * Can be more reliable and may be less noisy if you target specific well known TCP/UDP ports
* Cons
    * Can be slow, especially if you are testing a lot of TCP/UDP ports

NMAP is the most widely used tool

# NMAP
### Nmap can potentially determine
    * The computers that are active on the target network
    * Listening ports
    * What service is running on those ports
    * system
    * User credentials

## NMAP default scan
### Nmap does discovery with
    * An ICMP echo request
    * A tcp syn packet to port 443
    * A tcp ack packet to port 80
    * And an ICMP timestamp request
* Then performs a 1000 port scan
    * Nmap has an option to do host discovery without a fill port scan
        * -sn will only send pings and a few tcp packets to try and determine if a host is available
* -sS Syn Scan
* -T3 Normal timing
* Standard output (to monitor)
* Simple port mapping to a list of services
    * Nmap-services

# NMAP SYN Scan

### -sS SYN Scan
* Default scan option used when no scan option is defined 
* Can be intentionally initiated when the -sS option is set
* This scan initiates a TCP connection with the target but never completes the three-way handshake
* Aka SYN scan: it sends a SYN but does not send the final ACK

# NMAP TCP Connect

### -sT TCP Connect Scan
* The tcp connect scan can often be used to gather more information about the target than the stealth scan as a full tcp connection is made with the targeted host 
* Completes the 3-way handshake 

# NMAP UDP Scan

### -sU UDP Scan (you need to be root)
* Unlike scanning tcp ports, udp scans except to receive replies back from systems that have the tested ports closed 
* If the packet sent elicits a response from the target, the port being probed is open
* If no response is received, then the port could be open or could be filtered by a device like a firewall
* Closed udp ports can be identity by an icmp response with a type 3 and code 3 response (port unreachable)
* Ports that are confirmed to be filtered will have an icmp response of type 3 with codes of 1,2,9,10, or 13, indicating various unreachable errors

# Host Discovery
### One liner to ping ip's in the range of 10.0.5.2 - 10.0.5.50 
for ip in $(seq 2..50); do

ping -c  1  "10.0.5.${ip}" | grep "64 bytes from" | grep -o -E "10.0.5.${ip}; done

### One liner that uses fping to scan ips's 10.0.5.2-50
sudo fping -g -a 10.0.5.2 10.0.5.50 2> /dev/null

### One liner that uses nmap -sn to scan 10.0.5.21
sudo nmap -sn 10.0.5.21

### Bash script that conducts an nmap -sn scan of 10.0.5.2-50
for ip in {2..50}; do

parameter=$(nmap -n -vv -sn "10.0.5.${ip}" | grep "Host is up")

if [ 1 -z "$parameter" ]; then

echo "10.0.5.${ip}"

fi

done

# Reflections 
### Activity 2.1
In this lab I struggled to get the one liner commands to work properly. I was unsure what to actually use grep for at first in the first command, but it was used to display only the IP's in the output. Also, when I was trying to write out the bash script file to run nmap -sn I had a hard time because it had been a long time since I had wrote a script so I did not really remember what to write. The script I used runs the nmap command and uses grep to see if the host is up, and then if that parameter is fulfilled it displays the IP. Another thing to remember is when you open a file in the command prompt to edit, make sure you use sudo nano "filename" or you will not be able to save the changes you make.