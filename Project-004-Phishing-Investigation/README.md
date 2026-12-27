# Project 004: Phishing Email Investigation and Incident Response

## Project Information

| Category | Details |
|---|---|
| Analyst | Rameaux Asanji Che |
| Project ID | SOC-004 |
| Classification | Blue Team |
| Location | Abu Dhabi, United Arab Emirates |
| Environment | Kali Linux and Browser-Based Security Tools |
| Difficulty | Intermediate to Advanced |
| Framework | MITRE ATT&CK |
| Status | Planned |

## Project Overview

This project focuses on investigating suspicious emails,
identifying phishing attempts, analyzing malicious
indicators, and developing appropriate incident
response recommendations.

The project simulates an enterprise SOC investigation
involving suspicious emails, potential credential theft,
malicious attachments, domain impersonation, and
business email compromise (BEC).

It demonstrates practical email security, threat
intelligence, digital investigation, and incident
response capabilities relevant to SOC Analyst
Tier 1 and Tier 2 positions.

## Project Objectives

- Identify phishing and social engineering attempts.
- Analyze suspicious email headers.
- Investigate SMTP communication metadata.
- Validate SPF, DKIM and DMARC authentication results.
- Identify sender impersonation and email spoofing.
- Investigate suspicious URLs and domains.
- Analyze file hashes and attachment metadata.
- Extract indicators of compromise (IOCs).
- Conduct threat intelligence enrichment.
- Determine incident severity and potential impact.
- Develop phishing incident response procedures.
- Produce professional SOC investigation reports.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Cybersecurity investigation environment |
| VirusTotal | URL, domain and file hash reputation |
| CyberChef | Data decoding and analysis |
| MXToolbox | Email header and DNS analysis |
| Google Admin Toolbox | Message header analysis |
| URLScan.io | Review existing website scan results |
| WHOIS / RDAP | Domain registration investigation |
| AbuseIPDB | IP address reputation analysis |
| IBM X-Force | Threat intelligence enrichment |
| Python | Automated indicator extraction |
| Splunk | Security event correlation |
| MITRE ATT&CK | Threat technique classification |
| GitHub | Investigation documentation |

## Types of Phishing Investigated

| Attack Type | Description |
|---|---|
| Email Phishing | Deceptive emails targeting recipients |
| Spear Phishing | Targeted phishing against specific individuals |
| Whaling | Phishing targeting senior executives |
| Business Email Compromise | Impersonation for financial or information theft |
| Credential Phishing | Attempts to obtain login credentials |
| Attachment-Based Phishing | Emails containing suspicious attachments |
| Link-Based Phishing | Emails containing deceptive URLs |
| QR Code Phishing | Malicious links distributed through QR codes |

## Laboratory Architecture

    Suspicious Email Sample
              |
              v
    Email Header Investigation
              |
              v
    Sender Authentication Analysis
              |
              v
    URL and Attachment Analysis
              |
              v
    Indicator of Compromise Extraction
              |
              v
    Threat Intelligence Enrichment
              |
              v
    MITRE ATT&CK Classification
              |
              v
    Incident Response and Reporting

## Primary Investigation Scenario

### Incident ID: PHISH-001

A simulated employee receives an email claiming to
originate from the organization's IT department.

The message requests urgent account verification
through an unfamiliar website.

The SOC analyst must determine whether the message
represents a phishing attempt, identify suspicious
indicators, assess potential business impact, and
recommend appropriate response actions.

### Investigation Hypothesis

An adversary may be impersonating a trusted
organization or internal department to deceive
employees into disclosing authentication credentials.

## Project Methodology

### Phase 1: Email Evidence Collection

- Obtain an authorized or synthetic phishing sample.
- Preserve the original email evidence.
- Record the subject and sender information.
- Collect complete email headers.
- Identify embedded URLs.
- Record attachment names and metadata.
- Document the investigation scope.

### Phase 2: Email Header Analysis

Investigate the following email header fields:

| Header Field | Investigation Purpose |
|---|---|
| From | Identify the displayed sender |
| Return-Path | Identify the envelope sender |
| Reply-To | Identify the reply destination |
| Received | Examine the email delivery path |
| Message-ID | Identify the message reference |
| Date | Establish the message timestamp |
| Authentication-Results | Review authentication outcomes |
| Received-SPF | Review SPF validation |

Compare the available header information to identify
inconsistencies, suspicious routing, or impersonation.

### Phase 3: Email Authentication Analysis

| Protocol | Security Function |
|---|---|
| SPF | Validates authorized sending mail servers |
| DKIM | Verifies signed message integrity |
| DMARC | Evaluates domain alignment and policy |
| SMTP | Supports email transmission |

- Review SPF authentication results.
- Review DKIM signature validation.
- Review DMARC alignment and policy.
- Compare sender and envelope domains.
- Identify potential spoofing indicators.

Authentication failures alone do not prove phishing,
and successful authentication does not guarantee
that an email is legitimate.

### Phase 4: URL and Domain Investigation

- Extract URLs without opening suspicious links.
- Decode safely defanged URLs using CyberChef.
- Identify misleading domain names.
- Review domain registration information.
- Investigate domain reputation.
- Review existing website scan results.
- Identify possible brand impersonation.
- Document suspicious indicators.

### Phase 5: Attachment Investigation

- Identify attachment names and file extensions.
- Examine file metadata without executing attachments.
- Calculate SHA-256 file hashes.
- Investigate known file hash reputation.
- Identify potentially dangerous file types.
- Document suspicious attachment characteristics.

Unknown attachments must not be executed on the
host computer or an operational network.

### Phase 6: Threat Intelligence Enrichment

- Investigate suspicious IP addresses.
- Review domain and URL reputation.
- Investigate available file hashes.
- Compare indicators across intelligence sources.
- Evaluate source reliability.
- Document investigation confidence.
- Identify possible relationships between indicators.

Sensitive emails, private URLs and confidential
attachments must not be uploaded to public services.

### Phase 7: MITRE ATT&CK Mapping

| Technique ID | Technique |
|---|---|
| T1566 | Phishing |
| T1566.001 | Spearphishing Attachment |
| T1566.002 | Spearphishing Link |
| T1204.001 | Malicious Link |
| T1204.002 | Malicious File |
| T1583.001 | Acquire Infrastructure: Domains |
| T1078 | Valid Accounts |

Technique mappings are potential investigation
references and must be validated using evidence.

### Phase 8: Incident Classification

| Severity | Description |
|---|---|
| Informational | Benign or legitimate email |
| Low | Suspicious email with limited supporting evidence |
| Medium | Validated phishing with no known compromise |
| High | Evidence of user interaction or likely compromise |
| Critical | Confirmed compromise with significant business impact |

Severity must consider organizational context,
affected assets, user interaction and actual impact.

### Phase 9: Incident Response

#### Identification

- Validate the phishing alert.
- Identify suspicious email characteristics.
- Determine potentially affected recipients.

#### Containment

- Recommend blocking confirmed malicious indicators.
- Recommend quarantining related emails.
- Recommend isolating affected endpoints when necessary.
- Escalate suspected account compromise.

#### Eradication

- Recommend removing confirmed malicious emails.
- Recommend revoking compromised sessions.
- Recommend resetting affected credentials.
- Recommend removing confirmed malicious artifacts.

#### Recovery

- Validate account and endpoint security.
- Monitor for additional suspicious activity.
- Restore affected services when appropriate.

#### Lessons Learned

- Recommend email security improvements.
- Update phishing detection rules.
- Improve security awareness training.
- Update incident response procedures.

## Indicators of Compromise Register

| Indicator Type | Value | Reputation | Confidence |
|---|---|---|---|
| Sender Email | Pending | Pending | Pending |
| Sender IP Address | Pending | Pending | Pending |
| Suspicious Domain | Pending | Pending | Pending |
| Suspicious URL | Pending | Pending | Pending |
| SHA-256 Hash | Pending | Pending | Pending |
| Reply-To Address | Pending | Pending | Pending |

Actual indicators will be recorded during the
practical investigation.

## Detection Engineering

Potential detection use cases include:

- Suspicious sender domain impersonation.
- Unexpected Reply-To address.
- Failed email authentication checks.
- Suspicious attachment extensions.
- Known malicious domain communication.
- Unusual authentication activity following email delivery.
- Multiple recipients receiving similar phishing messages.

Detection queries will be developed and validated
using approved laboratory datasets.

## Investigation Metrics

| Metric | Purpose |
|---|---|
| Emails Investigated | Measure investigation scope |
| URLs Analyzed | Measure link investigation coverage |
| Attachments Reviewed | Measure attachment analysis |
| IOCs Extracted | Measure intelligence collection |
| Confirmed Threats | Measure validated findings |
| False Positives | Evaluate detection accuracy |
| Investigation Duration | Measure investigation efficiency |

Actual values will be recorded during practical work.

## Expected Deliverables

- Phishing email investigation report.
- Sanitized email header analysis.
- SPF, DKIM and DMARC analysis.
- URL and domain reputation findings.
- Attachment hash analysis.
- Indicators of compromise register.
- MITRE ATT&CK technique mapping.
- SIEM detection queries.
- Incident investigation timeline.
- Phishing incident response playbook.
- Security awareness recommendations.
- Supporting investigation screenshots.

## Project Directory Structure

    Project-004-Phishing-Investigation/
    |-- README.md
    |-- email-samples/
    |-- email-headers/
    |-- screenshots/
    |-- url-analysis/
    |-- attachment-analysis/
    |-- ioc-register/
    |-- threat-intelligence/
    |-- detection-rules/
    |-- python-scripts/
    |-- evidence/
    |-- playbooks/
    |-- reports/

## Skills Demonstrated

- Phishing email investigation
- Email header analysis
- SMTP protocol understanding
- SPF, DKIM and DMARC analysis
- Social engineering detection
- Business email compromise investigation
- URL and domain analysis
- File hash investigation
- Threat intelligence enrichment
- IOC extraction and correlation
- SIEM alert triage
- Detection engineering
- MITRE ATT&CK classification
- Incident response
- Technical documentation

## Investigation Findings

Status: Pending practical laboratory investigation.

All investigation results, supporting evidence,
detection queries, screenshots, and recommendations
will be added as the project progresses.

## References

- [MITRE ATT&CK](https://attack.mitre.org/)
- [MITRE T1566 Phishing](https://attack.mitre.org/techniques/T1566/)
- [VirusTotal](https://www.virustotal.com/)
- [MXToolbox](https://mxtoolbox.com/)
- [CyberChef](https://gchq.github.io/CyberChef/)
- [URLScan.io](https://urlscan.io/)
- [AbuseIPDB](https://www.abuseipdb.com/)
- [Google Admin Toolbox](https://toolbox.googleapps.com/)
- [ICANN Lookup](https://lookup.icann.org/)
- [CISA](https://www.cisa.gov/)

## Conclusion

This project demonstrates a structured approach
to phishing detection, email security analysis,
threat intelligence, and incident response.

The investigation methodology is designed to
develop practical cybersecurity capabilities
relevant to enterprise Security Operations Centers,
SOC Analyst Tier 1 and Tier 2 positions, and
Cyber Threat Intelligence roles.

## Professional Profile

Analyst: Rameaux Asanji Che

SOC Analyst | Threat Hunting | Incident Response |
Email Security | Threat Intelligence | Blue Team

[LinkedIn Profile](https://www.linkedin.com/in/rameaux-asanji-224ab5128)

## Disclaimer

All investigations are conducted using authorized,
synthetic, or publicly available educational samples.

No phishing emails are distributed to real targets,
and no unauthorized systems are accessed.

This project is intended exclusively for defensive
cybersecurity, educational purposes, and professional
development.
