# Investigation (Practice): RedLine Stealer Infection

> **Worked example.** This report was written as a guided practice walkthrough to show the structure of a
> finished investigation. It is not part of the published portfolio.

**Date analyzed:** 2026-11-29
**Traffic date:** 2023-07-10
**Source:** Unit 42 Wireshark Quiz, "Crossing the Line" (RedLine Stealer), via Malware-Traffic-Analysis.net
**Tools:** Wireshark

---

## 1. Executive Summary
On 2023-07-10 at 22:39 UTC, the Windows computer **DESKTOP-9PEA63H**, used by **rwalters**, was infected
with **RedLine Stealer**, an information-stealing malware. Within three seconds of the first malicious
traffic, the malware downloaded its payload, connected to an attacker-controlled command-and-control (C2)
server, and sent out roughly 549 kB of data. The C2 server instructed it to collect saved browser data,
cryptocurrency wallets, sensitive files and cloud/API credentials. The host should be isolated and reimaged,
and every account and credential used on it should be treated as compromised and reset.

## 2. Infected Host Details
| Field | Value | How I found it |
|-------|-------|----------------|
| IP address | 10.7.10.47 | `dhcp` filter, Option (50) Requested IP Address |
| MAC address | 80:86:5b:ab:1e:c4 | `dhcp` filter, Client MAC address |
| Hostname | DESKTOP-9PEA63H | `dhcp` filter, Option (12) Host Name |
| User account | rwalters | `kerberos.CNameString` filter (CNameString applied as a column) |
| Domain | coolweathercoat.com | Kerberos realm / quiz LAN details |

## 3. Timeline of Events
| Time (UTC) | Event |
|------------|-------|
| 22:39:22 | Host requests an IP address via DHCP (computer starting up) |
| 22:39:32 | User `rwalters` logs in to the domain (Kerberos) |
| 22:39:47 | **First malicious traffic:** HTTP check-in `GET /?status=start&av=...` to 195.161.114[.]3 |
| 22:39:48 | Second check-in `GET /?status=install` to 195.161.114[.]3 |
| 22:39:49 | Payload download `GET /data/czx.jpg` from 92.118.151[.]9 |
| 22:39:50 | RedLine C2 connection to 194.26.135[.]119 on TCP port 12432; target list received and ~549 kB sent out |

## 4. Analysis / Findings

### 4.1 Identifying the infected host
Filter: `dhcp`
The first packet in the capture is a DHCP request from MAC `80:86:5b:ab:1e:c4` asking for `10.7.10.47` and
announcing the hostname `DESKTOP-9PEA63H`. Filtering on `kerberos.CNameString` showed computer-account
logins (`desktop-9pea63h$`) followed by the user account `rwalters` at 22:39:32.

![DHCP packet showing IP, MAC and hostname](screenshots/01-dhcp-hostname.png)

![Kerberos traffic showing user rwalters](screenshots/02-kerberos-username.png)

### 4.2 Finding unusual outbound connections
Filter: `tcp.flags.syn == 1 and tcp.flags.ack == 0 and !(ip.dst == 10.7.10.0/24)`
This shows every new connection the host opened to the internet. 23 connections appeared. Nearly all were to
Microsoft-related addresses on port 443 (normal Windows startup activity). Three stood out:
- Port 80 (unencrypted HTTP) to 195.161.114[.]3 and 92.118.151[.]9
- Port **12432**, a non-standard port, to 194.26.135[.]119

![Outbound connections, including port 12432](screenshots/03-outbound-connections.png)

### 4.3 Initial infection activity (loader)
Filter: `http.request`
Only three HTTP requests exist, all within two seconds. The first two send status messages
(`?status=start&av=...`, `?status=install`) to 195.161.114[.]3, consistent with a loader reporting its
progress, likely including the installed antivirus product. The third downloads `/data/czx.jpg` from
92.118.151[.]9. One second later, RedLine C2 traffic begins, so this "image" is most likely the RedLine
payload disguised with a `.jpg` extension.

![HTTP requests: status check-ins and czx.jpg download](screenshots/04-http-requests.png)

### 4.4 Command-and-control traffic and data theft
Filter: `ip.addr == 194.26.135.119`, then Follow → TCP Stream
The stream contains readable .NET/SOAP messages (`tempuri.org/Contract/MSValue...`), characteristic of
RedLine. The C2 server sent a configuration listing what to collect:
- Files on the Desktop and in Documents matching `*.txt`, `*.doc`, `*key*`, `*wallet*`, `*seed*`
- `User Data` folders for Chrome, Chromium, Edge, Opera, Brave, Vivaldi, Firefox, Thunderbird and dozens of other browsers
- Desktop crypto wallets (Armory, Atomic, Binance, Coinomi, Electrum, Ethereum, Exodus, Guarda, Jaxx, Monero)
- Crypto wallet browser extensions (MetaMask, Coinbase, Phantom, TronLink, Ronin and others)
- Environment variables holding API keys and credentials (AWS, Azure, GitHub, Docker, Slack, Stripe and others)
- Steam and Battle.net data

The stream totals about 549 kB, most of it sent by the infected host, consistent with stolen data being
exfiltrated over the C2 channel.

![C2 stream: RedLine messages and file/browser targets](screenshots/05-c2-stream-start.png)

![C2 stream: targeted crypto wallets](screenshots/06-c2-stream-wallets.png)

![C2 stream: targeted API keys and credentials](screenshots/07-c2-stream-credentials.png)

## 5. Indicators of Compromise (IOCs)
**IP addresses / ports**
- `195.161.114[.]3` port 80: loader status check-ins
- `92.118.151[.]9` port 80: payload download
- `194.26.135[.]119` port 12432: RedLine Stealer C2

**URLs**
- `hxxp://195.161.114[.]3/?status=start&av=...`
- `hxxp://195.161.114[.]3/?status=install`
- `hxxp://92.118.151[.]9/data/czx.jpg`

**File hashes (SHA256)**
- Not collected in this walkthrough. Next time: File → Export Objects → HTTP, then `sha256sum` and a VirusTotal lookup.

## 6. MITRE ATT&CK Mapping
| Tactic | Technique | ID | Evidence |
|--------|-----------|----|----------|
| Command and Control | Ingress Tool Transfer | T1105 | Payload downloaded from 92.118.151[.]9 |
| Defense Evasion | Masquerading: Masquerade File Type | T1036.008 | Payload named `czx.jpg` |
| Command and Control | Non-Standard Port | T1571 | C2 on TCP 12432 |
| Credential Access | Credentials from Web Browsers | T1555.003 | Browser `User Data` paths in C2 config |
| Credential Access | Unsecured Credentials | T1552 | API keys and tokens targeted |
| Collection | Data from Local System | T1005 | Desktop and Documents file patterns |
| Exfiltration | Exfiltration Over C2 Channel | T1041 | ~549 kB sent to the C2 server |

## 7. Recommendations
- Isolate DESKTOP-9PEA63H from the network and reimage it
- Reset all passwords for `rwalters`, including personal and web accounts saved in browsers, and revoke active sessions
- Rotate any API keys or cloud credentials stored on the host
- Move any cryptocurrency from wallets on the host to new wallets
- Block the three IOC addresses at the firewall/proxy and search network logs for other hosts contacting them
- Investigate how the loader got onto the host (the initial access was not visible in this capture)

## 8. What I Learned
- Filtering out normal traffic (ports 80/443 to known services) quickly exposes malicious connections.
- "Apply as Column" makes it easy to scan a field like CNameString across many packets.
- File extensions can lie: a `.jpg` download can be malware.
- In Follow TCP Stream, red text is what the client sent and blue text is what the server sent.
