# MST — Multiple Spanning Tree Lab

---

## Lab Overview

- Built a triangle topology with 3 switches (SW1, SW2, SW3) in **Cisco Modeling Labs (CML)**
- Created VLANs 1–10 on all three switches
- Enabled MST mode (`spanning-tree mode mst`) and configured a shared MST region named **SALIM**, revision **1**
- Mapped odd VLANs (1, 3, 5, 7, 9) to **Instance 1** and even VLANs (2, 4, 6, 8, 10) to **Instance 2**
- SW1 was elected root bridge for Instance 1 (priority 24577) with all ports in Designated Forwarding state
- SW2 acts as root for Instance 2 — confirmed through region configuration output
- Verified MST region consistency, instance VLAN mapping, and per-instance root bridge election

---

## Topology

![topology](topology.png)


---

## Objectives

- Create VLANs 1–10 and verify they are active across all switches
- Enable MST mode and configure a consistent MST region across all switches
- Map VLANs to MST instances to achieve per-instance load balancing
- Elect a different root bridge per instance to distribute traffic across topology links
- Verify instance mapping, root election, and port roles per instance

---

## MST Region Configuration

![MST-REG](MST-REG.png)

All three switches must share the same **region name**, **revision number**, and **VLAN-to-instance mapping** to be part of the same MST region. Any mismatch causes the switch to appear as a separate region boundary.

| Parameter | Value |
|-----------|-------|
| Region Name | SALIM |
| Revision | 1 |
| Instances configured | 3 (0, 1, 2) |

### VLAN-to-Instance Mapping

| Instance | VLANs Mapped | Root Bridge |
|----------|--------------|-------------|
| 0 (IST) | 11–4094 (unmapped VLANs) | — |
| 1 | 1, 3, 5, 7, 9 | SW1 |
| 2 | 2, 4, 6, 8, 10 | SW2 |

---

## VLAN Creation

![Vlans](Vlans.png)

VLANs 1–10 were created and verified as active on all switches. SW3's `show vlan brief` confirms all ten VLANs (1 through VLAN0010) are present and active before MST was applied.

---

## MST Mode

![MST-MODE](MST-MODE.png)

MST was enabled with `spanning-tree mode mst`. The output of `show spanning-tree` on SW1 shows **MST0** (the Internal Spanning Tree) running protocol **mstp**, with SW1 as the root for MST0 at priority 32768. As MST mode was applied, ports transition through Learning (LRN) before reaching Forwarding (FWD).

---

## Instance 1 — Root Bridge Verification

![mst-1-root](mst-1-root.png)

SW1 is confirmed as root for **MST Instance 1**. Priority is **24577** (24576 + sys-id-ext 1), and all four ports are Designated Forwarding — confirming SW1 has the best Bridge ID for Instance 1 and no port needs to block.

| Field | Value |
|-------|-------|
| Instance | MST1 |
| VLANs mapped | 1, 3, 5, 7, 9 |
| Root bridge | SW1 |
| Bridge priority | 24577 (24576 + sysid 1) |
| Bridge address | aabb.cc00.0400 |
| All ports | Designated FWD |

---

## Verification Summary

| Check | Command | Result |
|-------|---------|--------|
| VLANs active | `show vlan brief` | VLANs 1–10 active on all switches |
| MST mode enabled | `show spanning-tree` | Protocol shows mstp |
| Region consistency | `show spanning-tree mst configuration` | Name SALIM, Revision 1, same mapping all switches |
| Instance 1 root | `show spanning-tree mst 1` | SW1 — priority 24577, all ports Designated FWD |
| Instance 2 root | `show spanning-tree mst 2` | SW2 — confirmed via region config |

---

## Troubleshooting Notes

- **Switches not in the same region** — if region name, revision, or VLAN mapping differs on any switch, that switch becomes a region boundary. Always configure MST region on all switches identically before verifying
- **All VLANs falling into Instance 0** — if VLAN mapping is missing or incorrect, all VLANs default to the IST (Instance 0). Verify with `show spanning-tree mst configuration` on every switch
- **Wrong root bridge winning** — MST root election is per-instance. If priority is not explicitly set, the switch with the lowest MAC wins by default. Set priority explicitly per instance with `spanning-tree mst <instance> priority <value>`
- **Ports stuck in Learning** — normal during MST mode transition. Ports move from LRN to FWD after the forward delay timer. If ports stay in LRN, check for region mismatches causing the switch to treat its neighbour as a boundary

---

## Lessons Learned

- **MST solves the per-VLAN STP scalability problem** — classic PVST+ runs one STP instance per VLAN, which means 100 VLANs = 100 STP instances. MST groups VLANs into instances, drastically reducing CPU and memory overhead
- **Region consistency is non-negotiable** — a single character difference in region name or a mismatched revision number silently places a switch outside the region, changing the entire STP topology
- **Per-instance root bridges enable traffic load balancing** — by making SW1 root for odd VLANs and SW2 root for even VLANs, both uplinks in the triangle are actively forwarding traffic rather than one being blocked
- **Instance 0 (IST) always exists** — it carries all VLANs not explicitly mapped to another instance. It also carries MST BPDUs for the entire region

---

## Skills Demonstrated

- MST region configuration — region name, revision, VLAN-to-instance mapping
- Per-instance root bridge election using bridge priority manipulation
- VLAN creation and verification across multiple switches
- MST verification using `show spanning-tree mst configuration` and `show spanning-tree mst <instance>`
- Understanding of MST region boundaries and the Internal Spanning Tree (IST)
- Load balancing across topology links using multiple MST instances with different root bridges

---

*Documented by Salim Aden*
