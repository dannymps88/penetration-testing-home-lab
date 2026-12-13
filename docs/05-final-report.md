# Final technical case study

**Project 01 | 5 December 2026**

## Executive summary
A local two-machine virtual security lab was deployed with Kali Linux and Metasploitable 2. The purpose was to establish a controlled training environment for future security assessment work. Both VMs booted, package maintenance was completed as reported and guest-to-guest connectivity was validated with four successful ICMP replies and zero packet loss.

## Methodology
Resource planning, virtual machine deployment, software maintenance, virtual network configuration, fault diagnosis, connectivity verification and documentation.

## Findings and lessons
The main issues were repository download stalls, inconsistent virtual adapter configuration and non-persistent IPv4 addressing. Investigating each layer individually helped distinguish confirmed configuration issues from suspected causes. Persistent network configuration was preferable to relying on temporary address changes.

## Risk and limitations register

| ID | Observation | Recommended control | Status |
|---|---|---|---|
| R-001 | Intentionally vulnerable training VM | Maintain isolated virtual network; verify no unintended external connectivity | Verification pending |
| R-002 | Temporary target IPv4 address | Configure and verify reboot persistence | Pending |
| R-003 | Package maintenance interruption | Use signed official repository and verify updates | Resolved as reported |
| R-004 | Recovery arrangements not yet verified | Establish clean recovery snapshots | Planned |

This is a lab deployment case study, not a completed penetration test. No exploitation, vulnerability findings or remediation outcomes are claimed in the original report. Exact software versions and screenshots were not captured.

## Skills demonstrated
Virtualisation, system configuration, networking, Linux administration, patch troubleshooting, systematic fault diagnosis, evidence interpretation and technical reporting.

## Conclusion
The original build achieved its initial connectivity objective and established a foundation for authorised training. Complete isolation, recovery and persistence checks were identified as prerequisites for further work.

## References
- [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- [Kali Linux VM images](https://www.kali.org/get-kali/#kali-virtual-machines)
- [Kali APT sources](https://www.kali.org/docs/general-use/kali-apt-sources/)

**Source:** Original personal technical case study, 5 December 2026. Reformatted for GitHub; not a new test or an independently verified audit.