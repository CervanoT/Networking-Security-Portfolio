# Network Analysis & Troubleshooting

[Back to portfolio](../README.md)

## Overview

Explored host discovery, packet analysis, and Layer 2 forwarding to understand how network devices communicate and how diagnostic tools reveal network behavior.

**Tools:** Nmap, Zenmap, Wireshark, Windows PowerShell, Cisco Packet Tracer

## Implementation

### Host discovery and packet analysis

- Used Zenmap and the Nmap command line to examine hosts and available services on a local network.
- Compared graphical and command-line scan outputs.
- Captured traffic with Wireshark and examined source and destination addresses, protocol headers, ports, and packet lengths.
- Identified TCP, UDP, ICMP, DNS, and QUIC traffic, including examples of multicast traffic and an ICMP echo exchange.
- Examined an HTTP message and followed a TCP stream.

### Switch MAC address learning

- Built a simulated switched network with multiple end devices and interconnected switches.
- Used the Cisco IOS command `show mac address-table` to examine dynamically learned MAC addresses.
- Generated ICMP traffic between end devices, then observed how forwarding entries appeared and aged out.
- Matched learned MAC addresses to device interfaces and distinguished an end-device access port from a link that reaches multiple devices.

## Verification and findings

| Check | Recorded finding |
| --- | --- |
| Compare Nmap and Zenmap | Both displayed broadly equivalent host, port, and service information. |
| Local network discovery | Seven active hosts were identified in a 254-address scan. |
| Inspect an idle switch table | No end-device MAC entries were present before the switch learned from traffic. |
| Ping across interconnected switches | The ping succeeded and Switch0 learned three MAC addresses. |
| Inspect the inter-switch link | Multiple learned MAC addresses appeared on the same interface. |

## Key takeaway

A switch learns source MAC addresses by observing frames, and a learned interface tells the switch where to forward traffic toward that MAC address rather than necessarily identifying a directly attached device. Combining packet captures, discovery tools, and switch CLI output helps explain network behavior from multiple layers.

Personal host addresses, device identifiers, and raw captures are omitted.
