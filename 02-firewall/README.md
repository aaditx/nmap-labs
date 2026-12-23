# Nmap Lab 2: Firewalls and Host Discovery

In Lab 1 I scanned a target. In Lab 2 I became the defender: I added firewall rules on the target and watched how each rule changed what Nmap reported.

**Date:** 22 December 2026

## Scope and setup

Same isolated lab as [Lab 1](../01-metasploitable2/): Kali Linux (192.168.56.102) scanning Metasploitable 2 (192.168.56.101) over a VirtualBox host-only network. The firewall rules were added on my own target VM and removed at the end.

```bash
mkdir -p ~/nmap-lab2/scans && cd ~/nmap-lab2
```

## Background: `-sS` vs `-sT`

Both scans ask "is this TCP port open?". They differ in how far they take the handshake.

| Step | `-sS` (SYN, half-open) | `-sT` (connect, full) |
|---|---|---|
| 1 | SYN | SYN |
| 2 | SYN-ACK | SYN-ACK |
| 3 | RST (hang up) | ACK (connection established) |
| 4 | none | RST-ACK |

`-sS` crafts its own raw packets, so it normally needs `sudo`. `-sT` uses the operating system's normal connection function, so it does not.

## 1. Baseline: no firewall

On Metasploitable:

```bash
sudo iptables -L -n -v
```

- `iptables` is the Linux firewall tool.
- `-L` lists the rules.
- `-n` shows numbers and skips DNS lookups.
- `-v` is verbose and adds packet counters.

All three chains (INPUT, FORWARD, OUTPUT) had **no rules** and a policy of `ACCEPT`.

On Kali:

```bash
sudo nmap -n -sS -p 80,8180 --reason -oN scans/01-baseline.txt 192.168.56.101
```

**Result:** 80 and 8180 were both `open` (`syn-ack`), scanned in 0.12 s.

## 2. DROP: silence

```bash
sudo iptables -A INPUT -p tcp --dport 80 -j DROP
sudo nmap -n -sS -p 80,8180 --reason -oN scans/02-drop.txt 192.168.56.101
```

The rule discards any incoming TCP packet to port 80 without replying.

**Result:** port 80 was `filtered` (reason `no-response`) and 8180 stayed `open`. The scan took 1.33 s, because Nmap waited and retried when nothing came back.

![iptables listing with the DROP rule](screenshots/iptables-drop-rule.png)

![DROP scan: port 80 filtered](screenshots/drop-scan.png)

## 3. REJECT with TCP reset: a definite answer

```bash
sudo iptables -D INPUT -p tcp --dport 80 -j DROP
sudo iptables -A INPUT -p tcp --dport 80 -j REJECT --reject-with tcp-reset
sudo nmap -n -sS -p 80,8180 -oN scans/03-reject-reset.txt 192.168.56.101
```

**Result:** port 80 was `closed`, 8180 stayed `open`, and the scan took 0.10 s. I forgot `--reason` on this run, so the reason column was not recorded. The target should have answered with a reset (RST).

![REJECT scan: port 80 closed](screenshots/reject-scan.png)

| Rule on port 80 | State | Reason | Time |
|---|---|---|---|
| None | open | syn-ack | 0.12 s |
| DROP | filtered | no-response | 1.33 s |
| REJECT (tcp-reset) | closed | not recorded | 0.10 s |

**Takeaway:** `closed` is a definite answer, because the host is alive and nothing listens there. `filtered` is a question mark and slows the scan down. Defenders often prefer DROP because it tells an attacker less and wastes their time.

## 4. Trying to hide the whole host

```bash
sudo iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
sudo nmap -n -sS -p 8180 --reason 192.168.56.101
```

I expected the host to disappear. It didn't. Nmap still said the host was up, with the reason `arp-response`.

**Why:** Kali and Metasploitable share one network, and on the same network Nmap discovers hosts with ARP before trying anything else. ARP works below IP, so an `iptables` rule about ICMP never sees it.

### Forcing a ping-only discovery

```bash
sudo nmap -n -sn -PE --disable-arp-ping --reason 192.168.56.101
```

- `-sn`: host discovery only, no port scan
- `-PE`: use an ICMP echo request (a ping)
- `--disable-arp-ping`: do not use ARP

**Result:** `Host seems down` after 2.05 s, with 0 hosts up.

![-PE ping-only scan: host seems down](screenshots/pe-scan.png)

### Skipping discovery with `-Pn`

```bash
sudo nmap -n -sS -Pn -p 8180 --reason 192.168.56.101
```

**Result:** port 8180 was `open` (`syn-ack`) in 0.10 s. The host had been alive the whole time.

![-Pn scan: port 8180 open](screenshots/pn-scan.png)

| Flag | Meaning | Analogy |
|---|---|---|
| `-PE` | Send an ICMP echo request and wait for a reply | Ring the doorbell |
| `-Pn` | Skip discovery and scan ports anyway | Try the door handles |

**Takeaway:** the ICMP rule blocked ping. It did not block TCP traffic or ARP. "Host seems down" means the host did not answer that one probe, not that nothing is there.

The output still said `arp-response` even with `-Pn`. My best explanation is that Kali needs the target's MAC address to send raw packets on the same network, so it uses ARP behind the scenes. I have not verified this.

## 5. Clean-up

```bash
sudo iptables -F
sudo iptables -L -n -v
```

`-F` flushes all rules. Afterwards all three chains were empty again with a policy of `ACCEPT`.

## Side investigation: why did `-sS` work without sudo?

My `-sS` scans ran without `sudo`, which I had predicted would fail. What I found:

- `/usr/bin/nmap` on Kali is a 165-byte wrapper script. For a non-root user it runs the real binary with `--privileged`.
- The real binary, `/usr/lib/nmap/nmap`, has the capability `cap_net_raw`, which allows raw packets.
- The shell also exports `NMAP_PRIVILEGED=""` from `/etc/profile.d/nmap.sh`.

Other systems are not set up like this, so my published commands keep `sudo`.

## What I learned

- Firewall rules show up in Nmap as states: `open`, `closed`, `filtered`.
- DROP and REJECT look very different to a scanner, in both result and speed.
- Blocking ping hides a host only from ping.
- Never treat "Host seems down" as proof that nothing is there.
- My predictions were right on firewall behaviour and wrong on `sudo`. Investigating the wrong one taught me more.

## Limitations

I did not separately test the ICMP block with a plain `ping`. I scanned only two ports and did not test blocking all TCP traffic.
