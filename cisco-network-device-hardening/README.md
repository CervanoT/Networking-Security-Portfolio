# Cisco Network Device Hardening

[Back to portfolio](../README.md)

## Overview

Practiced switch port security and router authentication to understand how network infrastructure can restrict unauthorized access and protect administrative credentials.

**Tools:** Cisco Packet Tracer, Cisco IOS CLI

## Switch port security

- Configured a switch access port with port security, sticky MAC address learning, a one-address limit, and shutdown as the violation action.
- Generated traffic from an authorized simulated endpoint and examined learned MAC addresses.
- Replaced the authorized endpoint with a different simulated device to test enforcement of the port's MAC address restriction.
- Restored connectivity by reconnecting the authorized endpoint and manually recovering the switch interface.

### Verification

| Test | Recorded result |
| --- | --- |
| Authorized endpoint generates traffic | Sticky secure MAC entry learned. |
| Different endpoint is attached | Security violation reported, and the switch port entered an error-disabled state. |
| Authorized endpoint is reattached | Connectivity remained blocked until manual recovery. |
| Port is manually recovered | Authorized endpoint connectivity restored. |

Key CLI concepts included `switchport port-security`, `show mac address-table`, `shutdown`, and `no shutdown`.

## Router authentication

- Configured local user credentials and privileged-access authentication on a simulated router.
- Compared plaintext credentials, reversible Cisco Type 7 obfuscation, and legacy Type 5 password hashes in the running configuration.
- Examined the difference between storing plaintext passwords and using a `secret` configuration.

## Key takeaway

Port security can enforce device restrictions at a switch port and provides useful violation feedback for troubleshooting. Protecting infrastructure credentials also requires understanding the limitations of legacy password storage formats; neither reversible Type 7 obfuscation nor legacy Type 5 hashes should be mistaken for modern password protection.

Passwords, hashes, account names, and raw running configurations are intentionally excluded.
