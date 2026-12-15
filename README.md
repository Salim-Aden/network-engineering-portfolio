# Network Engineering Portfolio — Salim Aden

A collection of hands-on enterprise networking labs I built on Cisco IOS, covering routing, switching, high availability, QoS, security, and overlay/VPN. Each lab is documented like a production change: a topology, the full CLI config, verification output (`show`/`ping`/`traceroute` and screenshots), and — where it applies — a break/fix where I inject a fault and resolve it. It's organized by networking domain rather than by course.

![Cisco IOS](https://img.shields.io/badge/Cisco-IOS-1BA0D7?logo=cisco&logoColor=white)
![Routing & Switching](https://img.shields.io/badge/Routing%20%26%20Switching-Enterprise-005073)

## Labs by domain

| Domain | Labs |
|---|---|
| [Routing](routing/) | OSPF (multi-area / stub / summarization), EIGRP, BGP, multicast (PIM), static, inter-VLAN |
| [Switching](switching/) | VLANs & trunking, STP / RPVST+ / MST, EtherChannel (LACP), BPDU & Root Guard, port security |
| [High Availability](high-availability/) | HSRP — failover and interface tracking |
| [IP Services](services/) | NAT/PAT, static NAT, DHCP, NTP, DNS |
| [Security](security/) | ACLs, SSH hardening, port security |
| [QoS](qos/) | Classification, policing, shaping |
| [Overlay / VPN](overlay-vpn/) | GRE, VRF-lite, IPsec site-to-site |
| [Monitoring & Automation](monitoring-automation/) | NetFlow, REST/JSON/YAML/Ansible |
| [Troubleshooting](troubleshooting/) | Mega-lab — a multi-site network with 9 injected faults |

## A few worth opening first

- [Troubleshooting mega-lab](troubleshooting/enterprise-mega-lab/) — nine seeded misconfigurations across routing, switching, and services, each worked symptom → `show`/`debug` → root cause → fix.
- [HSRP failover](high-availability/hsrp-failover-and-tracking/) — forced an active-router failure and confirmed standby takeover with interface tracking.
- [Spanning-tree hardening](switching/spanning-tree-hardening/) — BPDU Guard and Root Guard stopping loops and rogue switches.
- [IPsec site-to-site](overlay-vpn/ipsec-site-to-site/) — ISAKMP/IKE negotiation, crypto maps, SA verification.

Every lab includes a topology diagram, the before/after CLI config, verification output, and a short write-up of what I did and learned.

## Skills

OSPF · EIGRP · BGP · HSRP · VLANs/802.1Q · STP/RPVST+/MST · EtherChannel · QoS · Multicast/PIM · NAT · DHCP · ACLs · SSH · GRE · VRF-lite · IPsec · NetFlow · network automation

---
Salim Aden — Columbus, OH — salimk44d@gmail.com — [linkedin.com/in/salim-aden-10293639a](https://www.linkedin.com/in/salim-aden-10293639a)
