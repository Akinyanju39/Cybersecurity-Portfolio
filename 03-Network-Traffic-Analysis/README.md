# Network Traffic Analysis

## Project Overview

This project demonstrates my ability to analyze network traffic, investigate connectivity issues, identify network protocol errors, and document cybersecurity incidents.

This project was completed as part of the Google Cybersecurity Professional Certificate in a simulated training environment.

## Project Objectives

- Analyze network traffic using tcpdump.
- Identify DNS communication failures.
- Examine UDP and ICMP network traffic.
- Interpret network error messages.
- Investigate potential causes of network interruptions.
- Document findings and recommend remediation strategies.

## Tools and Technologies

- tcpdump
- Domain Name System (DNS)
- User Datagram Protocol (UDP)
- Internet Control Message Protocol (ICMP)
- TCP/IP Networking
- Network Traffic Analysis

## 1. Incident Overview

Customers reported that they were unable to access the company's website and received a destination port unreachable error.

The incident was reported at approximately 1:24 PM.

The IT department investigated the issue by using tcpdump to analyze network traffic while attempting to access the website.

## 2. Network Protocols Identified

| Protocol | Function |
| --- | --- |
| DNS | Resolves domain names into IP addresses |
| UDP | Provides connectionless data transmission |
| ICMP | Reports network errors and connectivity issues |
| IP | Supports addressing and routing of network packets |

## 3. Network Traffic Investigation

During the investigation, the network traffic logs revealed that UDP packets were being sent to the DNS server through port 53.

Instead of receiving a successful DNS response, the network returned an ICMP error message.

The following error was identified:

```
UDP port 53 unreachable
```

This indicated that the DNS request could not be successfully processed at the destination.

## 4. Understanding DNS Communication

Under normal conditions, the following process occurs:

1. A user enters a website address into a browser.
2. The computer sends a DNS query to a DNS server.
3. The DNS server resolves the domain name into an IP address.
4. The computer receives the DNS response.
5. The browser attempts to establish a connection to the web server.

In this scenario, the DNS communication failed before the browser could establish a connection to the website.

## 5. Key Investigation Findings

| Finding | Observation |
| --- | --- |
| Affected Service | DNS |
| Destination Port | 53 |
| Transport Protocol | UDP |
| Error Reporting Protocol | ICMP |
| Error Message | UDP port 53 unreachable |
| User Impact | Unable to access the website |

## 6. Potential Root Causes

Based on the network traffic analysis, several possible causes were identified:

- DNS service unavailable or stopped.
- Incorrect firewall configuration.
- DNS server configuration issues.
- Unauthorized changes to network services.
- Potential malicious activity affecting DNS availability.

The available evidence confirms a DNS communication failure but does not establish whether a cyberattack occurred.

Additional investigation would be required to determine the root cause.

## 7. Recommended Troubleshooting and Remediation

To investigate and resolve the incident, I would recommend the following actions:

1. Verify that the DNS server is operational.
2. Confirm that the DNS service is running.
3. Review firewall rules affecting DNS traffic.
4. Verify DNS server configuration.
5. Review system and security logs.
6. Test DNS resolution using diagnostic tools.
7. Monitor network traffic after corrective actions.
8. Document findings and escalate suspicious activity when necessary.

## 8. Additional Diagnostic Commands

The following commands could support further investigation.

### Test DNS Resolution

```bash
nslookup example.com
```

### Query DNS Records

```bash
dig example.com
```

### Monitor DNS Network Traffic

```bash
sudo tcpdump -nn port 53
```

### Monitor ICMP Traffic

```bash
sudo tcpdump -nn icmp
```

These commands are recommended troubleshooting examples for an authorized environment.

## Security Principles Applied

- Network Security
- Incident Investigation
- Availability
- Security Monitoring
- Root Cause Analysis
- Incident Documentation

## Technical Skills Demonstrated

| Skill | Application |
| --- | --- |
| Network Traffic Analysis | Examining network communication |
| tcpdump | Interpreting captured network traffic |
| DNS Troubleshooting | Investigating name resolution failures |
| Protocol Analysis | Understanding UDP and ICMP communication |
| Incident Investigation | Identifying potential causes of service interruptions |
| Technical Documentation | Recording findings and recommendations |
| Analytical Thinking | Evaluating evidence and potential root causes |

## Key Takeaways

Through this project, I developed a stronger understanding of how network protocols communicate and how network traffic analysis can support cybersecurity investigations.

I learned how DNS failures can affect website accessibility, how ICMP messages report network communication errors, and how packet analysis can help identify affected network services.

This project also reinforced the importance of distinguishing confirmed technical findings from suspected malicious activity.

## Project Summary

This project demonstrates foundational network traffic analysis, network troubleshooting, and cybersecurity incident investigation skills through a simulated DNS service interruption.

These skills are applicable to IT support, network administration, security operations, and incident response.

---

Author: Derrick Akinyanju

Program: Google Cybersecurity Professional Certificate

Project Type: Hands-on Cybersecurity Training
