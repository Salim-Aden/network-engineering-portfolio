markdown
# Multicast Lab — PIM Sparse Mode with Static RP

---

## Lab Overview

- Designed and deployed a PIM Sparse Mode multicast network in **Cisco Modeling Labs (CML)**
- Implemented a static Rendezvous Point (RP) to manage multicast distribution trees
- Established multicast streaming from source (R1) to receiver (R3) using group `239.1.1.1`
- Validated PIM neighbor relationships, RP mapping, and multicast routing table entries

---

## Topology

![Lab Topology](topology.png)


---

## IP Addressing Plan

| Device | Interface | IP Address | Subnet Mask | Role |
|--------|-----------|------------|-------------|------|
| R1 | Ethernet0/0 | 10.0.12.1 | 255.255.255.252 | Link to RP |
| R1 | Loopback0 | 1.1.1.1 | 255.255.255.255 | Multicast source |
| R2 | Ethernet0/0 | 10.0.12.2 | 255.255.255.252 | Link to R1 |
| R2 | Ethernet0/1 | 10.0.23.1 | 255.255.255.252 | Link to R3 |
| R2 | Loopback0 | 2.2.2.2 | 255.255.255.255 | Rendezvous Point (RP) |
| R3 | Ethernet0/0 | 10.0.23.2 | 255.255.255.252 | Link to RP |
| R3 | Loopback0 | 3.3.3.3 | 255.255.255.255 | Multicast receiver |

---

## Configuration Implementation

### Layer 3 Unicast Routing (OSPF)

OSPF Area 0 configured on all routers to ensure unicast reachability between loopbacks — a prerequisite for multicast control plane communication.

### Multicast Configuration

| Configuration Element | Command |
|----------------------|---------|
| Enable multicast routing | `ip multicast-routing` |
| PIM mode (all interfaces) | `ip pim sparse-mode` |
| Static RP definition | `ip pim rp-address 2.2.2.2` |
| IGMP join (receiver) | `ip igmp join-group 239.1.1.1` |

### Multicast Parameters

| Parameter | Value |
|-----------|-------|
| Multicast group | `239.1.1.1` |
| RP address | `2.2.2.2` (R2 loopback) |
| Source address | `1.1.1.1` (R1 loopback) |
| Receiver address | `3.3.3.3` (R3 loopback) |

---

## Verification & Validation

### IP Connectivity & OSPF

![IP Brief R1](ip-brief-r1.png)
*R1 interface configuration — IPs correctly assigned.*

![IP Route R1](ip-route-R1.png)
*R1 OSPF routing table — RP (2.2.2.2) and receiver (3.3.3.3) reachable via OSPF.*

### Multicast Infrastructure

![Multicast Enabled](multicast-enabled.png)
*Global multicast routing enabled on R2 — `ip multicast-routing` active.*

![PIM Interfaces](pim-int.png)
*PIM Sparse Mode (`v2/S`) verified on all R2 interfaces, including loopback.*

![PIM Neighbors](pim-neig.png)
*PIM neighbor adjacency established — R1 sees R2 as neighbor.*

### RP Mapping

![RP Mapping](rp-mapping.png)
*Static RP `2.2.2.2` successfully mapped for multicast group.*

### Multicast Routing Table

![IP Mroute](ip-mroute.png)
- `(*, 239.1.1.1)` entry present — IGMP join received from receiver
- Outgoing interface list includes `Loopback0` (receiver interface)
- Flags indicate Sparse mode (`S`) and local join (`L`)

---

## Testing & Results

| Test | Command | Expected Result | Status |
|------|---------|-----------------|--------|
| Unicast reachability | `ping 2.2.2.2` from R1 | Success | ✅ |
| PIM neighbor formation | `show ip pim neighbor` | Adjacent router listed | ✅ |
| RP mapping | `show ip pim rp mapping` | RP 2.2.2.2 displayed | ✅ |
| Multicast route | `show ip mroute` | (*, 239.1.1.1) entry present | ✅ |

---


## Skills Demonstrated

| Skill | Proficiency |
|-------|-------------|
| PIM Sparse Mode configuration | ✅ |
| Static RP deployment | ✅ |
| IGMP join configuration | ✅ |
| Multicast routing verification (`show ip mroute`, `show ip pim neighbor`, `show ip pim rp mapping`) | ✅ |
| OSPF for unicast reachability | ✅ |

---

*Documented by Salim Aden*
