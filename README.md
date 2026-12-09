# Pwned

My writeups for machines and challenges I've compromised on platforms like [Hack The Box](https://www.hackthebox.com/). Built as a learning log: every box gets a writeup covering enumeration, exploitation, privilege escalation and what I took away from it.

> **Note:** Only retired machines are published here, in line with each platform's rules. Flags are never included.

## Writeups

| Machine | Platform | OS | Difficulty | Key techniques | Date |
|---------|----------|----|------------|----------------|------|
| [Example](HackTheBox/Example.md) | HTB | Linux | Easy | Web enum, SUID abuse | 2026-12-09 |

## Repo structure

```
Pwned/
├── README.md
├── TEMPLATE.md
└── HackTheBox/
    └── <Machine-Name>.md
```

To add a new writeup, copy `TEMPLATE.md` into the platform folder, rename it after the machine, fill it in, and add a row to the table above.

## Methodology

1. **Recon:** full port scan, service and version detection
2. **Enumeration:** web content, shares, users, anything exposed
3. **Foothold:** identify and exploit the entry vulnerability
4. **Privilege escalation:** user, then root
5. **Documentation:** write it up, including dead ends and lessons learned

## Disclaimer

Everything here was performed against intentionally vulnerable machines in authorized lab environments. Do not use these techniques against systems you don't own or have explicit permission to test.
