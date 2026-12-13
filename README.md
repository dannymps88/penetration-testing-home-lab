# Building an Isolated Penetration Testing Lab

**Project 01 | Cybersecurity portfolio | 5 December 2026**

## Overview
I built a two-machine virtual laboratory using Kali Linux, Metasploitable 2 and Oracle VirtualBox. The objective was to establish a repeatable, authorised environment for future security assessment exercises while keeping the intentionally vulnerable target separate from external networks.

This case study documents the lab build, technical troubleshooting and connectivity validation. It is not a completed penetration test.

## Results

| Milestone | Result |
|---|---|
| Both virtual machines booted | Passed |
| Kali package upgrade | Completed (reported) |
| Guest-to-guest IPv4 connectivity | 4/4 replies |
| Packet loss | 0% |
| Mean round-trip time | 3.346 ms |
| Network isolation and reboot persistence | Independent validation pending |

## Environment

| Component | Configuration |
|---|---|
| Host | Windows 64-bit, Intel Core i5-1235U, 8 GB RAM |
| Hypervisor | Oracle VirtualBox |
| Assessment VM | Kali Linux, 2 GB RAM / 2 vCPUs |
| Training VM | Metasploitable 2, 512 MB RAM / 1 vCPU |
| Intended lab network | Shared isolated virtual network |

## Technical documentation
- [Project brief and scope](docs/01-project-brief.md)
- [Lab architecture and deployment](docs/02-lab-architecture.md)
- [Troubleshooting and change log](docs/03-troubleshooting.md)
- [Validation and evidence](docs/04-validation.md)
- [Final case study](docs/05-final-report.md)

## Skills demonstrated
Virtualisation, Linux administration, IPv4 addressing and subnetting, virtual network configuration, NetworkManager, package management, systematic fault diagnosis, evidence collection and technical reporting.

## Safety and limitations
Only personally controlled lab VMs were in scope. The vulnerable VM must remain isolated from physical networks and the internet. Successful ping results establish connectivity, not proof of isolation or service security. The original report does not claim completed scans, exploitation or vulnerability remediation.

## Next project
[Project 02 – Home Network Security Assessment & Hardening](https://github.com/dannymps88/home-network-security-assessment) applies a structured defensive assessment methodology to residential infrastructure and endpoints.

## Evidence basis
Reconstructed from my original 5 December 2026 technical case study and its selected terminal transcriptions. Personal identifiers have been omitted.

## Project 03 – Android Mobile Security Assessment

[Android Mobile Security Assessment & Hardening](https://github.com/dannymps88/android-mobile-security-assessment) extends the portfolio into Android security architecture, application permissions, privacy, account protection and validated configuration hardening.
