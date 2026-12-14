# Chemistry

| | |
|---|---|
| **Platform** | Hack The Box |
| **OS** | Linux |
| **Difficulty** | Easy |
| **Release / Retired** | 2024-10-19 |
| **Date solved** | 2026-12-14 |
| **IP** | 10.129.231.170 |

## Summary

Chemistry is an Easy-rated Linux machine built around a Flask web application that lets users upload Crystallographic Information Files (CIF) for analysis. The application uses the `pymatgen` Python library to parse uploaded CIF files, which is vulnerable to an insecure deserialization/code-execution flaw. Exploiting this flaw grants a reverse shell as the low-privileged `app` user. A SQLite database recovered from the app's instance folder contains MD5 password hashes for several users; cracking one of these with `hashcat` and `rockyou.txt` yields valid SSH credentials for the user `rosa`. From there, a second web service bound to localhost on port 8080 is found to be an outdated version of `aiohttp` vulnerable to a directory traversal flaw, which is used to read the root flag directly off disk.

**Attack chain:** nmap scan (SSH + unknown UPnP-flagged port) → register on web app on port 5000 → identify CIF upload feature → CVE-2024-23346 (pymatgen insecure CIF processing) → malicious `.cif` payload → reverse shell as `app` → exfiltrate `database.db` → crack MD5 hash with hashcat/rockyou → SSH as `rosa` (user flag) → discover internal service on port 8080 → CVE-2024-23334 (aiohttp `follow_symlinks` directory traversal) → read `/root/root.txt` directly (root flag).

## Tools used

- nmap
- Burp Suite
- netcat
- hashcat (rockyou.txt wordlist)
- sqlite3
- curl
- Google / CVE research

## Enumeration

### Port scan

```
nmap -sC -sV -p- -T4 -oN nmapscans/chemistry_scan 10.129.231.170
```

Notable results:

| Port | Service | Version | Notes |
|------|---------|---------|-------|
| 22 | SSH | | |
| 5000 | UPnP (as flagged by nmap) | | Actually a web application; UPnP is a protocol that lets devices auto-discover each other and open router ports without manual configuration. Devices commonly reporting it include routers, gateways, smart TVs, servers, printers, and IoT devices |

### Service enumeration

Browsing to `http://10.129.231.170:5000` presented a login/registration page. Registered with `test:test`, which granted access to `/dashboard`. The dashboard allows uploading a CIF (Crystallographic Information File) for analysis, with an example file provided. Inspecting the download button in Burp Suite revealed the example file is served from `/static/example.cif`.

## Foothold

### Vulnerability

Searching for "CIF file vulnerability" surfaced **CVE-2024-23346**, a remote code execution vulnerability in the `pymatgen` Python library (versions prior to 2024.2.20). A specific CIF-parsing function insecurely processes untrusted input from uploaded files, allowing arbitrary code execution.

### Exploitation

1. Used the proof-of-concept from the official GitHub Security Advisory (`materialsproject/pymatgen` GHSA-vgv8-5cpj-qj2f) as a base.
2. Inserted a reverse shell command into the `_space_group_magn.transform_BNS_Pp_abc` field of a crafted CIF file:
