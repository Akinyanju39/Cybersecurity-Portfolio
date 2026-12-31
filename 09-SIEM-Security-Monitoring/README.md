# SIEM and Security Monitoring

## Project Overview

This project demonstrates my understanding of Security Information and Event Management (SIEM) tools, security monitoring, log analysis, threat detection, and incident investigation.

The project applies cybersecurity monitoring and analysis concepts covered in the Google Cybersecurity Professional Certificate within a simulated training environment.

## Project Objectives

- Understand the purpose and functionality of SIEM tools.
- Analyze security logs and authentication events.
- Identify suspicious activity and potential security threats.
- Utilize search queries to investigate security events.
- Understand security alerts and dashboards.
- Document findings and recommend appropriate response actions.

## Tools and Technologies

- Splunk
- Search Processing Language (SPL)
- Security Information and Event Management (SIEM)
- Security Logs
- Authentication Logs
- Security Dashboards
- Threat Detection

## 1. Understanding SIEM

Security Information and Event Management (SIEM) systems collect, aggregate, and analyze security data from multiple sources.

SIEM tools help security professionals identify suspicious activity, investigate incidents, monitor organizational systems, and support incident response operations.

## 2. Security Log Sources

| Log Source | Purpose |
|---|---|
| Authentication Logs | Monitor successful and unsuccessful login attempts. |
| Firewall Logs | Identify permitted and blocked network traffic. |
| Endpoint Logs | Monitor activity on computers and other devices. |
| Application Logs | Identify application errors and suspicious activity. |
| Network Logs | Analyze network connections and communication patterns. |
| System Logs | Monitor operating system events and changes. |

## 3. Simulated Security Scenario

A security operations team identifies an unusual increase in unsuccessful login attempts.

The objective is to investigate authentication activity, identify potentially suspicious accounts and IP addresses, and determine whether further investigation is required.

## 4. Search for Failed Login Attempts

The following example Splunk query searches for failed SSH authentication attempts in a Linux environment.

```spl
index=main "Failed password"
```

This query helps identify authentication failures that may require further investigation.

## 5. Identify Repeated Authentication Failures

```spl
index=main "Failed password"
| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count AS failed_attempts by src_ip
| sort - failed_attempts
```

This query extracts source IP addresses, counts failed authentication attempts, and sorts the results to identify addresses associated with repeated failures.

## 6. Identify Potentially Suspicious Activity

```spl
index=main "Failed password"
| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count AS failed_attempts by src_ip
| where failed_attempts > 10
| sort - failed_attempts
```

This query identifies source IP addresses associated with more than ten failed authentication attempts within the selected search time range.

Repeated authentication failures may indicate:

- Brute-force attempts.
- Password spraying.
- Unauthorized access attempts.
- Incorrectly configured applications.
- Legitimate user authentication errors.

Additional investigation is necessary before confirming malicious activity.

These example queries assume Linux SSH authentication logs are available in the main Splunk index. Actual index names, log formats, and search thresholds may vary.

## 7. Security Monitoring Dashboard

A security monitoring dashboard can provide visibility into the following metrics:

| Metric | Security Purpose |
|---|---|
| Failed Login Attempts | Identify unusual authentication activity. |
| Successful Login Attempts | Monitor authorized access patterns. |
| Source IP Addresses | Identify potentially suspicious sources. |
| Security Alerts | Prioritize events requiring investigation. |
| Authentication Trends | Identify changes in normal activity. |
| Firewall Events | Monitor potentially suspicious network connections. |

## 8. Incident Investigation Process

The recommended investigation process includes:

1. Review the security alert.
2. Examine relevant authentication logs.
3. Identify affected accounts and source IP addresses.
4. Compare activity against established behavioral patterns.
5. Correlate findings with additional security events.
6. Assess the potential severity and impact.
7. Document findings and supporting evidence.
8. Escalate confirmed or unresolved threats when appropriate.

## 9. Security Recommendations

- Implement multifactor authentication.
- Monitor authentication activity continuously.
- Establish appropriate security alert thresholds.
- Review and maintain access control policies.
- Centralize security log collection.
- Maintain updated incident response procedures.
- Regularly review security dashboards.
- Investigate unusual authentication patterns.

## Skills Demonstrated

- SIEM Fundamentals
- Splunk Search Processing Language
- Security Monitoring
- Security Log Analysis
- Authentication Monitoring
- Threat Detection
- Incident Investigation
- Security Alert Analysis
- Security Documentation
- Analytical Problem-Solving

## Conclusion

This case study demonstrates my understanding of how SIEM tools support cybersecurity operations through centralized log collection, security monitoring, event correlation, and threat investigation.

Effective security monitoring enables organizations to identify potential threats, investigate suspicious activity, and respond to cybersecurity incidents in a timely and structured manner.
