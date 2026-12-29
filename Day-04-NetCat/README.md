# Day 04 – Netcat (TCP Connection and Service Testing)

## Objective
Learn how to establish TCP connections, exchange data, inspect socket states, and test port connectivity using Netcat.

## Environment
- OS: Kali Linux
- Virtualization: VMware Workstation
- Tool: Netcat v1.10-50.1
- Target: Localhost (`127.0.0.1`)
- Port: 4444

## Practical Exercises

### 1. TCP Listener
Started a local TCP listener on port 4444.

### 2. TCP Client Connection
Connected to the listener from a second terminal and exchanged messages in both directions.

### 3. Connection Verification
Used `ss -tnp` to inspect the established TCP connection.

Observed:
- TCP state: ESTAB
- Server port: 4444
- Temporary client port: 36550

### 4. Listening Port Verification
Used `ss -lntp` to verify the listening socket and confirmed that the listener stopped after disconnecting.

### 5. Closed-Port Connectivity Test
Used Netcat zero-I/O mode to test port 4444 after stopping the listener.

Observed result: Connection refused.

## Important Commands

```bash
nc -h
nc -l -v -p 4444
nc -v 127.0.0.1 4444
ss -lntp
ss -tnp
nc -zv 127.0.0.1 4444
```

## Key Learnings
- Netcat can operate as a TCP client or listener.
- TCP connections support two-way communication.
- `ESTAB` indicates an established TCP connection.
- `ss` helps inspect listening and established sockets.
- `Connection refused` commonly indicates that no service is listening on the tested port.

## Scope
All exercises were performed locally on localhost in an authorized lab environment.

## Status
Completed
