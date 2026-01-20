Welcome to the SEC-335 wiki!

SEC-335 Notes

Definition of Pen testing - defined as a legal and authorized attempt to locate and successfully exploit computer systems for the purpose of making those systems more secure

Types of security assessments
Vulnerability scanning/assessment
Identifies potential vulnerabilities
Identify and fix potential vulnerabilities
Penetration testing
Identifies and exploits vulnerabilities to verify 
Identify and fix proven vulnerabilities
Not trying to evade detection 
Red teaming
Attempts to emulate a specific adversary/threats

Transparent vs Opaque Box Testing
Transparent Box 
AKA white box, open box
Testers have knowledge of target systems/networks
Work with and/or get documentation from system administrators 
Opaque Box
AKA black box, closed box
Tests have no knowledge of target systems/networks 
Simulate what an attacker would do

Phases of Pen Testing
Reconnaissance
Identify potential targets
No integration with environment yet!	
Scanning
Scan for live hosts (web applications, databases, etc.)
Identify potential vulnerabilities (misconfigurations, missing patches, password spraying)
Exploitation
Attempt to exploit vulnerabilities found in scanning phase
Post-exploitation and maintaining access
Maintain persistence, pivot, escalate privileges
Reporting
Difference between attackers and testers!

Reconnaissance
Active vs passive recon
Passive - open-source intelligence (OSINT), publicly available information 
Active - interacting directly with the target - Need permission if going beyond public access
Goals of recon
Network information 
Systems
Web applications
Security tools
People
partners
