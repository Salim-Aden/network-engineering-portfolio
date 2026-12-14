# CCNP ENCOR — Lab Index

Labs mapped to the ENCOR (350-401) blueprint. Each folder has its own topology, configs, and verification screenshots.

## 01 — Architecture (`01-Architecture/`)
- **HSRP** — first-hop redundancy: active/standby, interface tracking, failover and restore.
- **QoS** — classification & marking, class-maps/policy-maps, policing and traffic shaping.

## Infrastructure (`Infrastructure/`)
**Routing**
- **OSPF** — multi-area, stub / total-stub, route summarization.
- **EIGRP** — stub routing, unequal-cost load balancing (variance).
- **BGP** — eBGP/iBGP peering with IGP redistribution.

**Switching**
- **EtherChannel-RPVST+** — LACP bundling, root-bridge election, link-failure/restore.
- **MST** — Multiple Spanning Tree regions and root placement.
- **STP** — PortFast, BPDU Guard, Root Guard hardening.
- **VLAN** — creation, trunking, trunk break/fix, inter-VLAN routing.
- **NAT** — static and translation verification.

## Assurance (`Assurance/`)
- **NetFlow** — flow record, exporter, and monitor configuration; flow-cache analysis.

## Virtualization / Overlay (`Virtualization/`)
- **GRE** — point-to-point tunnels, MTU considerations.
- **VRF** — VRF-lite with red/blue routing-table separation.
- **IPsec** — site-to-site VPN: ISAKMP/IKE, crypto maps, SA verification.

_Part of [Salim Aden's Network Engineering Portfolio](../../README.md)._
