# PCAP Investigations

This is where I keep my write-ups from analyzing malware traffic captures in Wireshark. Each capture comes from [malware-traffic-analysis.net](https://www.malware-traffic-analysis.net/), and I write each one up as an incident report: which machine got infected, how it happened, what it talked to, and what I'd do about it.

I'm doing this to get better at the kind of triage a Tier 1 SOC analyst does, and to practice writing reports that someone else could actually act on.

DeMacieo Lewis, B.S. Cybersecurity Management & Analytics, Virginia Tech · [LinkedIn](https://linkedin.com/in/demacieo-lewis)

## Investigations

| # | Traffic date | Title | Malware / activity | Report |
|---|--------------|-------|--------------------|--------|
| 01 | 2026-11-30 | Crossing the Line (YOUnit 42 quiz), guided walkthrough | RedLine Stealer | [Report](investigations/01-redline-stealer/report.md) |
| 02 | | | | |
| 03 | | | | |

## How I approach each one

Every report follows the same layout: a short summary up top, details on the infected host, a timeline, findings with the filters and screenshots that back them up, IOCs, a MITRE ATT&CK mapping and recommendations. At the end there's a "What I Learned" section where I note anything I missed or had to figure out.

My full process is in [guides/GETTING-STARTED.md](guides/GETTING-STARTED.md), and the Wireshark filters I keep coming back to are in [guides/wireshark-cheatsheet.md](guides/wireshark-cheatsheet.md).

## Tools

- **Wireshark** for the packet analysis itself
- **VirusTotal** for checking file hashes, domains and IPs
- **AbuseIPDB and URLhaus** for more context on IPs and URLs
- **MITRE ATT&CK** for mapping what I see to known attacker techniques
- **An Ubuntu VM in VirtualBox**, so none of this touches my main machine

## A note on safety

These captures contain real malware traffic, so the PCAPs and anything exported from them are not in this repo. All the analysis happens in an isolated VM. IOCs in the reports are defanged (`hxxp://bad[.]com`, `192.0.2[.]10`) so nobody clicks one by accident.
