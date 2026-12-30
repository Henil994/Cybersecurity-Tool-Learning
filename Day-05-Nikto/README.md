# Day 05 – Nikto Web Server Security Scanning

## Objective
Learn web-server security scanning, identify potential security misconfigurations, and manually verify scanner findings.

## Environment
- OS: Kali Linux
- Virtualization: VMware Workstation
- Tool: Nikto 2.6.0
- Target: Localhost (`127.0.0.1`)
- Port: 8000
- Web Server: Python SimpleHTTPServer

## Practical Exercises

### 1. Local Web Server Setup
- Created a dedicated directory named `nikto-lab`.
- Created a test HTML page.
- Started a local Python HTTP server on port 8000.

### 2. Web Server Verification
Used curl to verify the HTTP response.

Observed:
- HTTP status: 200 OK
- Server: SimpleHTTP/0.6 Python/3.14.7
- Content type: text/html

### 3. Nikto Security Scan
Executed a Nikto scan against the local web server.

```bash
nikto -h http://127.0.0.1:8000
```

Identified:
- Missing Content-Security-Policy header.
- Missing X-Content-Type-Options header.
- Missing Strict-Transport-Security header.
- Missing Referrer-Policy header.
- Missing Permissions-Policy header.
- Server banner flagged by Nikto as potentially outdated.

### 4. Manual Verification
Used curl to inspect HTTP response headers and verify the missing security headers.

```bash
curl -I http://127.0.0.1:8000/
```

### 5. Security Analysis
- Missing security headers can reduce browser-side security protections.
- HSTS is relevant to HTTPS deployments.
- Scanner findings require manual verification.
- Server-banner identification alone does not prove a vulnerable version.
- Nikto findings may include informational observations and false positives.

## Key Commands

```bash
nikto -Version
nikto -h http://127.0.0.1:8000
curl -I http://127.0.0.1:8000/
```

## Scope
All testing was performed against a locally hosted web server in an authorized lab environment.

## Status
Completed
