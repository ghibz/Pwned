# Cap

| | |
|---|---|
| **Platform** | Hack The Box |
| **OS** | Linux |
| **Difficulty** | Easy |
| **Date solved** | 2026-12-08 |

## Summary

An IDOR vulnerability in a web app's "Security Snapshot" feature allowed access to other users' packet captures. One capture contained plaintext FTP credentials, which were reused for SSH access. A misconfigured Linux capability (`cap_setuid`) on the Python 3.8 binary allowed privilege escalation to root.

**Attack chain:** IDOR → leaked FTP creds in pcap → SSH foothold → `cap_setuid` on python3.8 → root

## Tools used

- `nmap`
- `ffuf`
- Wireshark
- `ssh`

## Enumeration

### Port scan

```
nmap -sC -sV -p- -T4 -oA nmapscans/cap_machine <IP>
```

Notable results:

| Port | Service | Version | Notes |
|------|---------|---------|-------|
| 21 | FTP | vsFTPd 3.0.3 | |
| 22 | SSH | | |
| 80 | HTTP | | Hosts a custom web app |

### Service enumeration

Browsed to `http://<IP>` and tested available functions. Found a "Security Snapshot" feature with the URL format `http://<IP>/data/id`.

Fuzzed the root of the application:
```
ffuf -u http://<IP>/FUZZ -w /usr/share/wordlists/seclists/Discovery/Web-Content/common.txt
```
Only known/expected paths returned (`/data`, `/ip`, `/netstat`) — no new leads.

Fuzzed the `id` parameter of `/data/`:
```
ffuf -u http://<IP>/data/FUZZ -w /usr/share/wordlists/seclists/Fuzzing/4-digits-0000-9999.txt -mc 200
```
IDs `0000`, `0001`, and `0002` returned HTTP 200, indicating other users' snapshots were accessible.

## Foothold

### Vulnerability

**Insecure Direct Object Reference (IDOR):** the `/data/id` endpoint did not verify snapshot ownership, allowing any authenticated-or-not user to access other users' captured network data by simply incrementing the ID.

### Exploitation

Downloaded `0.pcap` and `1.pcap` from the exposed snapshot IDs. Inspected both in Wireshark:
- `1.pcap` — no POST requests or credentials found in TCP streams
- `0.pcap` — found a "Login successful" FTP packet; following the TCP stream revealed plaintext credentials:
  - Service: vsFTPd 3.0.3
  - User: `nathan`
  - Password: `Buck3tH4TF0RM3!`

Reused the credentials against SSH (also open per the port scan):
```
ssh nathan@<IP>
```
Authentication succeeded, granting an initial foothold as `nathan`.

## Privilege escalation: user

Access was gained directly via SSH using the credentials recovered from the pcap — no separate low-priv exploitation step was required to reach the user flag.

```
ls
cat user.txt
```

## Privilege escalation: root

Checked sudo rights:
```
sudo -l
```
Confirmed `nathan` has no sudo privileges.

Checked Linux capabilities on binaries system-wide:
```
getcap -r / 2>/dev/null
```

Output:
```
/usr/bin/python3.8 = cap_setuid,cap_net_bind_service+eip
/usr/bin/ping = cap_net_raw+ep
/usr/bin/traceroute6.iputils = cap_net_raw+ep
/usr/bin/mtr-packet = cap_net_raw+ep
/usr/lib/x86_64-linux-gnu/gstreamer1.0/gstreamer-1.0/gst-ptp-helper = cap_net_bind_service,cap_net_admin+ep
```

The `python3.8` binary carrying `cap_setuid` stood out — this capability allows a process to change its own UID, including to root, without needing sudo or SUID.

Exploited it with:
```
/usr/bin/python3.8 -c 'import os; os.setuid(0); os.system("/bin/bash")'
```
This sets the process UID to `0` via the capability, then spawns a bash shell that inherits root privileges.

Confirmed root access and retrieved the flag:
```
whoami
cd /root
ls
cat root.txt
```

## Lessons learned

- IDOR vulnerabilities can expose far more than expected — in this case, raw network captures containing plaintext credentials.
- Credential reuse across services (FTP → SSH) is extremely common and should always be tested.
- Linux capabilities are a subtler and often-overlooked privesc vector compared to SUID/sudo — `getcap -r / 2>/dev/null` should be a standard enumeration step.
- `cap_setuid` on an interpreter (Python, Perl, etc.) is effectively equivalent to full root access, since the interpreter can execute arbitrary code.

## Mitigations

- Implement proper access control/authorization checks on the `/data/id` endpoint rather than relying on sequential, guessable IDs.
- Avoid transmitting credentials in plaintext over FTP; use FTPS/SFTP instead.
- Remove unnecessary capabilities from binaries, especially `cap_setuid` on general-purpose interpreters — scope capabilities to the minimum required.
- Enforce unique credentials per service to limit the blast radius of a single credential leak.

## References

- [GTFOBins – Python](https://gtfobins.github.io/gtfobins/python/)

*Flags intentionally omitted.*
