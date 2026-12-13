# Lab architecture and deployment

## Logical architecture
Intended architecture during the original build:

```mermaid
flowchart TD
 Host[Windows host / VirtualBox]
 Host --> Kali[Kali Linux VM]
 Host --> Target[Metasploitable 2 VM]
 Kali <--> Lab[Isolated virtual network]
 Lab <--> Target
```

The diagram represents intended segmentation, not an independently verified isolation test.

## Resource allocation

| Component | Configuration |
|---|---|
| Host | Intel Core i5-1235U; 8 GB RAM |
| Available storage at start | Approximately 104 GB |
| Kali VM | 2 GB RAM; 2 vCPUs |
| Training VM | 512 MB RAM; 1 vCPU |

## Deployment
VirtualBox was installed after hardware virtualisation was confirmed. Kali's preconfigured virtual machine was imported and configured. The Metasploitable virtual disk was attached to a separate VM, which booted successfully.

A shared Internal Network was the intended final configuration, with no external gateway. Kali used a temporary NAT connection for package maintenance. Static private IPv4 addressing was used to establish guest communication; the target's address was temporary, while Kali was configured through NetworkManager.

Subsequent configurations may differ; this document is a historical record of the original build.