# Project brief and scope

**Original assessment date:** 5 December 2026

## Objective
Build a repeatable two-machine virtual security training environment. Demonstrate deployment, safe network configuration, Linux administration, systematic troubleshooting and connectivity validation.

## Scope and rules of engagement
Only personally controlled Kali Linux and Metasploitable 2 VMs were included. The intentionally vulnerable target must never be bridged onto the physical network or connected to the internet. Temporary NAT access for Kali package maintenance was permitted. No third-party systems were assessed.

## Acceptance criteria
- Both guests boot successfully.
- Kali package maintenance completes.
- Guest-to-guest IPv4 communication is demonstrated.
- Network isolation, configuration persistence and recovery arrangements are verified before further testing.

The first three criteria were achieved or reported achieved. Complete isolation and persistence validation remained outstanding at the end of the original case study.