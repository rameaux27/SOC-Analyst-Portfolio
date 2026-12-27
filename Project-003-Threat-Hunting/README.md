# Project 003: Advanced Cyber Threat Hunting

## Project Information

| Category | Details |
|---|---|
| Analyst | Rameaux Asanji Che |
| Project ID | SOC-003 |
| Classification | Blue Team |
| Location | Abu Dhabi, United Arab Emirates |
| Environment | Kali Linux and VirtualBox |
| Difficulty | Intermediate to Advanced |
| Framework | PEAK and MITRE ATT&CK |
| Status | Planned |

## Project Overview

This project focuses on proactive cyber threat hunting,
identifying suspicious activities, investigating hidden
threats, and detecting potential security incidents
that traditional security monitoring may overlook.

The project applies hypothesis-driven, baseline-based,
and model-assisted threat hunting methodologies to
demonstrate practical SOC Analyst Tier 2 capabilities.

## Project Objectives

- Develop threat hunting hypotheses.
- Establish normal system and network behavior.
- Identify suspicious endpoint activities.
- Analyze security logs using SIEM queries.
- Investigate indicators of compromise (IOCs).
- Identify indicators of attack (IOAs).
- Detect anomalous user and system behavior.
- Map suspicious activities to MITRE ATT&CK.
- Develop and validate security detection rules.
- Produce professional threat hunting reports.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Cybersecurity laboratory |
| VirtualBox | Virtual laboratory environment |
| Splunk | SIEM and security log analysis |
| Wireshark | Network traffic investigation |
| Suricata | Network intrusion detection |
| Sysmon | Windows endpoint monitoring |
| VirusTotal | Threat intelligence |
| IBM X-Force | Threat intelligence enrichment |
| CyberChef | Security data analysis |
| Python | Automated security analysis |
| MITRE ATT&CK | Adversary technique classification |
| GitHub | Project documentation |

## Threat Hunting Framework

This project follows the PEAK Threat Hunting Framework.

| Phase | Description |
|---|---|
| Prepare | Define hypotheses, scope and data requirements |
| Execute | Collect and analyze security telemetry |
| Act | Document findings and improve security controls |

Analysis is performed throughout the hunting process,
particularly during the Execute phase.

## Threat Hunting Methodologies

### 1. Hypothesis-Driven Threat Hunting

Develop assumptions about potential adversary behavior
and investigate available security telemetry to confirm
or reject each hypothesis.

### 2. Baseline-Based Threat Hunting

Establish normal user, endpoint and network behavior
to identify deviations requiring further investigation.

### 3. Model-Assisted Threat Hunting (M-ATH)

Apply statistical analysis and machine learning
techniques to identify unusual patterns within
security datasets.

## Laboratory Architecture

    Authorized Laboratory Environment
                  |
                  v
    Endpoint and Network Telemetry
                  |
                  v
           SIEM Log Collection
                  |
                  v
        Threat Hunting Hypothesis
                  |
                  v
       Detection and Data Analysis
                  |
                  v
        Threat Intelligence Enrichment
                  |
                  v
          MITRE ATT&CK Mapping
                  |
                  v
       Incident Response and Reporting

## Threat Hunting Use Cases

| Hunt ID | Threat Hunting Scenario | MITRE Technique |
|---|---|---|
| TH-001 | Suspicious authentication failures | T1110 |
| TH-002 | Suspicious PowerShell activity | T1059.001 |
| TH-003 | Potential security tool tampering | T1562.001 |
| TH-004 | Unusual Windows Registry modifications | T1112 |
| TH-005 | Suspicious network service discovery | T1046 |
| TH-006 | Potential abuse of valid accounts | T1078 |
| TH-007 | Suspicious scheduled tasks | T1053.005 |
| TH-008 | Potential command and control traffic | T1071 |

Technique mappings are initial hunting references.
Final classifications require supporting evidence.

## Primary Threat Hunting Scenario

### Hunt TH-003: Detecting Security Tool Tampering

### Hypothesis

An adversary may attempt to modify endpoint security
settings to reduce detection capabilities and avoid
security monitoring.

### MITRE ATT&CK Classification

- Tactic: Defense Evasion
- Technique: Impair Defenses
- Sub-technique: Disable or Modify Tools
- Technique ID: T1562.001

### Required Data Sources

- Windows Security Event Logs
- Microsoft Defender Operational Logs
- Sysmon Event Logs
- Windows Registry Events
- Process Creation Logs
- Endpoint Security Alerts

### Relevant Windows Event IDs

| Event ID | Log Source | Description |
|---|---|---|
| 4688 | Windows Security | Process creation |
| 1 | Sysmon | Process creation |
| 12 | Sysmon | Registry object creation or deletion |
| 13 | Sysmon | Registry value modification |
| 5007 | Microsoft Defender | Configuration changed |
| 5001 | Microsoft Defender | Real-time protection disabled |
| 1102 | Windows Security | Audit log cleared |

Event availability depends on audit policy,
operating system configuration and monitoring tools.

## Project Methodology

### Phase 1: Prepare the Laboratory

- Configure an isolated virtual environment.
- Identify available security data sources.
- Define the scope of the investigation.
- Establish threat hunting hypotheses.
- Identify relevant MITRE ATT&CK techniques.

### Phase 2: Collect Security Telemetry

- Collect endpoint security logs.
- Collect authentication events.
- Collect network traffic metadata.
- Review process creation events.
- Collect relevant security alerts.
- Validate data quality and completeness.

### Phase 3: Establish Security Baselines

- Identify normal authentication behavior.
- Analyze frequently executed processes.
- Identify normal network communication.
- Calculate event frequencies.
- Apply statistical measures such as the
  Interquartile Range (IQR).
- Identify potential anomalies.

### Phase 4: Execute Threat Hunting Queries

- Search for suspicious authentication activity.
- Investigate unusual process execution.
- Review security configuration changes.
- Identify suspicious registry modifications.
- Correlate endpoint and network events.
- Investigate deviations from established baselines.

### Phase 5: Threat Intelligence Enrichment

- Extract relevant indicators of compromise.
- Investigate suspicious IP addresses.
- Analyze suspicious domains and file hashes.
- Correlate indicators with threat intelligence.
- Assess confidence and potential business impact.

### Phase 6: Analyze and Validate Findings

- Confirm or reject hunting hypotheses.
- Distinguish true positives from false positives.
- Establish an incident timeline.
- Identify affected laboratory assets.
- Map validated behavior to MITRE ATT&CK.
- Determine severity and investigation confidence.

### Phase 7: Detection Engineering

- Develop SIEM detection queries.
- Validate detection rules against test datasets.
- Identify potential false positives.
- Recommend detection improvements.
- Document monitoring requirements.

### Phase 8: Incident Response and Reporting

- Recommend appropriate containment actions.
- Develop remediation recommendations.
- Document investigation findings.
- Update incident response playbooks.
- Identify lessons learned.
- Produce a professional threat hunting report.

## Threat Hunting Metrics

| Metric | Purpose |
|---|---|
| Hypotheses Tested | Measure hunting coverage |
| Events Analyzed | Measure investigation scope |
| Anomalies Identified | Identify unusual behavior |
| True Positives | Confirm validated threats |
| False Positives | Evaluate detection accuracy |
| Detection Rules Created | Measure monitoring improvements |
| Investigation Duration | Measure hunting efficiency |

Actual metric values will be recorded during
the practical investigation.

## Expected Deliverables

- Threat hunting hypothesis document.
- Security baseline analysis.
- SIEM detection queries.
- Sanitized security event logs.
- Threat intelligence investigation report.
- MITRE ATT&CK technique mapping.
- Detection rules and validation results.
- Incident investigation timeline.
- Threat hunting playbook.
- Professional threat hunting report.

## Project Directory Structure

    Project-003-Threat-Hunting/
    |-- README.md
    |-- hypotheses/
    |-- security-logs/
    |-- screenshots/
    |-- detection-rules/
    |-- splunk-queries/
    |-- threat-intelligence/
    |-- mitre-mapping/
    |-- python-scripts/
    |-- evidence/
    |-- playbooks/
    |-- reports/

## Skills Demonstrated

- Proactive cyber threat hunting
- Hypothesis-driven investigations
- PEAK Threat Hunting Framework
- Model-Assisted Threat Hunting
- Statistical anomaly detection
- Splunk SIEM analysis
- Endpoint security monitoring
- Windows Event Log analysis
- Network traffic investigation
- Threat intelligence enrichment
- Detection engineering
- MITRE ATT&CK mapping
- Incident response
- Root cause analysis
- Technical reporting

## Investigation Findings

Status: Pending practical laboratory investigation.

All findings, detection queries, screenshots,
and supporting evidence will be added as the
project progresses.

## References

- [MITRE ATT&CK](https://attack.mitre.org/)
- [MITRE T1562.001](https://attack.mitre.org/techniques/T1562/001/)
- [Splunk](https://www.splunk.com/)
- [Microsoft Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [VirusTotal](https://www.virustotal.com/)
- [CyberChef](https://gchq.github.io/CyberChef/)

## Conclusion

This project is designed to demonstrate proactive
threat detection, advanced security investigations,
threat intelligence analysis, and detection engineering
capabilities relevant to enterprise Security Operations
Centers and SOC Analyst Tier 2 positions.

## Professional Profile

Analyst: Rameaux Asanji Che

SOC Analyst | Threat Hunter | Incident Response |
SIEM | Detection Engineering | Blue Team

[LinkedIn Profile](https://www.linkedin.com/in/rameaux-asanji-224ab5128)

## Disclaimer

All threat hunting activities are conducted within
authorized and controlled laboratory environments
using synthetic or approved security datasets.

This project is intended exclusively for educational,
defensive cybersecurity, and professional development
purposes.
