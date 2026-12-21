# Network Infrastructure & Segmentation

[Back to portfolio](../README.md)

## Overview

Designed and configured routed IPv4 networks in Cisco Packet Tracer, progressing from a basic two-subnet topology to a multi-router network with variable-length subnetting, VLAN segmentation, inter-VLAN routing, and dynamic routing.

**Tools:** Cisco Packet Tracer, Cisco IOS CLI  
**Technologies:** IPv4, CIDR, VLSM, VLANs, IEEE 802.1Q, ICMP, RIPv2

## 1. Basic routed network

- Built two LANs connected through a router.
- Configured end-device IP settings and router interfaces.
- Verified communication between the LANs using ICMP echo requests.
- Used Packet Tracer simulation mode to trace ICMP, ARP, Ethernet encapsulation, switching, and routing.

One packet was lost on the initial ping; a repeated test completed without packet loss.

## 2. Multi-router network and subnetting

The expanded simulated topology consisted of Router3 connecting three edge routers (Router0, Router1, and Router2), with LANs attached to the edge routers.

```mermaid
flowchart TD
    R3["Router3 — transit"]
    R3 --- R0["Router0"]
    R3 --- R1["Router1"]
    R3 --- R2["Router2"]
    R0 --- A["Accounting & Sales VLANs"]
    R0 --- B["Second LAN"]
    R1 --- C["LAN"]
    R1 --- D["LAN"]
    R2 --- E["LAN"]
    R2 --- F["LAN"]
```

*Simplified logical topology based on the lab diagram; switches and individual hosts are omitted for clarity.*

### IPv4 addressing plan

The lab used the simulated address block `192.168.43.0/24`. I divided it into /28 LAN subnets, which provide 14 usable addresses each, and subdivided the first /28 into /30 links, which provide two usable addresses each.

| Network | Prefix | Purpose |
| --- | --- | --- |
| 192.168.43.0 | /30 | Router0–Router3 |
| 192.168.43.4 | /30 | Router1–Router3 |
| 192.168.43.8 | /30 | Router2–Router3 |
| 192.168.43.12 | /30 | Spare transit subnet |
| 192.168.43.16 | /28 | LAN subsequently split for VLANs |
| 192.168.43.32 | /28 | Router0 second LAN |
| 192.168.43.48 | /28 | Router1 first LAN |
| 192.168.43.64 | /28 | Router1 second LAN |
| 192.168.43.80 | /28 | Router2 first LAN |
| 192.168.43.96 | /28 | Router2 second LAN |

### VLAN segmentation and inter-VLAN routing

The original 192.168.43.16/28 LAN was split into two /29 networks with six usable addresses each.

| VLAN | Name | Network | Gateway |
| --- | --- | --- | --- |
| 2 | Accounting | 192.168.43.24/29 | 192.168.43.25 |
| 3 | Sales | 192.168.43.16/29 | 192.168.43.17 |

I configured access-port VLAN assignments, an 802.1Q trunk, and router subinterfaces. End-device subnet masks and gateways were updated to match their VLANs. The lab report documents that communication across VLANs succeeded after inter-VLAN routing was configured.

## 3. Dynamic routing with RIPv2

- Configured RIPv2 across the four routers to exchange routing information.
- Inspected learned routes with `show ip route rip`.
- Compared ICMP reachability before and after routing was enabled.

Router3 learned seven routes through RIPv2: two /29 VLAN networks and five /28 LAN networks.

### Documented ping results

| Test from PC0 | Before RIPv2 | After RIPv2 |
| --- | --- | --- |
| PC1 | Success | Success |
| Router3 | Failed | Success |
| Router2 | Failed | Success |
| PC6 | Failed | Success |

## Key commands used

```text
show ip interface brief
show vlan brief
switchport access vlan 2
encapsulation dot1Q
router rip
version 2
network
show ip route rip
ping
```

The commands are listed as concepts and verification commands from the exercise, not a complete device configuration.

## Key takeaway

Correct subnetting and VLAN assignment establish network boundaries, while routing provides connectivity between appropriately configured networks. RIPv2 was useful in this lab for learning route exchange and troubleshooting; it was not intended as a modern production routing architecture.
