# Nmap Lab 1: Enumerating Metasploitable 2

My first Nmap lab. I scanned a deliberately vulnerable machine to learn what each scan type does, what the results prove and what they don't.

**Date:** 21 December 2026

## Scope and setup

All scans ran against my own virtual machine on an isolated network. Nothing was exploited.

| Role | System | IP |
|---|---|---|
| Attacker | Kali Linux (Nmap 7.991) | 192.168.56.102 |
| Target | Metasploitable 2 | 192.168.56.101 |

Both run in VirtualBox on a **host-only network** (`192.168.56.0/24`), so the vulnerable target is not reachable from my Wi-Fi.

```bash
mkdir -p ~/nmap-lab/scans && cd ~/nmap-lab
```

## 1. Basic scan (top 1,000 TCP ports)

```bash
nmap -n --reason -oN scans/01-basic.txt 192.168.56.101
```

**Result:** 23 open ports, each answering with `syn-ack`.

My first notes, written before version detection:

- **23/tcp (telnet):** a protocol for two-way remote terminal sessions, sent in plain text.
- **1524/tcp (ingreslock):** named after the Ingres database. I suspected it could be a backdoor.
- **8180/tcp (unknown):** a mystery to solve.

**Lesson:** a port number is not the same as a service.

## 2. Version detection

```bash
nmap -n -sV --reason -oN scans/02-versions.txt 192.168.56.101
```

`-sV` probes each open port to identify the software behind it.

- **1524** is a **bindshell** (a root shell waiting for connections), as I suspected.
- **8180** is **Apache Tomcat**, a Java web server.
- **21** is vsftpd 2.3.4. A tampered release of this version contained a backdoor (CVE-2011-2523).
- **6667** is UnrealIRCd. This needs verification, as no version was shown.
- **80** is Apache 2.2.8, which is very old.

## 3. All TCP ports

```bash
sudo nmap -n -sS -p- --reason -oN scans/03-allports.txt 192.168.56.101
```

**Result:** 30 open ports. The full scan found 7 that the first scan missed:
`3632, 6697, 8787, 37945, 44336, 48817, 54863`

**Lesson:** the first scan isn't everything.

## 4. Investigating the new ports

```bash
sudo nmap -n -sS -sV -p 3632,6697,8787,37945,44336,48817,54863 --reason -oN scans/04-new-ports.txt 192.168.56.101
rpcinfo -p 192.168.56.101
```

`rpcbind` (port 111) maps RPC programs to the ports they listen on. It confirmed that 3 of the 4 high ports belonged to RPC services.

| Port | Service | Note |
|---|---|---|
| 3632 | distccd | Lead to verify: flaw in badly configured setups (CVE-2004-2687) |
| 6697 | UnrealIRCd | A second IRC door, alongside 6667 |
| 8787 | Ruby DRb | If unprotected, a client may be able to run code on the server |
| 37945 | nlockmgr | RPC |
| 44336 | Java RMI registry | Not an RPC service |
| 48817 | mountd | RPC |
| 54863 | status | RPC |

## 5. Default scripts and OS detection

```bash
sudo nmap -n -sS -sC -O -p 21,22,23,25,53,80,111,139,445,512,513,514,1099,1524,2049,2121,3306,3632,5432,5900,6000,6667,6697,8009,8180,8787,37945,44336,48817,54863 -oN scans/05-scripts-os.txt 192.168.56.101
```

`-sC` runs the default scripts of the Nmap Scripting Engine (NSE), which are small programs that ask follow-up questions. `-O` guesses the operating system.

The OS guess was Linux 2.6. Nmap warned it may be unreliable, because I listed no closed port.

## 6. UDP scan (top 20 ports)

```bash
sudo nmap -n -sU --top-ports 20 --reason -oN scans/06-udp.txt 192.168.56.101
```

| State | Ports | Evidence |
|---|---|---|
| open | 53, 137 | A reply came back |
| open\|filtered | 68, 69, 138 | No response, so not proven open |
| closed | 15 others | ICMP port unreachable |

## 7. SYN scan vs connect scan in Wireshark

```bash
sudo nmap -n -sS -p 22 192.168.56.101
nmap -n -sT -p 22 192.168.56.101
```

Display filter: `ip.addr == 192.168.56.101 && tcp`

| Step | `-sS` (SYN) | `-sT` (connect) |
|---|---|---|
| 1 | SYN | SYN |
| 2 | SYN, ACK | SYN, ACK |
| 3 | RST | ACK |
| 4 | | RST, ACK |

`-sS` is **half-open** because it never completes the handshake. Defenders can still detect both.

**SYN scan (`-sS`):**

![SYN scan](screenshots/syn-scan.png)

**SYN scan vs connect scan (`-sT`):**

![SYN scan vs connect scan](screenshots/syn-vs-connect.png)

## Key findings

| Port | Finding | Risk | Fix |
|---|---|---|---|
| 1524 | Root bindshell | Full control without logging in | Remove it and investigate as a compromise |
| 21 | vsftpd 2.3.4, anonymous login, plain text | Unauthorised file access, readable traffic, possible backdoor | Set `anonymous_enable=NO` in `vsftpd.conf`, use SFTP or FTPS, replace with a maintained version from a trusted source |
| 23 | Telnet | Passwords sent in plain text | Disable it and use SSH |
| 25 | SSLv2 supported, certificate expired in 2010 | Broken, obsolete encryption | Disable SSLv2, use current TLS, renew the certificate |
| 139, 445 | Samba 3.0.20, message signing disabled | Old version (check CVE-2007-2447), messages can be tampered with | Upgrade Samba and require signing |
| 8180 | Tomcat 5.5 | Very old, unsupported web server | Upgrade, restrict access |

Version numbers are leads, not proof. I did not test any of these vulnerabilities.

## Problems I hit

- **Ping failed (100% packet loss).** Kali was on a different network (`192.168.1.x`). Moving it to the host-only adapter fixed it.
- **Nmap crashed with a DNS resolver assertion.** Adding `-n` (no DNS resolution) avoided it.

## What I learned

- A default scan covers only 1,000 ports, so run `-p-` as well.
- `-sV` gives better evidence than a port-number guess.
- With UDP, silence does not mean open.
- Find broadly first, then examine narrowly.
