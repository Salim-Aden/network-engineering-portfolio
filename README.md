# 🖧 Network Engineering Portfolio — Salim Aden

> **30+ hands-on enterprise networking labs across routing, switching, high availability, QoS, security, and overlay/VPN — each built, verified with live `show`/`ping`/`traceroute` output, and broken on purpose to prove the fix.**

[![Cisco IOS](https://img.shields.io/badge/Cisco-IOS-1BA0D7?logo=cisco&logoColor=white)](#)
[![Routing & Switching](https://img.shields.io/badge/Routing%20%26%20Switching-Enterprise-005073)](#)
[![Network Automation](https://img.shields.io/badge/Network-Automation-success)](#)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-salimaden-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/salimaden-10293639a)
[![Email](https://img.shields.io/badge/Email-salimk44d-EA4335?logo=gmail&logoColor=white)](mailto:salimk44d@gmail.com)

Network engineer in Columbus, OH focused on enterprise routing & switching and data-center infrastructure. This repo is my working proof — every lab is documented like a production change: **topology → configuration → verification → break/fix.**

---

## 📚 Labs by domain

| Domain | Labs |
|---|---|
| **[Routing](routing/)** | OSPF (single-area + multi-area/stub/summarization), EIGRP (stub, unequal-cost load balancing), BGP (eBGP/iBGP), static routing, inter-VLAN routing, PIM multicast |
| **[Switching](switching/)** | VLANs & 802.1Q trunking, STP + RPVST+, MST, EtherChannel (LACP), spanning-tree hardening (BPDU/Root Guard), port security, trunk troubleshooting |
| **[High Availability](high-availability/)** | HSRP — first-hop redundancy with failover and interface tracking |
| **[IP Services](services/)** | NAT/PAT, static NAT, DHCP, NTP, DNS |
| **[Security](security/)** | Standard/extended ACLs, SSH hardening, port security |
| **[QoS](qos/)** | Classification, marking, policing, and traffic shaping |
| **[Overlay / VPN](overlay-vpn/)** | GRE tunnels, VRF-lite route separation, IPsec site-to-site |
| **[Monitoring & Automation](monitoring-automation/)** | NetFlow telemetry, network automation & programmability (REST/JSON/YAML/Ansible) |
| **[Troubleshooting](troubleshooting/)** | ⭐ Enterprise Mega-Lab — multi-site network with 9 injected faults |
| **[Fundamentals](fundamentals/)** | Subnetting, device configuration |

---

## ⭐ Featured break/fix labs (how I work a ticket)
Open these first — each is a real fault diagnosed and resolved end to end:

- **[Enterprise Mega-Lab](troubleshooting/enterprise-mega-lab/)** — 9 seeded misconfigurations across routing, switching, and services; each worked symptom → `show`/`debug` → root cause → fix.
- **[HSRP failover & tracking](high-availability/hsrp-failover-and-tracking/)** — forced an active-router failure and proved standby takeover with interface-tracking preemption.
- **[Spanning-tree hardening](switching/spanning-tree-hardening/)** — triggered BPDU Guard / Root Guard to stop loops and rogue switches.
- **[VLAN trunk troubleshooting](switching/vlan-trunk-troubleshooting/)** — broke a trunk, isolated it with `show interfaces trunk`, restored connectivity.
- **[EtherChannel + RPVST+](switching/etherchannel-and-rpvst/)** — pulled a bundle member and verified the channel stayed up and rebalanced.

## 🛠️ Skills demonstrated
`OSPF (multi-area / stub / summarization)` · `EIGRP` · `BGP` · `HSRP` · `VLANs / 802.1Q` · `STP / RPVST+ / MST` · `EtherChannel (LACP)` · `QoS (policing / shaping)` · `Multicast (PIM)` · `NAT / PAT` · `DHCP` · `ACLs` · `SSH` · `GRE` · `VRF-lite` · `IPsec` · `NetFlow` · `Network Automation` · `Subnetting` · `Structured Troubleshooting`

## 🧰 Every lab includes
- 📐 **Topology diagram**
- ⌨️ **Full CLI configuration** (before / after)
- ✅ **Verification** — `show` / `ping` / `traceroute` output and screenshots
- 📝 **A short write-up** — goal, steps, and what I learned (with break/fix where applicable)

## 🗂️ Repo structure
```
routing/               # OSPF, EIGRP, BGP, static, inter-VLAN, multicast
switching/             # VLANs, STP/RPVST+/MST, EtherChannel, hardening, port security
high-availability/     # HSRP (failover + tracking)
services/              # NAT/PAT, static NAT, DHCP, NTP, DNS
security/              # ACLs, SSH, port security
qos/                   # policing & shaping
overlay-vpn/           # GRE, VRF-lite, IPsec
monitoring-automation/ # NetFlow, automation & programmability
troubleshooting/       # enterprise mega-lab (9 injected faults)
fundamentals/          # subnetting, device configuration
```

## 📫 Contact
**Salim Aden** — Columbus, OH
📧 salimk44d@gmail.com · 💼 [linkedin.com/in/salimaden](https://linkedin.com/in/salimaden-10293639a)

<sub>Network &amp; Data Center Infrastructure · Enterprise Routing &amp; Switching</sub>
