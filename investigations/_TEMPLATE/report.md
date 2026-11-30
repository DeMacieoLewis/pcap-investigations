# Investigation XX: [Short Title]

**Analyst:** DeMacieo Lewis
**Date analyzed:** YYYY-MM-DD
**Traffic date:** YYYY-MM-DD
**Source:** [Malware-Traffic-Analysis.net exercise link]
**Tools:** Wireshark, VirusTotal

---

## 1. Executive Summary
_2–4 sentences a manager could read. What happened, which host was affected, how bad is it,
and what should be done?_

> Example style: On [date], a Windows host belonging to user [name] was infected with [malware
> family] after [how it started]. The host contacted [X] malicious servers. The host should be
> isolated, the user's credentials reset, and the listed IOCs blocked.

## 2. Infected Host Details
| Field | Value | How I found it |
|-------|-------|----------------|
| IP address | | |
| MAC address | | `dhcp` filter |
| Hostname | | `nbns` or `dhcp` filter |
| User account | | `kerberos.CNameString` filter |
| Operating system | | HTTP User-Agent |

## 3. Timeline of Events
| Time (UTC) | Event |
|------------|-------|
| HH:MM:SS | Host makes first suspicious request to ... |
| HH:MM:SS | File downloaded from ... |
| HH:MM:SS | Command-and-control (C2) traffic begins to ... |

## 4. Analysis / Findings
_Walk through what you saw, step by step. Include the Wireshark filter you used for each finding
and a screenshot._

### 4.1 Initial Activity
Filter used: `...`
What I saw:

![screenshot](screenshots/01-initial.png)

### 4.2 Malware Download / Payload
Filter used: `...`
What I saw:

### 4.3 Command-and-Control (C2) Traffic
Filter used: `...`
What I saw:

## 5. Indicators of Compromise (IOCs)
_Defang everything: `hxxp://`, `example[.]com`, `192.0.2[.]10`_

**IP addresses / ports**
- `x.x.x[.]x` port XXX — description

**Domains / URLs**
- `hxxp://bad-domain[.]com/path` — description

**File hashes (SHA256)**
- `hash` — filename — VirusTotal detection ratio (e.g., 45/72)

## 6. MITRE ATT&CK Mapping
| Tactic | Technique | ID | Evidence |
|--------|-----------|----|----------|
| Initial Access | Phishing | T1566 | |
| Command and Control | Application Layer Protocol: Web | T1071.001 | |

## 7. Recommendations
- Isolate the infected host from the network
- Reset credentials for the affected user
- Block the listed IOCs at the firewall / DNS / proxy
- Reimage the host
- _Add anything specific to this case_

## 8. What I Learned
_2–3 sentences. New filter, new protocol, something that confused you and how you figured it out.
Interviewers love this section._
