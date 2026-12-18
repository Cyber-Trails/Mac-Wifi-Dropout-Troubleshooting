# How I Fixed Mac Wi-Fi Dropouts After Sleep

[![Cover slide from the project presentation](docs/presentation-cover.jpg)](https://github.com/Cyber-Trails/Mac-Wifi-Dropout-Troubleshooting/raw/refs/heads/main/docs/Mac-WiFi-Dropout-Troubleshooting.pdf)

[**Download the full presentation (PDF)**](https://github.com/Cyber-Trails/Mac-Wifi-Dropout-Troubleshooting/raw/refs/heads/main/docs/Mac-WiFi-Dropout-Troubleshooting.pdf) · [View the project card](assets/project-card.jpg)

**Mildred Owens · Home network troubleshooting · October–November 2025**

My MacBook Pro would still show a Wi-Fi connection after sleep or idle, but sometimes had no internet access. I compared the symptom across settings, checked IP assignment, and moved the Mac onto a Netgear Nighthawk network where I could manage its DHCP lease.

## Equipment and working topology

Spectrum modem, household router, Netgear Nighthawk, MacBook Pro, and an Ethernet cable between the two routers. I used macOS Network Settings and Terminal to check the client.

```mermaid
flowchart LR
    A["Spectrum modem"] --> B["Household router"]
    B -->|"LAN to WAN"| C["Netgear Nighthawk"]
    C -->|"Wi-Fi + DHCP"| D["MacBook Pro"]
```

## What I tried

| Step | Observation or decision |
| --- | --- |
| Checked macOS TCP/IP settings and reviewed DHCP lease information. | Wi-Fi association alone didn't prove the Mac had a usable address or gateway. |
| Tried DNS, sleep, and Wi-Fi changes. | The dropouts continued, so these changes weren't enough. |
| Tried a manually assigned IP. | I ran into an address conflict and reverted it. |
| Set up the Nighthawk in router mode. | I used a 24-hour DHCP lease and a reservation for the Mac, leaving macOS on automatic addressing. |

> **What I observed · October 28, 2025:** “It says self-assigned IP.” My readout during troubleshooting included a redacted `169.254.x.x` address on the Mac. This is from my chat at the time, not a Terminal screenshot. That IPv4 range is link-local: it can be used on the local link, but it isn't a normal routed address for internet access. It gave me a reason to check DHCP. It doesn't prove the original lease expired or identify which device caused every dropout.

## Commands in my notes

| Command | What it checks |
| --- | --- |
| `ipconfig getpacket en0` | Shows the DHCP information available for that Mac network interface. |
| `ping -i 1 1.1.1.1` | Sends repeated connectivity probes to an IP address without depending on DNS. |

I don't have the raw command output. The Oct. 28 conversation also covers a separate pfSense trial. I returned that hardware; it wasn't part of the working setup.

## Result

My notes record that after about 30 minutes of sleep, the Mac woke with a usable private address and got back online. That was a sleep/wake check, not a long-term uptime test. My main takeaway: before changing DNS, check whether the client has a usable IP address and gateway.

**DHCP lease vs. reservation:** A lease is how long the assignment is valid. A reservation lets the router offer the same address to the Mac while the Mac still gets its network settings automatically.

## Why I chose this title

“Diagnosing Mac Wi-Fi Dropouts” describes the symptom I had to solve. The Mac still showed a Wi-Fi connection, so I had to distinguish the wireless connection from the IP settings it needed to reach the internet.

## Current setup screenshot

![macOS Wi-Fi settings showing the Mac connected to the Netgear network and a separate saved household network; names redacted](images/current-network-redacted.png)

This later screenshot shows which Wi-Fi my Mac was connected to on December 18, 2026. It does not establish that the networks are fully isolated or capture the original 2025 outage.

## What I learned and why it matters to me

- **Check the address before changing DNS.** An active Wi-Fi connection doesn't guarantee the Mac received usable network settings. Checking the address and gateway early saves me from changing unrelated settings.
- **Reserve the address on the router, not by guessing on the client.** I can keep the Mac on automatic configuration while managing its address from the router. The manual address trial taught me why conflicts matter.
- **Verify against the original symptom.** A sleep/wake check was more useful than simply seeing a Wi-Fi icon. I now have a repeatable way to troubleshoot an “I’m connected but can’t get online” support ticket.
