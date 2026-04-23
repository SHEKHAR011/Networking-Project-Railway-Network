# Railway Network (Cisco Packet Tracer)

This project simulates a multi-state railway communication network using Cisco Packet Tracer.
It models connected city LANs and inter-state routing through a central backbone.

## Topology Preview

![Railway Network Topology](ScreenShot_20260423102040.jpeg)

## Project Files

- `Railway Network.pkt` - Main Packet Tracer topology file
- `ScreenShot_20260423102040.jpeg` - Network diagram preview

## Topology Overview

The design contains two major regions:

- **State 1** (blue zone)
- **State 2** (green zone)

Each state has:

- Multiple city hosts (`PC-PT City x`)
- Access/distribution switches (`JUNCTION` switches)
- Regional routers (`BIG JUNCTION` routers)

A central router (**MAIN JUNCTION**, ISR4331) connects core routers from both states using point-to-point links.

## Addressing Pattern (as shown in diagram)

### State 1 LAN examples

- `172.16.1.x`
- `172.16.2.x`
- `172.16.3.x`

### State 2 LAN examples

- `155.23.1.x`
- `155.23.2.x`

### Core/WAN point-to-point links

- `10.12.12.x`
- `11.12.12.x`
- `12.12.12.x`
- `13.12.12.x`
- `14.12.12.x`
- `15.12.12.x`

## Suggested Network Objectives

- Interconnect city networks inside each state
- Route traffic between State 1 and State 2 through the main junction
- Ensure end-to-end connectivity (city-to-city across states)
- Demonstrate scalable hierarchical design (access -> distribution -> core)

## How to Open and Test

1. Open `Railway Network.pkt` in Cisco Packet Tracer.
2. Verify interface IP addresses and subnet masks on routers/switch SVIs (if configured).
3. Verify routing configuration (static routes or dynamic protocol, depending on your setup).
4. Test connectivity using:
   - `ping` between hosts in the same state
   - `ping` between hosts across states
   - `tracert` (or Packet Tracer simulation mode) to inspect hop path via core routers

## Validation Checklist

- All router interfaces are up/up
- Correct default gateway is set on every city PC
- Routing tables contain remote networks
- No overlapping subnets
- Cross-state pings succeed

## Notes

- This README is based on the visible topology labels in the provided screenshot.
- Update this file with exact interface names and protocol details (for example OSPF, EIGRP, or static routing) after finalizing router configs.
