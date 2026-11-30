# Network Traffic Investigations (PCAP Analysis)

Hands-on network forensics write-ups from analyzing real malware traffic captures with **Wireshark**.
Each investigation is written as a SOC-style incident report: what happened, who was infected,
indicators of compromise (IOCs), and a timeline of events.

**Author:** DeMacieo Lewis · B.S. Cybersecurity Management & Analytics, Virginia Tech
**Connect:** [LinkedIn](https://linkedin.com/in/demacieo-lewis)

---

## Goals
- Build practical skills in network traffic analysis and incident triage
- Practice identifying infected hosts, malicious domains/IPs, and malware behavior
- Write clear, professional incident reports like a Tier 1 SOC analyst

## Tools Used
| Tool | Purpose |
|------|---------|
| Wireshark | Packet capture analysis |
| VirusTotal | Hash, domain, and IP reputation lookups |
| AbuseIPDB / URLhaus | Threat intelligence on IPs and URLs |
| MITRE ATT&CK | Mapping observed behavior to attacker techniques |
| Linux VM (Ubuntu) | Isolated analysis environment |

## Investigations
| # | Date of Traffic | Title | Malware / Activity | Report |
|---|-----------------|-------|--------------------|--------|
| 01 | 2026-11-30 | Crossing the Line (YOUnit 42 quiz) - guided walkthrough | RedLine Stealer | [Report](investigations/01-redline-stealer/report.md) |
| 02 | | | | |
| 03 | | | | |

## Skills Demonstrated
- Packet analysis (HTTP, HTTPS/TLS, DNS, DHCP, NBNS, Kerberos, SMB)
- Host identification (IP, MAC, hostname, user account)
- IOC extraction and threat intelligence enrichment
- Incident timeline reconstruction
- Technical writing and reporting

## Resources
- Traffic source: [Malware-Traffic-Analysis.net](https://www.malware-traffic-analysis.net/) by Brad Duncan
- [My Wireshark filter cheat sheet](guides/wireshark-cheatsheet.md)

## Safety Note
PCAP files in these exercises contain real malware traffic. They are **not** included in this repo.
All analysis was done in an isolated virtual machine. IOCs are "defanged" (e.g., `hxxp://bad[.]com`)
so they can't be clicked accidentally.
