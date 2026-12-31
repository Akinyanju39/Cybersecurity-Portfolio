# Incident Handler's Journal

## Project Overview

This project demonstrates my understanding of cybersecurity incident documentation, security investigations, threat identification, and incident response procedures.

The journal contains simulated security incident scenarios based on concepts covered throughout the Google Cybersecurity Professional Certificate program.

## Project Objectives

- Document cybersecurity incidents.
- Identify potential threats and attack methods.
- Analyze security events and their potential impact.
- Understand incident response procedures.
- Develop technical documentation skills.
- Recommend appropriate remediation and prevention strategies.

## Tools and Technologies

- Wireshark
- Tcpdump
- Security Information and Event Management (SIEM)
- Network Traffic Analysis
- Security Logs
- Incident Response Documentation
- NIST Incident Response Framework

## Incident Documentation Methodology

The journal uses the Five W's methodology to organize security incident information.

| Category | Description |
| --- | --- |
| Who | Individuals or organizations involved |
| What | Description of the security incident |
| When | Time or date of the incident |
| Where | Affected systems or environments |
| Why | Potential cause or motivation |

## Journal Entry 1: Ransomware Incident

### Incident Description

A simulated healthcare organization experiences a ransomware incident following a phishing attack.

| Category | Findings |
| --- | --- |
| Who | Malicious threat actors |
| What | Ransomware infection |
| When | Simulated business hours |
| Where | Healthcare organization |
| Why | Suspected financial motivation |

### Security Impact

- Encryption of critical organizational files.
- Potential exposure of sensitive information.
- Disruption of business operations.
- Financial and reputational damage.

### Recommended Response

- Isolate affected systems.
- Notify the incident response team.
- Preserve relevant evidence.
- Determine the scope of the infection.
- Restore affected systems from verified clean backups.
- Implement additional phishing prevention measures.

## Journal Entry 2: Brute Force Attack

### Incident Description

A simulated web server is compromised after an attacker gains access through weak administrative credentials.

### Potential Indicators

- Repeated failed authentication attempts.
- Unusual administrative login activity.
- Unauthorized website modifications.
- Unexpected software downloads.

### Recommended Response

- Restrict compromised account access.
- Reset affected credentials.
- Review authentication logs.
- Investigate unauthorized system changes.
- Implement multifactor authentication.
- Configure authentication rate limits.

## Journal Entry 3: Denial-of-Service Attack

### Incident Description

A simulated web server becomes unavailable after receiving an abnormal volume of TCP SYN requests.

### Technical Analysis

A normal TCP connection uses a three-way handshake:

1. SYN
2. SYN-ACK
3. ACK

A SYN flood attack attempts to exhaust server resources by generating large numbers of incomplete connection requests.

### Potential Indicators

- Abnormal TCP SYN traffic.
- Incomplete TCP handshakes.
- Connection timeout errors.
- Reduced server availability.

### Recommended Response

- Analyze network traffic.
- Review firewall and intrusion detection logs.
- Implement appropriate traffic filtering.
- Enable SYN flood protection.
- Monitor system availability.
- Document the incident and recovery process.

## Journal Entry 4: DNS Connectivity Incident

### Incident Description

Users report that they are unable to access a website. Network traffic analysis reveals an ICMP destination unreachable message associated with UDP port 53.

### Technical Analysis

DNS commonly uses UDP port 53 to resolve domain names into IP addresses.

An ICMP port unreachable message indicates that the requested UDP service is unavailable or inaccessible.

### Potential Causes

- DNS service failure.
- Incorrect network configuration.
- Firewall restrictions.
- DNS server disruption.

Additional investigation is required before determining whether malicious activity occurred.

### Recommended Response

- Verify DNS server availability.
- Review network configurations.
- Inspect firewall rules.
- Analyze DNS and ICMP traffic.
- Escalate unresolved issues.
- Verify service restoration.

## Incident Response Lifecycle

| Phase | Purpose |
| --- | --- |
| Preparation | Establish response procedures and security controls |
| Detection and Analysis | Identify and investigate potential incidents |
| Containment | Limit the spread and impact of an incident |
| Eradication | Remove the underlying threat |
| Recovery | Restore normal system operations |
| Post-Incident Activity | Document lessons learned and improve security |

This lifecycle reflects the traditional incident response model covered in my cybersecurity training.

## Incident Severity Classification

| Severity | Description |
| --- | --- |
| Low | Limited impact with minimal operational disruption |
| Medium | Potential security compromise requiring investigation |
| High | Significant security or operational impact |
| Critical | Major compromise or disruption of essential services |

## Technical Skills Demonstrated

| Skill | Application |
| --- | --- |
| Incident Documentation | Recording and organizing security events |
| Threat Identification | Recognizing potential attack methods |
| Network Analysis | Interpreting network traffic and protocols |
| Incident Response | Recommending containment and recovery actions |
| Security Monitoring | Identifying suspicious activity |
| Risk Assessment | Evaluating potential business impact |
| Analytical Thinking | Investigating potential causes |
| Technical Communication | Presenting security findings clearly |

## Key Takeaways

Through my cybersecurity training, I developed an understanding of the importance of accurate incident documentation, systematic investigation, and effective communication.

Maintaining an incident handler's journal helps cybersecurity professionals organize findings, track investigation activities, identify recurring threats, and improve future incident response procedures.

I also learned the importance of distinguishing confirmed evidence from assumptions before determining the cause of a security incident.

## Project Summary

This project demonstrates foundational knowledge of cybersecurity incident handling, security documentation, threat identification, network analysis, and incident response.

All incidents presented in this journal are simulated educational scenarios. Recommended response actions are illustrative and do not represent actions performed on production systems.

---

Author: Derrick Akinyanju

Program: Google Cybersecurity Professional Certificate

Project Type: Incident Documentation and Security Analysis
