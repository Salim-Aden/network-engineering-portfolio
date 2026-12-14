
# VRF-LITE 

## Lab Overview

- Configured VRF-lite on a provider router (R2) to isolate traffic between two customer routers (R1 and R3) in **Cisco Modeling Labs (CML)**
- Created two VRFs — `VRF_RED` (R1 side) and `VRF_BLUE` (R3 side) — with completely separate routing tables
- Assigned R2's physical interfaces to their respective VRFs
- Demonstrated that after VRF configuration, R1 and R3 cannot communicate with each other, proving VRF isolation
- Verified VRF routing tables using `show ip route vrf` commands

---

## Topology

![topology](topology.png)

---

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask | VRF |
|--------|-----------|------------|-------------|-----|
| R1 | Ethernet0/0 | 10.0.12.1 | 255.255.255.252 | Global |
| R2 | Ethernet0/0 | 10.0.12.2 | 255.255.255.252 | VRF_RED |
| R2 | Ethernet0/1 | 10.0.23.1 | 255.255.255.252 | VRF_BLUE |
| R3 | Ethernet0/0 | 10.0.23.2 | 255.255.255.252 | Global |
---

## Objectives
- Configure VRFs on a provider router to create separate routing tables
- Assign physical interfaces to VRFs
- Verify complete traffic isolation between VRFs
- Understand the difference between global routing table and VRF-specific tables

---

## VRF Configuration

### R2 VRF Definitions

![R2-vrf-config](R2-vrf-config.png)

```
vrf definition VRF_RED
 !
 address-family ipv4
 exit-address-family

vrf definition VRF_BLUE
 !
 address-family ipv4
 exit-address-family
```

### R2 Interface Assignment

```
interface Ethernet0/0
 vrf forwarding VRF_RED
 ip address 10.0.12.2 255.255.255.252

interface Ethernet0/1
 vrf forwarding VRF_BLUE
 ip address 10.0.23.1 255.255.255.252
```

**Note:** When `vrf forwarding` is applied to an interface, the IP address is removed and must be reapplied.

---

## Verification

### IP Interface Brief

![Ip-brief](Ip-brief.txt)

All interfaces are correctly configured and in the up/up state.

### VRF Routing Tables

#### VRF_RED Routing Table

![sh-ip-route-vrf_red](sh-ip-route-vrf_red.png)

```
Routing Table: VRF_RED
C    10.0.12.0/30 is directly connected, Ethernet0/0
L    10.0.12.2/32 is directly connected, Ethernet0/0
```

Only the directly connected subnet `10.0.12.0/30` appears in VRF_RED. No routes to `10.0.23.0/30`.

#### VRF_BLUE Routing Table

![sh-ip-route-vrf_blue](sh-ip-route-vrf_blue.png)

```
Routing Table: VRF_BLUE
C    10.0.23.0/30 is directly connected, Ethernet0/1
L    10.0.23.1/32 is directly connected, Ethernet0/1
```

Only the directly connected subnet `10.0.23.0/30` appears in VRF_BLUE. No routes to `10.0.12.0/30`.

#### Global Routing Table

The global routing table on R2 has no routes to either `10.0.12.0/30` or `10.0.23.0/30` — all routes are isolated inside their respective VRFs.

---

## Connectivity Testing

### Before VRF Configuration

![Ping-before-vrf-r1-r2-r3](Ping-before-vrf-r1-r2-r3.png)

| Test | Source | Destination | Result |
|------|--------|-------------|--------|
| Direct neighbor | R1 | 10.0.12.2 (R2 eth0) | ✅ 5/5 — 100% |
| Cross subnet | R1 | 10.0.23.1 (R2 eth1) | ✅ 5/5 — 100% |

Before VRF, R1 could reach both of R2's interfaces because R2 had a global routing table.

### After VRF Configuration

![after-vrf-ping-r3-r2](after-vrf-ping-r3-r2.png)

| Test | Source | Destination | Result | Reason |
|------|--------|-------------|--------|--------|
| Direct neighbor | R3 | 10.0.23.1 (R2 eth1) | ✅ 5/5 — 100% | Directly connected within same VRF |
| Cross VRF | R1 | 10.0.23.1 | ❌ FAILED | R1 cannot reach R2 eth1 — it's in different VRF |

After VRF configuration, R1 and R3 are completely isolated from each other. Each customer router can only reach the provider interface in its assigned VRF.

---

## Show VRF Command

```
R2# show vrf
Name        Default RD    Protocols    Interfaces
VRF_BLUE    <not set>     ipv4         Et0/1
VRF_RED     <not set>     ipv4         Et0/0
```

This confirms both VRFs are configured and have their respective interfaces assigned.

---

## Troubleshooting Notes

- **IP address disappears after `vrf forwarding`** — this is expected. Always reapply the IP address after assigning the interface to a VRF
- **VRF routes not appearing** — verify the interface is in the correct VRF using `show vrf` and `show ip interface brief`
- **Cannot ping across VRFs** — this is by design. VRFs provide complete isolation. Use route leaking if communication is required (not covered in this lab)
- **No default RD** — RD (Route Distinguisher) is not required for VRF-lite. It is only needed for MPLS L3VPNs

---

## Lessons Learned

- **VRF-lite creates completely isolated routing tables** — each VRF has its own independent routing table, CEF table, and forwarding logic
- **The provider router becomes invisible to cross-VRF traffic** — R2 has separate routing tables, so R1 and R3 cannot see each other's routes
- **VRFs are per-interface, not per-router** — different interfaces on the same router can belong to different VRFs
- **VRF-lite does not require RD/RT** — those are MPLS VPN constructs. For enterprise-grade VRF-lite, only `vrf definition` and `vrf forwarding` are needed
- **`show ip route vrf [name]` is the primary verification tool** — always check the VRF-specific routing table to confirm isolation

---

## Skills Demonstrated

- VRF definition and configuration using `vrf definition`
- Interface assignment to VRFs using `vrf forwarding`
- VRF routing table verification using `show ip route vrf`
- Understanding of VRF isolation between customer networks
- Difference between global routing table and VRF-specific tables

---

*Documented by Salim Aden*
