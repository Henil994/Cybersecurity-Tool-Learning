# Day 03 – tcpdump Packet Capture and Analysis

## Objective
Learn command-line packet capture, filtering, saving, reading, and inspecting network traffic using tcpdump.

## Environment
- OS: Kali Linux
- Virtualization: VMware Workstation
- Tool: tcpdump 4.99.6
- Interface: `lo` (loopback)
- Target: Localhost (`127.0.0.1`)

## Practical Exercises

### 1. ICMP Capture
- Captured ICMP traffic using tcpdump.
- Generated traffic with ping.
- Observed 4 echo requests and 4 echo replies.

### 2. TCP and HTTP Capture
- Started a local Python HTTP server on port 8000.
- Captured TCP traffic.
- Identified SYN, SYN-ACK, ACK, PSH, and FIN flags.
- Observed the TCP connection lifecycle.

### 3. Save and Read PCAP
- Saved captured packets using `-w`.
- Read the saved capture using `-r`.
- Verified the captured TCP connections.

### 4. HTTP Payload Inspection
- Used `-A` to display readable packet contents.
- Identified HTTP GET requests and HTTP 200 OK responses.
- Observed HTTP headers and response data.

## Important Commands

```bash
sudo tcpdump -i lo icmp
sudo tcpdump -i lo -nn 'tcp port 8000'
sudo tcpdump -i lo -nn -w capture.pcap 'tcp port 8000'
tcpdump -nn -r capture.pcap
sudo tcpdump -nn -A -r capture.pcap 'tcp port 8000'
```

## Security Observations
- HTTP traffic is unencrypted and may expose sensitive information, including cookies.
- Exposed session cookies can create a session-hijacking risk.
- Running a Python HTTP server from a home directory can expose its directory listing.
- Use HTTPS and serve only from a dedicated, restricted directory.
- Do not publish raw PCAP files or unredacted sensitive traffic.

## Scope
All practical exercises were performed against localhost in an authorized lab environment.

## Status
Completed
