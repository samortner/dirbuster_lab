# DirBuster Web Enumeration Lab

## Overview
This project demonstrates web directory enumeration using "dirbuster" against a controlled test website.  
The objective was to identify hidden or unlinked directories and files as part of the analysis  phase of a web application security assessment.

All testing was performed against a website I own and was created specifically for this project.

---

## Tools & Environment
- Kali Linux (Virtual Machine)
- DirBuster (OWASP)
- VirtualBox

---

## Target Information
- Target URL: `http://testwebsite.com`
- Scope: Root web directory only in Apache
- Scan Type: Directory enumeration

---

## Scan Configuration
Due to limited system resources, a lightweight DirBuster configuration was used:

- Wordlist: `directory-list-1.0.txt`
- Threads: `15`
- Recursive scanning: Disabled
- File scanning: Enabled
- Directory scanning: Enabled

This configuration prioritizes stability and performance while still producing meaningful results.

---

## Results
The scan identified several accessible directories on the target website.

A full report is available in:
results/dirbuster_results.txt
