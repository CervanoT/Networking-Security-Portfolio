# Network Administration & Remote Access

[Back to portfolio](../README.md)

## Overview

Practiced network-device configuration backup and recovery, followed by remote administration of a Linux server in a virtualized environment.

**Tools:** Cisco Packet Tracer, TFTP, Cisco IOS, VMware Workstation, Ubuntu Desktop, Ubuntu Server, SSH

## Configuration backup and recovery

- Established connectivity between a Cisco router and a simulated TFTP server.
- Backed up the running configuration to the server using `copy running-config tftp`.
- Created a replacement router and restored the configuration using `copy tftp running-config`.
- Confirmed that the restored configuration changed the replacement device's hostname to the original router hostname.

## Secure remote access

- Installed Ubuntu Desktop and Ubuntu Server virtual machines in VMware Workstation.
- Configured NAT networking and enabled the SSH service on the server.
- Established a remote SSH session from Ubuntu Desktop to Ubuntu Server.
- Used `ip address show` and directory-listing commands to confirm that commands were running on the remote system.

## Verification

| Test | Recorded result |
| --- | --- |
| Router-to-server connectivity | Connectivity confirmed. |
| Running configuration backup | Backup completed to the simulated TFTP server. |
| Restore to replacement router | Original configuration hostname restored. |
| SSH connection | Remote session successfully established. |
| Remote network information | Server interface address displayed in the SSH session. |

## Key takeaway

Configuration backups can simplify device replacement, while remote access enables administrators to manage systems without direct physical access. TFTP was used to demonstrate configuration recovery in Packet Tracer; this exercise did not establish that TFTP is a suitable secure transport for production backups.
