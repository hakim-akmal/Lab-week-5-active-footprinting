# LAB 4: ACTIVE FOOTPRINTING USING OWASP JUICE SHOP

Name: NOOOR HAKIM AKMAL BIN HASARIN

Class:L01-B03

## Introduction

For this lab, I performed active footprinting using OWASP Juice Shop as the target. The purpose of this activity is to collect information about the target system and identify available services. This lab helped me understand the basic process of reconnaissance before performing any further security assessment.

Target Setup (Victim)
The target used in this lab is OWASP Juice Shop. The application was deployed using Docker on Kali Linux.

<img width="1920" height="923" alt="juice shop homepage" src="https://github.com/user-attachments/assets/99e94349-e1d7-43bd-9bc7-54e829d39501" />

### Findings

OWASP Juice Shop was successfully installed and deployed using Docker. The application can be accessed through a web browser using port 3000.

## Application Features

<img width="1920" height="923" alt="juice shop login page" src="https://github.com/user-attachments/assets/cff6afc9-ae2a-4e82-802e-ab5fa7e0e2ab" />

<img width="1920" height="923" alt="search function" src="https://github.com/user-attachments/assets/3298d200-5b1d-4071-a76f-465527df0dcf" />


Own Host (Attacker)

### Command Used
ip addr

### Evidence
<img width="955" height="600" alt="ip address" src="https://github.com/user-attachments/assets/d537193d-f3c5-478a-acc7-e725816741a4" />

Based on the output, the IP address of my machine is 192.168.0.98.

### Command Used
ip route

### Evidence
<img width="955" height="150" alt="ip route" src="https://github.com/user-attachments/assets/a96d475e-2d3c-42bd-bd5d-be335eda9472" />

The default gateway for the system is 192.168.0.1.

## Docker Verification

### Command Used
docker --version

### Evidence
<img width="707" height="103" alt="docker vevrsion" src="https://github.com/user-attachments/assets/ec996a9c-e7c8-4b88-a55c-f72644197883" />

The output shows that Docker is installed successfully on the system.

### Command Used
sudo docker run hello-world

### Evidence
<img width="955" height="600" alt="hello-world" src="https://github.com/user-attachments/assets/220cba6e-8942-4897-b2da-76f82ab9176a" />

The hello-world container executed successfully. This confirms that Docker is working properly.

## Service Discovery

### Command Used
nmap -sV localhost -p 3000

### Evidence
<img width="1920" height="923" alt="service discovery" src="https://github.com/user-attachments/assets/8940bfe2-717e-4055-9533-7fe9e54e782e" />

The scan result shows that port 3000 is open. This port is being used by OWASP Juice Shop.

## Analysis

From this activity, I was able to identify the network information of my machine and discover the service running on the target. The Nmap scan showed that port 3000 was open and accessible. I was also able to access OWASP Juice Shop through the browser, which confirmed that the application was running successfully.

## Limitations

1. This activity only focused on footprinting and information gathering.
2. No exploitation was performed on the target.
3. The findings were collected from a local lab environment.
4. Open ports do not necessarily mean that the service contains vulnerabilities.

## Conclusion

In conclusion, the active footprinting activity was completed successfully. I managed to identify the host information, verify the Docker deployment, and discover the service running on the target. This lab helped me understand the importance of reconnaissance and information gathering in cybersecurity.

## References

1. https://owasp-juice.shop/
2. https://owasp.org/
3. https://www.docker.com/
4. https://nmap.org/
