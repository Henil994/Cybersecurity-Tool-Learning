# Day 02 – Wireshark Network Traffic Analysis

## Objective
Learn packet capture, protocol analysis, TCP communication, DNS resolution, HTTP requests and TLS handshakes.

## Environment
- Operating System: Kali Linux
- Virtualization: VMware Workstation
- Network Mode: NAT
- Tool: Wireshark
- Interfaces: Loopback (lo), Ethernet (eth0)

## Practical Exercises

### 1. TCP Traffic Analysis
Captured local traffic between 127.0.0.1 and port 8000.

Display filter:
```text
tcp.port == 8000
```

### 2. TCP Three-Way Handshake
- SYN: Client requests a connection.
- SYN-ACK: Server acknowledges the request.
- ACK: Client completes the handshake.

Filters:
```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

### 3. HTTP Analysis
Observed:
- HTTP GET request
- HTTP 200 OK response
- HTTP 404 Not Found response

Filter:
```text
http
```

### 4. DNS Analysis
Inspected DNS queries and responses, including A and AAAA records.

Filter:
```text
dns
```

### 5. TLS Analysis
Inspected TLS Client Hello, Server Hello and encrypted Application Data.

Filter:
```text
tls
```

## Key Learning
- Packet capture and interface selection
- TCP flags and connection lifecycle
- HTTP request and response inspection
- DNS query and response analysis
- TLS handshake and encrypted communication
- Wireshark display filters

## Security Relevance
Wireshark helps security professionals investigate network communication, troubleshoot connectivity and analyze suspicious traffic during authorized security assessments.

## Scope
Practical testing was performed on the local Kali VM and its own network traffic.

## Status
Core Wireshark practical exercises demonstrated.
