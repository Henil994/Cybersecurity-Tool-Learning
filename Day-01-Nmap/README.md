# Day 01 – Nmap Network Discovery and Port Scanning Lab

**Date:** 24 December 2026  
**Category:** Network Reconnaissance  
**Tool:** Nmap  
**Platform:** Kali Linux  
**Status:** Completed

---

## 1. Objective

Understand Nmap fundamentals and perform practical network reconnaissance, host discovery, TCP port scanning, and service/version detection in a controlled local environment.

## 2. Lab Environment

| Parameter | Details |
|---|---|
| Operating System | Kali Linux |
| Virtualization | VMware Workstation |
| Network Mode | NAT |
| Target | 127.0.0.1 (localhost) |
| Scanning Tool | Nmap 7.991 |
| Test Service | Python HTTP Server |
| Test Port | 8000 |

## 3. Practical Exercises

### Exercise 1: Nmap Version Verification

Command:

```bash
nmap --version
```

**Purpose:** Verify the installed Nmap version.

### Exercise 2: Host Discovery

Command:

```bash
nmap -sn 127.0.0.1
```

**Observation:**
- Target host was identified as up.
- One IP address was scanned.
- No normal port scan was performed.

**Learning:** The `-sn` option performs host discovery without a normal port scan.

### Exercise 3: Service and Version Detection

Started a local Python HTTP server:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Performed service detection:

```bash
nmap -sV -p 8000 127.0.0.1
```

**Observed Results:**

| Parameter | Result |
|---|---|
| Host | 127.0.0.1 |
| Port | 8000/tcp |
| State | Open |
| Service | HTTP |
| Detected Software | SimpleHTTPServer 0.6 |
| Python Version | 3.14.7 |

### Exercise 4: Open and Closed Port Comparison

Scanned port 8000:

```bash
nmap -p 8000 127.0.0.1
```

Result: `8000/tcp open`

Scanned port 9000:

```bash
nmap -p 9000 127.0.0.1
```

Result: `9000/tcp closed`

**Analysis:**
- Port 8000 was open because the Python HTTP server was listening on it.
- Port 9000 was closed because no application was listening on that port.
- The target host was reachable in both scans.

## 4. Important Nmap Options Learned

| Option | Purpose |
|---|---|
| `-sn` | Host discovery without a normal port scan |
| `-p` | Specify target ports |
| `-sV` | Service and version detection |
| `-oN` | Save scan output in normal format |

## 5. Key Security Learnings

1. Nmap is useful for network reconnaissance and attack-surface discovery.
2. Host discovery helps identify reachable systems.
3. Port scanning identifies accessible TCP services.
4. Service detection helps identify software and version information.
5. Open ports do not automatically indicate vulnerabilities.
6. Security professionals must investigate service configuration, software versions and security controls before determining risk.

## 6. Evidence

The following evidence files are included in this repository:

- `nmap-results.txt` – Actual Nmap service/version detection output.
- `nmap-scan.png` – Screenshot of the Nmap scan.

## 7. Knowledge Assessment

**Quiz Score: 4.5/5**

Topics assessed:
- Nmap fundamentals
- Host discovery
- Open and closed port states
- Service/version detection
- Security interpretation of exposed ports

## 8. Scope and Authorization

All practical exercises were performed against the local loopback interface (`127.0.0.1`) in a controlled Kali Linux lab environment.

No external systems or unauthorized targets were scanned.

## 9. Final Outcome

Successfully completed introductory Nmap network reconnaissance exercises, including host discovery, TCP port scanning, service/version detection and port-state comparison.

**Day 01 Status: Completed**

---

*Part of the Cybersecurity Tool Learning Program – Hands-on VAPT Skill Development.*
