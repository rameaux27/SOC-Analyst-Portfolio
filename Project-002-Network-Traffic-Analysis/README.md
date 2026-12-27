# Project 002: Network Traffic Analysis and Intrusion Detection

## Project Information

| Category | Details |
|---|---|
| Analyst | Rameaux Asanji Che |
| Project ID | SOC-002 |
| Classification | Blue Team |
| Location | Abu Dhabi, United Arab Emirates |
| Environment | Kali Linux and VirtualBox |
| Difficulty | Intermediate |
| Status | Planned |

## Project Overview

This project focuses on network traffic monitoring, packet
analysis, network reconnaissance detection, and intrusion
investigation within a controlled cybersecurity laboratory.

The project demonstrates practical skills relevant to
SOC Analyst Tier 1 and Tier 2 responsibilities.

## Project Objectives

- Identify active hosts within an authorized laboratory.
- Analyze TCP, UDP, DNS, HTTP and ICMP traffic.
- Identify open ports and running network services.
- Capture and investigate network packets.
- Detect suspicious network activities.
- Differentiate normal traffic from potential threats.
- Analyze intrusion detection alerts.
- Develop security recommendations.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Cybersecurity laboratory |
| VirtualBox | Virtual laboratory environment |
| Nmap | Network discovery and service identification |
| Wireshark | Network packet capture and analysis |
| TCPdump | Command-line packet analysis |
| Suricata | Network intrusion detection |
| VirusTotal | Threat intelligence |
| MITRE ATT&CK | Threat technique classification |
| GitHub | Documentation and portfolio management |

## Laboratory Architecture

Authorized Virtual Network
        |
        v
Network Traffic Generation
        |
        v
Wireshark and TCPdump
        |
        v
Suricata Intrusion Detection
        |
        v
SOC Alert Investigation
        |
        v
Incident Analysis and Reporting

## Project Methodology

### Phase 1: Laboratory Preparation

- Configure Kali Linux.
- Establish an isolated virtual network.
- Identify laboratory network interfaces.
- Install and verify required security tools.

### Phase 2: Network Discovery

- Identify authorized laboratory hosts.
- Identify open ports and running services.
- Document network assets.
- Establish a normal network activity baseline.

### Phase 3: Network Traffic Analysis

- Capture laboratory network traffic.
- Analyze TCP and UDP communications.
- Investigate DNS queries.
- Examine HTTP and HTTPS connection metadata.
- Identify unusual network behavior.

### Phase 4: Intrusion Detection

- Configure Suricata.
- Monitor laboratory network traffic.
- Review intrusion detection alerts.
- Investigate suspicious connections.
- Evaluate true positives and false positives.

### Phase 5: Threat Intelligence

- Extract relevant indicators of compromise.
- Investigate suspicious IP addresses and domains.
- Correlate indicators with threat intelligence.
- Assess the potential security impact.

### Phase 6: MITRE ATT&CK Mapping

Potential techniques to investigate:

| Technique ID | Technique |
|---|---|
| T1046 | Network Service Discovery |
| T1018 | Remote System Discovery |
| T1071 | Application Layer Protocol |
| T1041 | Exfiltration Over C2 Channel |

Techniques will only be confirmed when supported
by collected laboratory evidence.

### Phase 7: Incident Response

- Classify suspicious network activity.
- Determine incident severity.
- Identify affected laboratory assets.
- Recommend containment measures.
- Develop remediation recommendations.
- Document lessons learned.

## Expected Deliverables

- Network architecture diagram.
- Network discovery report.
- Sanitized packet capture files.
- Wireshark analysis screenshots.
- Suricata intrusion detection alerts.
- Threat intelligence report.
- MITRE ATT&CK mapping.
- SOC incident investigation report.
- Security remediation recommendations.

## Project Directory Structure

    Project-002-Network-Traffic-Analysis/
    |-- README.md
    |-- screenshots/
    |-- packet-captures/
    |-- network-discovery/
    |-- detection-rules/
    |-- threat-intelligence/
    |-- evidence/
    |-- reports/

## Skills Demonstrated

- Security Operations Center (SOC) monitoring
- Network traffic analysis
- TCP/IP protocol analysis
- Intrusion detection and prevention
- Threat hunting
- Alert triage
- Threat intelligence analysis
- Incident investigation
- MITRE ATT&CK classification
- Technical documentation

## Investigation Findings

Pending practical laboratory investigation.

All findings, screenshots and supporting evidence
will be added as the project progresses.

## Conclusion

This project is designed to demonstrate practical
network security monitoring, threat detection,
investigation and incident response capabilities
relevant to modern Security Operations Centers.

## Professional Profile

Analyst: Rameaux Asanji Che

SOC Analyst | Threat Hunting | Incident Response |
Network Security | Blue Team

[LinkedIn Profile](https://www.linkedin.com/in/rameaux-asanji-224ab5128)

## Disclaimer

All activities are performed within authorized and
controlled laboratory environments for educational
and professional development purposes.

No unauthorized systems or third-party networks
are targeted during this project.
