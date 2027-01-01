# Day 06 – Web Content Discovery Using Gobuster

## 1. Objective

The objective of this practical exercise was to understand and perform web content discovery using Gobuster. The exercise focused on identifying hidden directories and files through wordlist-based enumeration on a controlled local web server.

The practical work included:
- Understanding Gobuster directory enumeration mode.
- Selecting and using a directory wordlist.
- Discovering directories and files using HTTP requests.
- Interpreting HTTP response status codes.
- Enumerating discovered directories individually.
- Saving scan results for evidence and documentation.

## 2. Lab Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Virtualization | VMware Workstation |
| Tool | Gobuster |
| Gobuster Version | 3.8.2 |
| Programming Language | Go 1.24.9 |
| Target | http://127.0.0.1:8000/ |
| Web Server | Python SimpleHTTPServer |
| Web Server Version | Python 3.14.7 |
| Wordlist | /usr/share/wordlists/dirb/common.txt |
| Wordlist Entries | 4,614 |
| Threads | 10 |
| Extensions Tested | html, txt, zip |
| Testing Scope | Localhost only |

## 3. Practical Exercises

### 3.1 Gobuster Installation Verification

Verified the installed Gobuster version:

```bash
gobuster version
```

**Observation:** Gobuster version 3.8.2 was installed successfully.

### 3.2 Understanding Gobuster Modes

Inspected the available Gobuster commands:

```bash
gobuster help
```

Important modes:
- `dir` – Directory and file enumeration.
- `vhost` – Virtual host enumeration.
- `dns` – DNS subdomain enumeration.
- `fuzz` – Web application fuzzing.

The directory enumeration mode was selected for this practical exercise.

### 3.3 Wordlist Selection

Inspected available wordlists:

```bash
ls /usr/share/wordlists/
```

Selected the DIRB common wordlist:

```bash
/usr/share/wordlists/dirb/common.txt
```

Checked the number of entries:

```bash
wc -l /usr/share/wordlists/dirb/common.txt
```

**Observation:** The selected wordlist contained 4,614 entries.

### 3.4 Local Lab Preparation

Created a controlled web application directory:

```bash
mkdir -p ~/gobuster-lab/{admin,backup,uploads}
```

Created test files:

```bash
touch ~/gobuster-lab/index.html ~/gobuster-lab/admin/login.html ~/gobuster-lab/backup/backup.zip ~/gobuster-lab/uploads/test.txt
```

Verified the test files:

```bash
find ~/gobuster-lab -type f
```

**Observation:** Four test files were created across the root and three subdirectories.

### 3.5 Starting the Local Web Server

Started the Python HTTP server:

```bash
cd ~/gobuster-lab && python3 -m http.server 8000 --bind 127.0.0.1
```

Verified the HTTP service:

```bash
curl -I http://127.0.0.1:8000/
```

**Observed response:** HTTP/1.0 200 OK.

The server was accessible through localhost on port 8000.

### 3.6 Root Directory Enumeration

Executed the initial Gobuster scan:

```bash
gobuster dir -u http://127.0.0.1:8000/ -w /usr/share/wordlists/dirb/common.txt -t 10 -x html,txt,zip -o ~/gobuster-lab/gobuster-results.txt
```

**Observed results:**

| Discovered Path | HTTP Status | Observation |
|---|---:|---|
| /admin | 301 | Redirected to /admin/ |
| /backup | 301 | Redirected to /backup/ |
| /index.html | 200 | Successful response |
| /uploads | 301 | Redirected to /uploads/ |

**Scan statistics:**
- Total requests: 18,452
- Threads: 10
- Wordlist entries: 4,614
- Extensions: html, txt, zip
- Completion: 100%

The duplicate `index.html` result appeared because the original wordlist entry and the extension-appended candidate were both tested.

### 3.7 Admin Directory Enumeration

Enumerated the discovered admin directory:

```bash
gobuster dir -u http://127.0.0.1:8000/admin/ -w /usr/share/wordlists/dirb/common.txt -t 10 -x html,txt
```

**Observed result:**

| Discovered Path | HTTP Status |
|---|---:|
| login.html | 200 |

This confirmed the discovery of `/admin/login.html`.

### 3.8 Backup Directory Enumeration

Enumerated the backup directory:

```bash
gobuster dir -u http://127.0.0.1:8000/backup/ -w /usr/share/wordlists/dirb/common.txt -t 10 -x html,txt,zip
```

**Observed result:**

| Discovered Path | HTTP Status |
|---|---:|
| backup.zip | 200 |

This confirmed the discovery of `/backup/backup.zip`.

### 3.9 Uploads Directory Enumeration

Enumerated the uploads directory:

```bash
gobuster dir -u http://127.0.0.1:8000/uploads/ -w /usr/share/wordlists/dirb/common.txt -t 10 -x html,txt
```

**Observed result:**

| Discovered Path | HTTP Status |
|---|---:|
| test.txt | 200 |

This confirmed the discovery of `/uploads/test.txt`.

### 3.10 Saving Enumeration Evidence

Saved the directory-specific results using the `-o` option:

```bash
gobuster dir -u http://127.0.0.1:8000/admin/ -w /usr/share/wordlists/dirb/common.txt -t 10 -x html,txt -o ~/gobuster-lab/admin-results.txt
```

```bash
gobuster dir -u http://127.0.0.1:8000/backup/ -w /usr/share/wordlists/dirb/common.txt -t 10 -x html,txt,zip -o ~/gobuster-lab/backup-results.txt
```

```bash
gobuster dir -u http://127.0.0.1:8000/uploads/ -w /usr/share/wordlists/dirb/common.txt -t 10 -x html,txt -o ~/gobuster-lab/uploads-results.txt
```

Verified the evidence files:

```bash
ls -lh ~/gobuster-lab/
```

**Observation:** Four scan-result files were present in the lab directory.

## 4. Important Commands and Options

| Command / Option | Purpose |
|---|---|
| `gobuster version` | Checks Gobuster version |
| `gobuster help` | Displays available modes |
| `gobuster dir` | Runs directory enumeration |
| `-u` | Specifies the target URL |
| `-w` | Specifies the wordlist |
| `-t` | Controls concurrent threads |
| `-x` | Specifies file extensions |
| `-o` | Saves scan results |
| `-s` | Specifies positive HTTP status codes |
| `-r` | Follows redirects |
| `-e` | Displays expanded URLs |

## 5. Key Security Learnings

1. **Directory Enumeration:** Wordlist-based enumeration helps identify accessible web paths that may not be linked from the website interface.

2. **HTTP Status Codes:** HTTP 200 indicates a successful response, while HTTP 301 indicates a permanent redirect.

3. **Wordlist Selection:** The effectiveness of enumeration depends partly on the quality and coverage of the selected wordlist.

4. **File Extension Testing:** The `-x` option allows testing for files with specified extensions.

5. **Backup File Exposure:** Publicly accessible backup archives may expose source code, configuration files, or sensitive application information.

6. **False Negatives:** Existing paths may remain undiscovered when they are missing from the wordlist or when server behaviour interferes with enumeration.

7. **Evidence Preservation:** Saving scan output helps maintain reproducible assessment records.

8. **Scan Limitations:** Gobuster directory mode does not automatically enumerate the contents of every discovered directory. Additional enumeration may be required.

9. **Responsible Testing:** Enumeration should be performed only against systems for which explicit authorization has been obtained.

## 6. Evidence

The following evidence files were created and verified:

| File | Description |
|---|---|
| `gobuster-results.txt` | Root directory enumeration results |
| `admin-results.txt` | Admin directory enumeration results |
| `backup-results.txt` | Backup directory enumeration results |
| `uploads-results.txt` | Uploads directory enumeration results |

All evidence files were stored in:

```text
~/gobuster-lab/
```

The test files and directory structure were also verified using the `find` command.

## 7. Knowledge Assessment

**Assessment Score: 5/5**

| Question | Assessment |
|---|---|
| Purpose of Gobuster dir mode | Correct |
| Difference between HTTP 200 and 301 | Correct |
| Purpose of wordlists | Correct |
| Reasons for missed directories | Correct |
| Responsible handling of exposed backup files | Correct |

**Result:** All five questions were answered correctly.

## 8. Scope and Authorization

This practical exercise was performed exclusively against a locally hosted Python HTTP server.

- Target: `127.0.0.1:8000`
- Testing environment: Kali Linux local lab.
- No public or third-party systems were scanned.
- Test directories and files were created specifically for this exercise.
- No real credentials or sensitive client information were involved.

## 9. Final Outcome

Successfully completed Day 06 of the Cybersecurity Tool Learning programme.

Practical skills developed:
- Gobuster installation and configuration verification.
- Web directory and file enumeration.
- Wordlist selection and extension-based discovery.
- HTTP response interpretation.
- Directory-specific enumeration.
- Saving and verifying scan evidence.
- Identifying potential web content exposure risks.

**Final Status: Completed**

**Tool:** Gobuster 3.8.2  
**Topic:** Web Content Discovery  
**Knowledge Assessment:** 5/5
