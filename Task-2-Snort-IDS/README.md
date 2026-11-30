CodeAlpha Cybersecurity Internship

Project 2: Intrusion Detection System Using Snort 3

Created by: Chandra Prakash Chandra

1. Project Overview

This project demonstrates the configuration and use of Snort 3 as an Intrusion Detection System (IDS) to monitor network traffic and detect suspicious activities.

Custom detection rules were created and tested in a controlled virtual lab environment using Kali Linux and Metasploitable 2.

2. Tools and Technologies

- Kali Linux
- Snort 3
- Metasploitable 2
- VMware Workstation Pro
- Nmap
- Wireshark (network analysis concepts)

3. Lab Environment

Component| Details
Attacker / IDS| Kali Linux
Target Machine| Metasploitable 2
IDS Software| Snort 3
Monitoring Interface| eth1
Target IP| 192.168.246.129

4. Detection Rules Implemented

The following custom Snort rules were created:

SID| Detection
1000001| ICMP traffic detection
1000002| HTTP traffic detection
1000003| HTTP GET request detection
1000004| Possible Nmap SYN scan detection
1000005| DNS query detection

The custom rules are available in "rules/local.rules".

5. Testing and Results

The following activities were tested in the lab:

- ICMP traffic detection
- Nmap SYN scan detection
- HTTP traffic detection
- HTTP GET request detection
- DNS query detection

Snort generated alerts when matching traffic was detected.

6. Screenshots

The "screenshots" folder contains evidence of:

1. Network configuration
2. Snort configuration validation
3. Local detection rules
4. ICMP detection
5. Nmap scan detection
6. HTTP detection
7. DNS detection
8. Combined detection alerts
9. Additional Snort detection alerts

7. Project Structure

Task-2-Snort-IDS/
│
├── README.md
│
├── rules/
│   └── local.rules
│
├── screenshots/
│   ├── 01_Network_Configuration.png
│   ├── 02_Snort_Configuration_Validation.png
│   ├── 03_Local_Detection_Rules.png
│   ├── 04_ICMP_Detection.png
│   ├── 05_Nmap_Scan_Detection.png
│   ├── 06_HTTP_Detection.png
│   ├── 07_DNS_Detection.png
│   ├── 08_Final_Combined_Detection_Alerts.png
│   └── Snort3_All_Detection_Alerts.png
│
└── demo/

8. Learning Outcomes

- Learned Snort 3 installation and configuration.
- Understood the fundamentals of Intrusion Detection Systems.
- Created custom network detection rules.
- Practiced detecting ICMP, HTTP, DNS, and Nmap scan traffic.
- Gained practical experience with network monitoring and security analysis.

9. Conclusion

This project provided hands-on experience with Snort 3 and network intrusion detection in a controlled virtual lab environment. It improved my understanding of network traffic analysis, custom IDS rules, and basic threat detection.

---

Created by: Chandra Prakash Chandra
Project: CodeAlpha Cybersecurity Internship — Task 2
