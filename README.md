# ai_security_testing_lab
AI-augmented cybersecurity testing pipeline using Splunk ML anomaly detection, Nmap, Nikto, and VirusTotal to simulate and analyze real-world attacks against DVWA.

## Environment Architecture:
Attacker Machine: MacBook Pro M2 running Ubuntu VM (UTM)
Target: DVWA running in Docker container
SIEM: Splunk Enterprise with native ML anomaly detection
Network Capture: Wireshark on Ubuntu VM

## Tools Used:
| Tool | Purpose |
| ---- | --------- |
| Nmap | Network reconnaissance and port scanning |
| Nikto | Automated web vulnerability scanning |
| Wireshark | Network traffic capture and analysis |
| Splunk | SIEM and ML anomaly detection |
| DVWA | Deliberately vulnerable web application target |
| Docker | Container hosting DVWA target |
| VirusTotal | Threat intelligence enrichment (91 security vendor engines) |

## Attack Simulations Performed:
- SQL Injection - returned all 5 database records
- Command Injection - executed whoami returning www-data
- Brute Force - 5 failed authentication attempts against admin
- Network Reconnaissance - Nmap 3-scan methodology
- Automated Vulnerability Scanning - Nikto web scanner

## Key Findings:
| Metric | Result |
| ------ | ------ |
| Total security events generated | 114+ |
| Nmap open ports discovered | 12 |
| DVWA vulnerabilities confirmed | 3 |
| VirusTotal engines analyzed | 91 |
| Events flagged by Splunk ML anomaly detection | 4 |
| Splunk ML anomaly score (log_event_prob) | -1.3863 |

## AI Detection Methodology:
I ran Splunk's built-in `anomalydetection` command over my 114+ attack events. It flagged 4 events as
statistically unusual, each with a log_event_prob of -1.3863, and identified the source host as the probable cause of the anomaly.

## Lessons Learned:
- AI anomaly detection adds statistical context that traditional rules cannot provide
- VirusTotal returned clean results for all of the lab's private IPs, as expected: internal addresses
  carry no external threat reputation, so real enrichment should focus on external IPs, domains, and file hashes
- Combining Nmap reconnaissance, Splunk ML anomaly detection, and VirusTotal threat intelligence provides
  more comprehensive security coverage than any single tool alone
