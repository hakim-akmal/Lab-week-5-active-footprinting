LAB 4: ACTIVE FOOTPRINTING USING OWASP JUICE SHOP

Name: Hakim Akmal

Class:L01-B03

Introduction

For this lab, I performed active footprinting using OWASP Juice Shop as the target. The purpose of this activity is to collect information about the target system and identify available services. This lab helped me understand the basic process of reconnaissance before performing any further security assessment.

Target Setup (Victim)
The target used in this lab is OWASP Juice Shop. The application was deployed using Docker on Kali Linux.

Findings

OWASP Juice Shop was successfully installed and deployed using Docker. The application can be accessed through a web browser using port 3000.

Own Host (Attacker)

Command Used
ip addr

Evidence
<img width="955" height="600" alt="ip address" src="https://github.com/user-attachments/assets/d537193d-f3c5-478a-acc7-e725816741a4" />

Findings

Based on the output, the IP address of my machine is 192.168.0.98.

Command

ip route

Evidence

<img width="955" height="150" alt="ip route" src="https://github.com/user-attachments/assets/a96d475e-2d3c-42bd-bd5d-be335eda9472" />

Findings

The default gateway for the system is 192.168.0.1.
