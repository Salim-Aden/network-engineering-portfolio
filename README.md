# Network Engineering Portfolio — Salim Aden

> **30+ enterprise networking labs I built, configured, verified, and broke on purpose — across routing, switching, high availability, QoS, security, and VPN.**

![Cisco IOS](https://img.shields.io/badge/Cisco-IOS-1BA0D7?logo=cisco&logoColor=white)
![Routing & Switching](https://img.shields.io/badge/Routing%20%26%20Switching-Enterprise-005073)
![Automation](https://img.shields.io/badge/Network-Automation-success)
![LinkedIn](https://img.shields.io/badge/LinkedIn-salimaden-0A66C2?logo=linkedin&logoColor=white)

## 📋 Overview
This repository is my hands-on proof of enterprise networking skill. It collects **30+ labs** I built on Cisco IOS covering the full stack a network engineer works — from IP addressing up to BGP, IPsec, multicast, and QoS. Every lab is documented like a **production change**: a topology diagram, the full CLI configuration, verification output (`show` / `ping` / `traceroute` + screenshots), and — where it matters — a **break/fix** where I inject a real fault and resolve it. It's organized **by networking domain**, so it maps to how the work actually shows up on the job.

## 🔨 What I did
- Built and configured each lab end to end on Cisco IOS routers and switches.
- For break/fix labs, I injected real faults (dropped BGP peering, broken trunk, failed uplink) and worked them **symptom → `show`/`debug` → root cause → fix**.
- Documented every lab with topology + configs + verification so it's reproducible and reviewable.

## 📚 Labs by domain
| Domain | Labs |
|---|---|
| **[Routing](routing/)** | OSPF (multi-area / stub / summarization), EIGRP, BGP, multicast (PIM), static, inter-VLAN |
| **[Switching](switching/)** | VLANs & trunking, STP / RPVST+ / MST, EtherChannel (LACP), BPDU & Root Guard, port security |
| **[High Availability](high-availability/)** | HSRP — failover + interface tracking |
| **[IP Services](services/)** | NAT / PAT, static NAT, DHCP, NTP, DNS |
| **[Security](security/)** | ACLs, SSH hardening, port security |
| **[QoS](qos/)** | Classification, policing, shaping |
| **[Overlay / VPN](overlay-vpn/)** | GRE tunnels, VRF-lite, IPsec site-to-site |
| **[Monitoring & Automation](monitoring-automation/)** | NetFlow, REST / JSON / YAML / Ansible |
| **[Troubleshooting](troubleshooting/)** | ⭐ Mega-lab — 9 injected faults |

## ⭐ Break/fix highlights
Open these first — each is a real fault diagnosed and resolved end to end:
- **[Enterprise Mega-Lab](troubleshooting/enterprise-mega-lab/)** — 9 seeded misconfigurations across routing/switching/services.
- **[HSRP failover](high-availability/hsrp-failover-and-tracking/)** — forced active-router failure; standby took over with interface tracking.
- **[Spanning-tree hardening](switching/spanning-tree-hardening/)** — BPDU Guard / Root Guard stopping loops and rogue switches.
- **[IPsec site-to-site](overlay-vpn/ipsec-site-to-site/)** — ISAKMP/IKE negotiation, crypto maps, SA verification.

**Every lab includes:** topology diagram · full CLI (before/after) · `show`/`ping`/`traceroute` verification · a short write-up of goal, steps, and what I learned.

## 🧩 Skills
`OSPF` · `EIGRP` · `BGP` · `HSRP` · `VLANs/802.1Q` · `STP/RPVST+/MST` · `EtherChannel` · `QoS` · `Multicast/PIM` · `NAT` · `DHCP` · `ACLs` · `SSH` · `GRE` · `VRF-lite` · `IPsec` · `NetFlow` · `Automation`

<sub>📫 salimk44d@gmail.com · [linkedin.com/in/salimaden](https://linkedin.com/in/salimaden-10293639a) · Columbus, OH</sub>
