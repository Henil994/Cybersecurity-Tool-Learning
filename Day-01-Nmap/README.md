# Day 01 – Nmap Network Discovery Lab

## Objective
Learn Nmap fundamentals, host discovery, port scanning and service/version detection.

## Environment
- Operating System: Kali Linux
- Virtualization: VMware Workstation
- Network Mode: NAT
- Target: 127.0.0.1
- Tool: Nmap

## Practical Exercise

Started a local Python HTTP server:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Performed service detection:

```bash
nmap -sV -p 8000 127.0.0.1
```

## Observed Results

| Parameter | Result |
|---|---|
| Host | 127.0.0.1 |
| Host Status | Up |
| Port | 8000/tcp |
| State | Open |
| Service | HTTP |
| Software | SimpleHTTPServer 0.6 |
| Python Version | 3.14.7 |

## Key Learning
- Host discovery
- TCP port scanning
- Service detection
- Version identification
- HTTP response analysis

## Security Relevance
Nmap helps security professionals identify exposed network services during authorized VAPT assessments.

## Scope
Testing performed against the local loopback interface only.

## Practical Status
Service detection demonstrated. Additional Nmap exercises are pending.
