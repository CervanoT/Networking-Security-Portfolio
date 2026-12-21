# Wireless & IoT Network Security

[Back to portfolio](../README.md)

## Overview

Built a simulated small-office/home-office wireless network and integrated IoT devices with a registration and monitoring server.

**Tools:** Cisco Packet Tracer, simulated wireless router, laptop, server, IoT light and door

## Implementation

- Configured a wireless network name (SSID), wireless authentication, and client connectivity.
- Examined wireless authentication and encryption options, including WPA2-Personal and AES.
- Observed the DHCP pool and verified that it accommodated 50 client addresses.
- Connected a server and enabled IoT device registration and monitoring.
- Configured a wireless light and door to join the WPA2-PSK network, then registered them with the IoT server.
- Used the simulated IoT monitor to remotely control the devices.

## Verification

| Test | Recorded result |
| --- | --- |
| Change the wireless passphrase | Client disconnected until it was configured to authenticate again. |
| Change the router SSID | Client lost the former network and reconnected using the updated SSID. |
| Register IoT devices | Both devices appeared in the IoT monitor. |
| Change light status in the monitor | The simulated light turned on. |

## Key takeaway

Wireless clients require matching authentication settings, and network services such as DHCP and IoT registration depend on correct configuration. The lab provided hands-on experience with wireless secure access and the management of connected devices.

The simulated network credentials and server account details are omitted.
