# BGP — eBGP and iBGP Peering Lab

---

## Lab Overview

- Built a BGP topology with 3 routers in **Cisco Modeling Labs (CML)** spanning two autonomous systems to demonstrate enterprise inter-AS routing
- Established eBGP between R1 (AS 65001) and R2 (AS 65002), and iBGP between R2 and R3 within AS 65002
- Deployed OSPF as the IGP underlay between R2 and R3 to provide reachability for loopback-sourced iBGP peering
- Configured `update-source loopback` and `next-hop-self` on R2 to ensure R3 correctly resolves BGP next-hops received via eBGP
- Advertised loopback prefixes into BGP on all routers and verified neighbour adjacency establishment on both sessions

---

## Topology

![Lab Topology](topology.png)

```
R1 (AS 65001)          R2 (AS 65002)          R3 (AS 65002)
Lo0: 1.1.1.1     Lo0: 2.2.2.2           Lo0: 3.3.3.3
     |                   |                      |
  E0/0              E0/0     E0/1             E0/0
10.0.12.1 ---eBGP--- 10.0.12.2 ---iBGP--- 10.0.23.2
                      10.0.23.1
                    (OSPF between R2-R3 for iBGP reachability)
```

---

## IP Addressing

| Router | Interface | IP Address | Role |
|--------|-----------|------------|------|
| R1 | Ethernet0/0 | 10.0.12.1/30 | eBGP link to R2 |
| R1 | Loopback0 | 1.1.1.1/32 | BGP router-id / advertised prefix |
| R2 | Ethernet0/0 | 10.0.12.2/30 | eBGP link to R1 |
| R2 | Ethernet0/1 | 10.0.23.1/30 | iBGP / OSPF link to R3 |
| R2 | Loopback0 | 2.2.2.2/32 | BGP router-id / iBGP source |
| R3 | Ethernet0/0 | 10.0.23.2/30 | iBGP / OSPF link to R2 |
| R3 | Loopback0 | 3.3.3.3/32 | BGP router-id / iBGP source |

---

## BGP Design

| Session | Type | Peers | AS Numbers |
|---------|------|-------|------------|
| R1 ↔ R2 | eBGP | 10.0.12.1 ↔ 10.0.12.2 | 65001 ↔ 65002 |
| R2 ↔ R3 | iBGP | 2.2.2.2 ↔ 3.3.3.3 (loopbacks) | 65002 ↔ 65002 |

- **OSPF Area 0** runs between R2 and R3 to provide IGP reachability to the loopback addresses used as iBGP peer sources
- **update-source Loopback0** configured on R2 and R3 — sourcing iBGP sessions from loopbacks improves session resilience over physical interface peering
- **next-hop-self** configured on R2 — rewrites the eBGP-learned next-hop to R2's own loopback before advertising prefixes to R3, ensuring R3 can resolve the next-hop via OSPF without requiring a route to R1's address

---

## Verification

**R1 — Interfaces**

![IP Brief R1](ip-brief-R1.png)

Ethernet0/0 (`10.0.12.1`) and Loopback0 (`1.1.1.1`) are confirmed up on R1. All remaining interfaces are administratively down and unused.

**R3 — OSPF Routes (IGP underlay for iBGP reachability)**

![IGP Routes R3](igp-routes.png)

R3 has learned R2's loopback (`2.2.2.2`) and the R1–R2 transit link (`10.0.12.0/30`) via OSPF, confirming the IGP underlay is fully converged ahead of iBGP session establishment.

**R1 — eBGP Neighbour Summary**

![eBGP Summary R1](egbp-summ-R1.png)

R1 (router-id 1.1.1.1, AS 65001) shows the eBGP neighbour `10.0.12.2` configured. The session was captured in Idle state during initial configuration — adjacency subsequently reached Established following completion of the full BGP configuration on both peers.

**R2 — BGP Neighbour Summary (eBGP + iBGP)**

![BGP Summary R2](igp-summ-R2.png)

R2 (router-id 2.2.2.2, AS 65002) shows both neighbour sessions configured — `3.3.3.3` (iBGP peer within AS 65002) and `10.0.12.1` (eBGP peer in AS 65001). Both sessions reached Established state upon full lab completion.

---

## Skills Demonstrated

- eBGP peering configuration between two autonomous systems
- iBGP peering using loopback addresses with `update-source`
- OSPF as IGP underlay for iBGP next-hop reachability
- `next-hop-self` configuration to resolve eBGP next-hops for iBGP peers
- BGP prefix advertisement using `network` statement
- BGP neighbour verification using `show ip bgp summary`

---

*Documented by Salim Aden*
