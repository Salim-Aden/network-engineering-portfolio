# 🖧 Network Engineering Portfolio — Salim Aden

> **CCNA-certified, building to CCNP. 40+ hands-on labs across routing, switching, high availability, QoS, multicast, security, and tunneling — every one built, verified with show/ping/traceroute output, and broken on purpose to prove the fix.**

[![Cisco CCNA](https://img.shields.io/badge/Cisco-CCNA%20200--301%20Certified-1BA0D7?logo=cisco&logoColor=white)](#)
[![CCNP ENCOR](https://img.shields.io/badge/CCNP-ENCOR%20Labs-005073?logo=cisco&logoColor=white)](#)
[![Focus](https://img.shields.io/badge/Focus-Network%20%26%20Data%20Center%20Infra-success)](#)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-salimaden-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/salimaden-10293639a)
[![Email](https://img.shields.io/badge/Email-salimk44d-EA4335?logo=gmail&logoColor=white)](mailto:salimk44d@gmail.com)

I'm Salim — **Cisco CCNA 200-301 certified** (March 2026), pursuing **CCNP ENCOR/ENARSI**, based in Columbus, OH, with Network Analyst experience. This repo is my working proof: two tracks of real labs, each documented like a production change — **topology → configuration → verification → break/fix**.

---

## 📚 What's inside

### 🟦 CCNA track — core routing & switching (`/CCNA`)
| Domain | Labs |
|---|---|
| **Fundamentals** | Subnetting, device configuration, IP addressing |
| **Switching / Access** | VLANs & 802.1Q trunking, STP, EtherChannel (LACP), port security |
| **Routing / IP Connectivity** | Static & default routing, OSPF, router-on-a-stick inter-VLAN |
| **IP Services** | NAT/PAT, DHCP, **HSRP**, NTP, DNS |
| **Security** | Standard/extended **ACLs**, SSH hardening, port security |
| **Automation** | REST API / JSON / YAML / Ansible concepts |
| **⭐ Troubleshooting Mega-Lab** | Multi-site network with **9 injected faults** — symptom → diagnosis → root cause → fix |

### 🟥 CCNP ENCOR track — enterprise depth (`/CCNP/ENCOR`)
| Domain | Labs |
|---|---|
| **Architecture** | **HSRP** (failover + interface tracking + restore), **QoS** (classification, policing, shaping) |
| **Infrastructure — Routing** | **OSPF** (multi-area, stub/total-stub, summarization), **EIGRP** (stub, unequal-cost load balancing via variance), **BGP** (eBGP/iBGP, IGP redistribution) |
| **Infrastructure — Switching** | **EtherChannel + RPVST+** (LACP, link-failure/restore), **MST** regions, **STP hardening** (PortFast, BPDU Guard, Root Guard), VLAN trunk break/fix, NAT |
| **Assurance** | **NetFlow** (flow record / exporter / monitor, cache analysis) |
| **Virtualization / Overlay** | **GRE** tunnels (MTU handling), **VRF-lite** (red/blue route separation), **IPsec** site-to-site (ISAKMP/IKE, crypto maps) |

---

## ⭐ Featured break/fix labs (how I think under a ticket)
These are the ones recruiters should open first — each is a real fault worked end to end:

- **CCNA Enterprise Mega-Lab** — 9 seeded misconfigurations across routing/switching/services, each diagnosed with `show`/`debug` and fixed.
- **HSRP failover + tracking** (CCNP) — forced an active-router failure, proved sub-second standby takeover and interface-tracking preemption.
- **STP hardening** (CCNP) — triggered BPDU Guard / Root Guard to show loop-prevention and rogue-switch defense.
- **VLAN trunk break → fix** (CCNP) — broke a trunk, isolated it from `show interfaces trunk`, restored connectivity.
- **EtherChannel link-failure/restore** (CCNP) — pulled a bundle member, verified the channel stayed up and rebalanced.

## 🛠️ Skills demonstrated
`OSPF (multi-area/stub/summarization)` · `EIGRP` · `BGP` · `HSRP` · `VLANs / 802.1Q` · `STP / RPVST+ / MST` · `EtherChannel (LACP)` · `QoS (policing/shaping)` · `Multicast (PIM)` · `NAT/PAT` · `DHCP` · `ACLs` · `SSH` · `GRE` · `VRF-lite` · `IPsec` · `NetFlow` · `Subnetting` · `Structured troubleshooting`

## 🧰 Every lab includes
- 📐 **Topology diagram**
- ⌨️ **Full CLI configuration** (before/after)
- ✅ **Verification** — `show` / `ping` / `traceroute` output and screenshots
- 📝 **A short write-up** — goal, steps, and what I learned (break/fix where applicable)

## 🗂️ Repo structure
```
CCNA/                    # CCNA 200-301 (Cisco Packet Tracer)
  01_Network_Fundamentals … 07_Troubleshooting
CCNP/ENCOR/              # CCNP ENCOR (emulated on Cisco IOS)
  01-Architecture/       # HSRP, QoS
  Infrastructure/        # OSPF, EIGRP, BGP, EtherChannel-RPVST+, MST, Multicast, STP, NAT, VLAN
  Assurance/             # NetFlow
  Virtualization/        # GRE, VRF, IPsec
```

## 📫 Contact
**Salim Aden** — Columbus, OH
📧 salimk44d@gmail.com · 💼 [linkedin.com/in/salimaden](https://linkedin.com/in/salimaden-10293639a)

<sub>CCNA 200-301 certified · CCNP ENCOR in progress · Network & Data Center Infrastructure</sub>
