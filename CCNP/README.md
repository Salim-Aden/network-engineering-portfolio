# 🟥 CCNP ENCOR Track

Enterprise-grade labs beyond the CCNA blueprint, built toward **CCNP ENCOR (350-401)**. Each lab is documented as topology → configuration → verification, with break/fix where it matters.

➡️ All labs live in [`ENCOR/`](ENCOR/).

## Domains covered

| Area | Labs |
|---|---|
| **Architecture** | HSRP (FHRP failover + interface tracking), QoS (classification, policing, shaping) |
| **Infrastructure — Routing** | OSPF (multi-area, stub/total-stub, summarization), EIGRP (stub, unequal-cost load balancing), BGP (eBGP/iBGP) |
| **Infrastructure — Switching** | EtherChannel + RPVST+, MST, STP hardening (PortFast / BPDU Guard / Root Guard), VLAN trunking, NAT |
| **Assurance** | NetFlow (flow record / exporter / monitor) |
| **Virtualization / Overlay** | GRE tunnels, VRF-lite, IPsec site-to-site |

## Highlights
- **HSRP** — forced active-router failure and proved standby takeover + interface-tracking preemption.
- **STP hardening** — demonstrated BPDU Guard and Root Guard stopping loops and rogue switches.
- **EIGRP variance** — unequal-cost load balancing across parallel paths.
- **IPsec** — site-to-site tunnel with ISAKMP/IKE negotiation and crypto maps.

_Part of [Salim Aden's Network Engineering Portfolio](../README.md)._
