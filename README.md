# Nmap Network Scan Report

## Objective
Learn how to identify open ports and running services using Nmap, and
document the results in a short security report.

## Tools
- Nmap 7.993
- Operating system: Windows

## Methodology

### 1. Service and version detection on a test server
Command: 'nmap -sV scanme.nmap.org'

This scan finds open ports and identifies the software and version
running on each one. The target, scanme.nmap.org, is a public server
provided by the Nmap project for testing.

![Version scan](scan2-versions.png)

### 2. Scan of my own machine
Command: 'nmap 127.0.0.1'

127.0.0.1 is the local address of my own computer. This scan shows
which services are listening on it.

![Local scan](scan3-local.png)

The full raw output of the scan is available here:
[scan-results.txt](scan-results.txt)

## Findings

### scanme.nmap.org

| Port | Service | Version | Risk if exposed |
|------|---------|---------|-----------------|
| (22) | (ssh) | OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 (Ubuntu Linux; protocol 2.0) | Attackers try to guess passwords, so it needs strong authentication and up-to-date software. |
| (80) | (http) | Apache httpd 2.4.7 ((Ubuntu)) | Data sent can be intercepted, and the web software may have known vulnerabilities. |
| (135) | (msrpc) | - | Often targeted by attackers if reachable from the internet. |
| (139) | (netbios-ssn) |-| Can leak information about the network. |
| (445) | (microsoft-ds) | - | Very targeted by attackers (the WannaCry ransomware used SMB).|
| (593) | (http-rpc-epmap) | - |Attackers can use it to find out what services a machine runs, so it shouldn't be reachable from the internet. |
| (1068) | (instl_bootc) | - | Rarely needed today, so an open port is worth investigating and closing if unused. |
| (4444) | (krb524) | - | Unknown services on 4444 deserve a check, since it's a common attacker port. |
| (5800) | (vnc-http) | - | Anyone who can reach it and guess the password could see or control the screen. |
| (5900) | (vnc) | - | Heavily targeted, so it must be password-protected and never exposed to the internet. |
| (9929) | (nping-echo ) | Nping echo | Low risk here, it exists for testing. In general, unneeded services should be closed. |
### My local machine

Several ports were open ssh and nping-echo , mostly Windows system services used for file sharing and communication on a local network. They should not be exposed to the internet.

## What I learned
- The difference between an open, closed and filtered port
- How to identify service versions with the -sV option
- Why outdated software versions are a security risk
- I learned that even a personal computer can expose services I didn't know about.
- That my own laptop had remote access ports (VNC) open, which I
  hadn't expected

## Limits and next steps
- This was a basic scan, without vulnerability analysis
- Next step: scan a deliberately vulnerable virtual machine and write
  a full vulnerability report
- Next step: analyze network traffic with Wireshark

## Legal note
All scans were performed only on my own computer and on
scanme.nmap.org, which is intended for testing. Personal information
was removed from the screenshots.
