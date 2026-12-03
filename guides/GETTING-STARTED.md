# How I work through a PCAP

These are my notes on how I set up and work through each exercise. They're mostly for me, but if you're just starting out with malware-traffic-analysis.net, they might help you too.

## Setup

Everything runs in an Ubuntu VM in VirtualBox (4 GB of RAM and a 30 GB disk is plenty). The captures are real malware traffic. Opening them in Wireshark is fine, but you can export the files inside them, and I don't want any of that on my actual laptop. Windows Defender also tends to delete the zips before you can open them, which is another reason to keep everything in the VM.

To install Wireshark on Ubuntu:

```bash
sudo apt update && sudo apt install wireshark -y
```

## Picking an exercise

Every exercise comes from Brad Duncan's [malware-traffic-analysis.net](https://www.malware-traffic-analysis.net/), under Traffic Analysis Exercises. I start with the older ones because they're simpler, and I only pick ones that have a separate answers file so I can check myself afterward. The zips are password protected, and the About page tells you how to get the password.

## Working the capture

I copy `investigations/_TEMPLATE` to a new folder (like `investigations/02-whatever`) and fill in the report as I go instead of saving it all for the end.

The first thing I do in Wireshark is set the time display to UTC so my timeline lines up with the answer key. Then I go through roughly the same questions every time:

1. **Which machine is infected?** I want its IP, MAC address, hostname and user account. `dhcp`, `nbns` and `kerberos.CNameString` usually get me all four.
2. **How did it start?** I look at the first web traffic with `http.request or tls.handshake.type eq 1`.
3. **Did it download anything?** I check File > Export Objects > HTTP, hash whatever is there and look the hash up on VirusTotal. I never open the file itself.
4. **What is it talking to?** I use Statistics > Conversations. Repeated connections to the same IP or domain are usually C2.
5. **Did anything leave the network?** I check POST requests, FTP and SMTP.

I screenshot anything I'd want to point to in the report and put it in that folder's `screenshots/`.

The filters I use most are in my [cheat sheet](wireshark-cheatsheet.md).

## Checking my answers

I don't open the answer key until my report is written. Anything I missed goes in the "What I Learned" section at the bottom of the report. I don't just quietly fix it.

## Rules I stick to

- No PCAPs, zips or exported files go in this repo (the `.gitignore` blocks them anyway).
- Exported files get hashed, never opened.
- IOCs are defanged in every report (`hxxp://`, `evil[.]com`).
