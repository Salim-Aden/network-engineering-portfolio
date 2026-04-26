# VLAN + Trunking + Router-on-a-Stick Lab

---

## Lab Overview

- Built a topology with 2 switches (SW-1, SW-2), 1 router (R1), and 2 PCs (PC-1, PC-2) in **Cisco Modeling Labs (CML)**
- Created VLAN 10 (SALES) and VLAN 20 (ENG) on both switches and assigned access ports to each
- Configured 802.1Q trunking on SW-1 Et0/0 and SW-2 Et0/0 to carry both VLANs between switches
- Configured router-on-a-stick on R1 using subinterfaces — Et0/0.10 as the VLAN 10 gateway and Et0/0.20 as the VLAN 20 gateway
- Troubleshot a native VLAN mismatch — SW-1 was set to native VLAN 999 while SW-2 defaulted to native VLAN 1, causing CDP warnings and potential traffic issues
- Verified inter-VLAN routing with pings from R1 to both gateways and confirmed routing table shows both subnets as directly connected

---

## Topology

![topology](topology.png)



---

## Objectives

- Create VLANs and assign meaningful names on both switches
- Configure 802.1Q trunk links to carry multiple VLANs between switches and to the router
- Configure router-on-a-stick subinterfaces for inter-VLAN routing
- Verify VLAN membership, trunk status, and routing table
- Identify and fix a native VLAN mismatch on the trunk

---

## VLAN and IP Addressing Table

| VLAN | Name | Subnet | Gateway (R1) | PC |
|------|------|--------|--------------|----|
| 10 | SALES | 192.168.10.0/24 | 192.168.10.1 (Et0/0.10) | PC-1 (SW-1 Et0/1) |
| 20 | ENG | 192.168.20.0/24 | 192.168.20.1 (Et0/0.20) | PC-2 (SW-2 Et0/1) |

---

## VLAN Creation

![Vlan-Creation](Vlan-Creation.png)

VLANs 10 (SALES) and 20 (ENG) were created on both switches. SW-1 shows VLAN 10 active on Et0/1 (PC-1's access port). SW-2 shows VLAN 20 active on Et0/1 (PC-2's access port).

---

## Access Port Assignment

![Access-vlan10](Access-vlan10.png)

SW-1 Et0/1 is assigned to VLAN 10 (SALES). The port is active and PC-1 is the connected device.

![Access-vlan20](Access-vlan20.png)

SW-2 Et0/1 is assigned to VLAN 20 (ENG). The port is active and PC-2 is the connected device.

---

## Trunk Configuration and Verification

![trunk-verify](trunk-verify.png)

Both SW-1 Et0/0 and SW-2 Et0/0 were configured as 802.1Q trunks. VLANs 1, 10, and 20 are active and forwarding on the trunk.

| Switch | Port | Mode | Encapsulation | Active VLANs |
|--------|------|------|---------------|--------------|
| SW-1 | Et0/0 | on | 802.1Q | 1, 10, 20 |
| SW-2 | Et0/0 | on | 802.1Q | 1, 10, 20 |

---

## Troubleshooting — Native VLAN Mismatch

![trunk-broken](trunk-broken.png)

After initial trunk configuration, SW-1's native VLAN was set to **999** while SW-2 defaulted to native VLAN **1**. This mismatch causes CDP warnings and can result in native VLAN traffic being misclassified or dropped. Untagged frames sent by SW-1 as VLAN 999 are received by SW-2 as VLAN 1 — a silent traffic misclassification.

![trunk-fixed](trunk-fixed.png)

SW-1's native VLAN was corrected to **1** to match SW-2. Both sides now show native VLAN 1, resolving the mismatch.

> **Key point:** Native VLAN must match on both ends of a trunk. A mismatch does not bring the trunk down — it silently miscategorises untagged frames, making it one of the harder trunk issues to spot without `show interfaces trunk`.

---

## Router-on-a-Stick Configuration

![Router IP](router-ip.png)

R1 uses subinterfaces on Et0/0 to route between VLANs. Each subinterface is configured with `encapsulation dot1q <vlan-id>` and assigned the gateway IP for that VLAN.

| Subinterface | Encapsulation | IP Address | Gateway For |
|--------------|---------------|------------|-------------|
| Et0/0.10 | dot1Q VLAN 10 | 192.168.10.1/24 | VLAN 10 — SALES |
| Et0/0.20 | dot1Q VLAN 20 | 192.168.20.1/24 | VLAN 20 — ENG |

---

## Verification

### Routing Table — R1

![show ip route](sh_ip_route.png)

R1's routing table shows both VLAN subnets as directly connected via the subinterfaces — confirming the subinterfaces are up and routing is active.

| Network | Type | Interface |
|---------|------|-----------|
| 192.168.10.0/24 | C — Connected | Ethernet0/0.10 |
| 192.168.10.1/32 | L — Local | Ethernet0/0.10 |
| 192.168.20.0/24 | C — Connected | Ethernet0/0.20 |
| 192.168.20.1/32 | L — Local | Ethernet0/0.20 |

### Ping — VLAN 10 Gateway

![ping_192.168.10.1](ping_192.168.10.1.png)

R1 successfully pings its own VLAN 10 subinterface gateway — 5/5, 100% success.

### Ping — VLAN 20 Gateway

![ping_192.168.20.1](ping_192.168.20.1.png)

R1 successfully pings its own VLAN 20 subinterface gateway — 5/5, 100% success.

---

## Troubleshooting Notes

- **Native VLAN mismatch** — SW-1 had native VLAN 999; SW-2 had native VLAN 1. Trunk stayed up but untagged frames were silently misclassified. Fixed by setting SW-1 native VLAN back to 1
- **Subinterface not coming up** — if `encapsulation dot1q` is missing on a subinterface, the interface stays down. The encapsulation command must be configured before the IP address
- **VLAN not in active state** — if a VLAN is assigned to an access port but not created in the VLAN database, the port goes into an inactive state. Always create the VLAN first with `vlan <id>` in global config
- **Physical interface must not have an IP** — in router-on-a-stick, the parent physical interface (Et0/0) must have no IP address assigned. All IPs go on the subinterfaces

---

## Lessons Learned

- **VLANs segment Layer 2 without requiring separate physical links** — VLAN 10 and VLAN 20 share the same physical trunk but are logically isolated from each other
- **Trunking carries multiple VLANs using 802.1Q tagging** — every frame crossing the trunk (except native VLAN frames) is tagged with a 4-byte 802.1Q header identifying its VLAN
- **Native VLAN mismatches are silent and dangerous** — the trunk stays up, traffic appears to flow, but untagged frames land in the wrong VLAN. Always verify native VLAN matches on both ends
- **Router-on-a-stick is a single physical link doing the work of multiple routed interfaces** — subinterfaces make this possible without needing a dedicated router port per VLAN

---

## Skills Demonstrated

- VLAN creation and naming on Cisco switches
- Access port assignment to VLANs
- 802.1Q trunk configuration and verification with `show interfaces trunk`
- Router-on-a-stick subinterface configuration with dot1Q encapsulation
- Native VLAN mismatch identification and resolution
- Inter-VLAN routing verification using routing table and pings

---

*Documented by Salim Aden*
