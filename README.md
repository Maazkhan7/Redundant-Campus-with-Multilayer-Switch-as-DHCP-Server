<div align="center">

# Redundant Campus with a Multilayer Switch as DHCP Server

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-CAMPUS--NETWORK-2ea44f)

</div>

---

## Overview

A campus layout with three multilayer switches and three access switches. One of the multilayer switches also works as the DHCP server.

| Item | Detail |
|---|---|
| **Lab date** | 17 March 2026 |
| **Core** | 3 multilayer switches (3560) |
| **Access** | 3 switches (2950) |
| **VLANs** | 10, 20 and 30 |
| **DHCP** | Provided by Multilayer Switch2 |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

> 📝 **Note:** This repository holds the design and the Packet Tracer file. No verification output was captured.

## Key Takeaways

- Several ports are orange on the diagram: spanning tree keeps the loops closed.
- A switch can be a DHCP server, so a small site needs no extra machine.
- The DHCP switch must have an SVI in each VLAN, or a relay must point to it.

## Files

| File | Description |
|---|---|
| `Redundant-Campus-with-Multilayer-Switch-as-DHCP-Server.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |

*Lab completed on 17 March 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
