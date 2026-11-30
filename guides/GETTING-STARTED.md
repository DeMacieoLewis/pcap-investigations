# Getting Started: Your First PCAP Investigation

## Step 1: Set up a safe workspace (one time)
These captures contain **real malware traffic**. Opening them in Wireshark is safe, but files inside
them can be exported and run by accident, and Windows Defender may delete the downloads.
1. Install **VirtualBox** (free).
2. Create an **Ubuntu** virtual machine (4 GB RAM, 30 GB disk is enough).
3. Inside Ubuntu, install Wireshark:
   ```bash
   sudo apt update && sudo apt install wireshark -y
   ```
4. Do all downloads and analysis **inside the VM**, never on your main computer.

## Step 2: Pick an exercise
1. Go to **malware-traffic-analysis.net** → **Traffic Analysis Exercises**.
2. Start with an older, simpler exercise. Pick one that comes with questions and a separate answers file.
3. Download the PCAP zip. It is password-protected; the password is explained on the site's **About** page.

## Step 3: Investigate (aim for 1–3 hours)
1. Copy `investigations/_TEMPLATE` to a new folder, such as `investigations/01-short-name`.
2. Open the PCAP in Wireshark and set the time to UTC (see the cheat sheet).
3. Work through these questions in order and fill in the report as you go:
   - **Who is infected?** Find the IP, MAC, hostname and user (`dhcp`, `nbns`, `kerberos.CNameString`).
   - **Where did it start?** Look at the first web requests (`http.request or tls.handshake.type eq 1`).
   - **What was downloaded?** Check File → Export Objects → HTTP, then hash it and look it up on VirusTotal.
   - **Where does it phone home?** Look for repeated connections to the same IP or domain (Statistics → Conversations).
   - **Was data stolen?** Check `http.request.method == "POST"`, `ftp` and `smtp`.
4. Take a screenshot of each key finding and save it in `screenshots/`.

## Step 4: Check your work
Only after you've written your own answers, compare them with the exercise's answers file.
Add anything you missed to the "What I Learned" section. That's normal, and it shows growth.

## Step 5: Publish to GitHub
1. Create a free account at github.com.
2. Click **New repository**, name it `pcap-investigations`, set it to **Public**, and create it.
3. Click **Add file → Upload files** and drag in this whole folder, **but NOT the PCAP or zip files.**
4. Update the table in the main `README.md` with your new investigation.
5. Pin the repo on your profile.

## Step 6: Add it to your resume (after 2–3 investigations)
> **Network Traffic Investigations** | *Personal Project* | github.com/yourname/pcap-investigations
> - Analyzed [X] real-world malware traffic captures in Wireshark to identify infected hosts, malicious domains, and C2 activity
> - Wrote SOC-style incident reports with IOCs, event timelines, and MITRE ATT&CK mappings
> - Enriched indicators using VirusTotal and open-source threat intelligence

## Golden rules
- ❌ Never upload PCAPs or malware files to GitHub
- ❌ Never open exported files; only hash them
- ✅ Always defang IOCs in your reports
- ✅ Write your answers before looking at the answer key
