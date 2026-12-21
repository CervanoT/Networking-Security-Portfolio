# Virtualized Network Security & Defense

[Back to portfolio](../README.md)

## Overview

Built a virtualized lab to practice Linux service management and firewall configuration, and to observe network availability under a controlled IPv6-related denial-of-service simulation.

**Tools:** VMware Workstation, Ubuntu Server, Kali Linux, Windows 11, UFW, iptables, Windows Task Manager

## 1. Ubuntu Server hardening

- Inspected listening network services and compared service counts before and after installing additional software.
- Installed and managed SSH and Nginx services.
- Verified that Nginx stopped running after it was stopped for the exercise.
- Examined firewall chains and rules, including explicit allow rules and a default-deny inbound policy.
- Researched how firewall rules can be saved and restored after reboot.

| Check | Recorded finding |
| --- | --- |
| Initial service inspection | Nine entries reported by the inspection command. |
| After software installation | Twelve entries reported. |
| Nginx service status | Status changed from running to stopped. |
| Firewall input policy | Inbound policy changed to DROP in the lab. |

## 2. Virtualized network availability testing

- Installed Kali Linux in VMware Workstation and verified its network connectivity.
- Used a Windows 11 VM and Kali VM on a host-only virtual network for a controlled classroom simulation.
- Monitored Windows VM CPU utilization, host CPU utilization, and continuous IPv4 ping responses.
- Compared system behavior when IPv6 was enabled versus disabled on the Windows VM.

### Observed results

| State | Windows VM | Host and connectivity |
| --- | --- | --- |
| During simulated availability stress | CPU utilization increased to approximately 50–55%; ping responses slowed or stopped. | Host CPU utilization reached approximately 100%. |
| After lab-specific IPv6 mitigation | Lower CPU utilization was reported. | IPv4 ping responses continued normally. |

These utilization values are approximate observations from a single laboratory run, not benchmark results.

## Key takeaway

The exercise demonstrated the impact of resource exhaustion on availability and the importance of monitoring both guest VMs and the host. Host-only networking did not prevent host resource contention in this experiment.

Disabling IPv6 was used as a controlled comparison in the lab, not proposed as a general production remedy. All testing was limited to the educational virtual environment; the documentation does not include attack commands or executable attack tools.
