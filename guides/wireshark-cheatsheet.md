# Wireshark Cheat Sheet for Malware Traffic Analysis

## Find the infected host
| Goal | Filter |
|------|--------|
| Hostname + MAC address | `dhcp` → expand *Option 12: Host Name* |
| Hostname (older Windows traffic) | `nbns` |
| Windows user account name | `kerberos.CNameString` → add it as a column |
| Operating system / browser | `http.request` → look at the *User-Agent* header |

## Find suspicious web traffic
| Goal | Filter |
|------|--------|
| All web requests (HTTP + HTTPS domains) | `(http.request or tls.handshake.type eq 1) and !(ssdp)` |
| Only HTTP requests | `http.request` |
| Data being sent out (uploads/stolen data) | `http.request.method == "POST"` |
| HTTPS domain names | `tls.handshake.extensions_server_name` → add as a column |
| DNS lookups | `dns.flags.response == 0` |
| Traffic to/from one IP | `ip.addr == 10.0.0.5` |

## Other useful filters
| Goal | Filter |
|------|--------|
| New TCP connections | `tcp.flags.syn == 1 and tcp.flags.ack == 0` |
| Email traffic | `smtp or imap or pop` |
| File sharing (Windows) | `smb or smb2` |
| FTP (often used to steal data) | `ftp or ftp-data` |
| Hide noisy local traffic | `!(arp or ssdp or llmnr or mdns)` |

## Useful menus
- **Statistics → Conversations**: which IPs talked the most
- **Statistics → Protocol Hierarchy**: what kinds of traffic are in the file
- **Statistics → Endpoints**: every IP in the capture
- **File → Export Objects → HTTP**: files downloaded over HTTP (⚠️ these can be real malware; only hash them, never open them)
- **Right-click a packet → Follow → TCP Stream**: read the whole conversation as text

## Make Wireshark easier to read
1. **View → Time Display Format → UTC Date and Time of Day**
2. Add columns: right-click a field → **Apply as Column** (e.g., `Host`, `Server Name`)
3. Save these as a profile: **Edit → Configuration Profiles**

## Hash a file and look it up
```bash
sha256sum suspicious_file.exe
```
Paste the hash (not the file) into virustotal.com.

## Defanging IOCs
| Normal | Defanged |
|--------|----------|
| `http://evil.com` | `hxxp://evil[.]com` |
| `192.168.1.10` | `192.168.1[.]10` |
