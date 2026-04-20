# STP Protection Lab — Portfast, BPDU Guard, Root Guard

---

## Lab Overview

- Built a triangle topology with three switches (SW1, SW2, SW3) in **Cisco Modeling Labs (CML)** running RSTP (Rapid PVST+)
- Configured SW1 as the root bridge using `spanning-tree vlan 1 priority 0` and verified all port roles across all three switches
- Identified Root Ports, Designated Ports, and the Alternate/Blocking port on SW2 — confirming STP correctly broke the loop
- Configured PortFast and BPDU Guard on an access port (SW2 Et0/3) to protect against rogue switch connections
- Triggered BPDU Guard by connecting a switch to the protected port — port entered err-disabled state immediately
- Recovered the err-disabled port using `shutdown` / `no shutdown` and confirmed it returned to connected state
- Configured Root Guard on SW1's port facing SW2 to prevent SW2 from ever becoming root bridge
- Attempted to make SW2 root by lowering its priority to 4096 — Root Guard blocked the port into `root-inconsistent` state, protecting SW1's root role

---

## Topology

![topology](topology.png)



## Objectives

- Configure and verify RSTP root bridge election using bridge priority
- Identify and verify all STP port roles — Root, Designated, Alternate, Blocking
- Configure PortFast and BPDU Guard on access ports to protect against rogue devices
- Trigger, observe, and recover from an err-disabled port event
- Configure Root Guard to prevent unauthorized switches from claiming the root role
- Understand the difference between BPDU Guard (access port protection) and Root Guard (root role protection)

---

## Root Bridge Election

![stp-root](stp-root.png)

SW1 was manually configured as root bridge with priority 0. With sys-id-ext added, SW1's effective Bridge ID priority becomes **1** for VLAN 1. SW2 and SW3 both show priority **32769** (32768 + 1 sys-id-ext), confirming SW1 wins the election.

| Switch | Bridge Priority | Bridge MAC | Root? |
|--------|----------------|------------|-------|
| SW1 | 1 (priority 0 + sys-id-ext 1) | aabb.cc00.0200 | ✅ Yes |
| SW2 | 32769 | aabb.cc00.0400 | ❌ No |
| SW3 | 32769 | aabb.cc00.0100 | ❌ No |

---

## Port Roles

![STP-SW2_3](STP-SW2_3.txt)

With SW1 as root, all of SW1's ports are **Designated (FWD)**. SW2 and SW3 each elect a Root Port toward SW1. The redundant link between SW2 and SW3 creates a loop — STP blocks SW2's Et0/1 as the **Alternate** port.

| Switch | Interface | Role | State | Notes |
|--------|-----------|------|-------|-------|
| SW1 | Et0/0–Et0/3 | Designated | FWD | Root bridge — all ports designated |
| SW2 | Et0/0 | Root | FWD | Best path toward SW1 |
| SW2 | Et0/1 | Alternate | **BLK** | Loop prevention — blocked |
| SW2 | Et0/2 | Designated | FWD | Toward SW3 |
| SW3 | Et0/0 | Root | FWD | Best path toward SW1 |
| SW3 | Et0/1–Et0/3 | Designated | FWD | All other ports forwarding |

---

## Alternate Port Detail

![blocking-port-detail](blocking-port-detail.png)

SW2's Et0/1 is in **alternate blocking** state. It receives superior BPDUs from SW3 (which has a better path to the root) and therefore yields — blocking itself to prevent a Layer 2 loop. The port still receives BPDUs (485 received, 7 sent) but does not forward data traffic.

---

## PortFast and BPDU Guard

![portfast-bpduguard](portfast-bpduguard.png)

PortFast was enabled on SW2's Et0/3 (an access port connected to an end device) to allow it to skip the Listening and Learning states and transition directly to Forwarding. BPDU Guard was enabled on the same port to protect against a rogue switch being plugged in.

```
interface Ethernet0/3
 switchport mode access
 spanning-tree portfast
 spanning-tree bpduguard enable
```

> PortFast should only ever be configured on ports connected to end devices — never on uplinks or trunk ports. A PortFast port that receives a BPDU means a switch has been connected where there should not be one.

---

## BPDU Guard Triggered — Err-Disabled

![bpduguard-triggered](bpduguard-triggered.png)

When a rogue switch was connected to Et0/3, it sent BPDUs immediately. BPDU Guard detected this and shut the port down into **err-disabled** state. The port shows as `disabled` in `show interfaces status`, protecting the network from any STP topology change caused by the unauthorized device.

---

## Port Recovery

![Port-recovered](Port-recovered.png)

The err-disabled port was recovered manually using `shutdown` followed by `no shutdown`. After recovery, Et0/3 returned to `connected` state. In production, `errdisable recovery cause bpduguard` can be configured to automate this recovery after a configurable interval.

| Step | Action | Result |
|------|--------|--------|
| Rogue switch connected | BPDU received on PortFast port | Et0/3 → err-disabled |
| `shutdown` applied | Interface administratively down | — |
| `no shutdown` applied | Interface re-enabled | Et0/3 → connected ✅ |

---

## Root Guard

![rootguard-enabled](rootguard-enabled.png)

Root Guard was configured on SW1's port facing SW2 to prevent SW2 from ever winning a root bridge election. Even if SW2's priority is lowered below SW1's, Root Guard will block the port rather than allow a topology change.

```
interface Ethernet0/0   ! SW1 port facing SW2
 spanning-tree guard root
```

When SW2's priority was lowered to 4096 (below SW1's configured priority), SW2 began sending superior BPDUs. Root Guard detected this and moved SW1's port into **root-inconsistent** state — blocking it and preserving SW1 as root bridge. The port automatically recovers once SW2 stops sending superior BPDUs.

---

## Verification Summary

| Feature | Command | Expected Result |
|---------|---------|-----------------|
| Root bridge | `show spanning-tree vlan 1` | SW1 shows "This bridge is the root" |
| Port roles | `show spanning-tree vlan 1` | SW2 Et0/1 = Alternate BLK |
| Blocking port detail | `show spanning-tree int e0/1 detail` | Alternate blocking, BPDUs received |
| BPDU Guard state | `show interfaces status` | Et0/3 = err-disabled after rogue switch |
| Recovery | `shutdown` / `no shutdown` | Et0/3 returns to connected |
| Root Guard | `show spanning-tree inconsistentports` | Port shows root-inconsistent when superior BPDU received |

---

## Troubleshooting Notes

- **Port stays err-disabled after recovery** — check if the rogue device is still connected. The port will re-enter err-disabled immediately if BPDUs are still being received
- **Root Guard doesn't block immediately** — the port must receive a superior BPDU first. If SW2's priority is lowered but no traffic is sent, the port stays forwarding until the next BPDU cycle
- **PortFast on a trunk port** — never configure PortFast on uplinks or trunk ports. A trunk port that transitions immediately to Forwarding can cause temporary loops before STP converges
- **Wrong switch became root** — if a switch with lower MAC wins unexpectedly, explicitly set the desired root bridge priority to 0 (`spanning-tree vlan <id> priority 0`) rather than relying on default priorities

---

## Lessons Learned

- **STP root bridge election is deterministic** — lowest Bridge ID (priority + MAC) wins. Setting priority 0 guarantees root election regardless of MAC address
- **PortFast skips convergence delay but creates risk** — it must always be paired with BPDU Guard on access ports to prevent a loop if a switch is connected
- **Err-disable is a protection mechanism, not a fault** — when BPDU Guard triggers, the port doing exactly what it was configured to do. Recovery is intentionally manual so the rogue device must be physically removed first
- **Root Guard protects the topology from admin mistakes** — lowering a switch's priority on the wrong device in production would normally cause a root election and traffic disruption. Root Guard prevents this silently and recovers automatically

---

## Skills Demonstrated

- RSTP root bridge election — bridge priority configuration and verification
- STP port role identification — Root, Designated, Alternate, Blocking
- PortFast configuration on access ports for fast convergence
- BPDU Guard configuration and err-disabled state triggering and recovery
- Root Guard configuration to enforce root bridge placement
- STP protection verification using `show spanning-tree`, `show spanning-tree detail`, and `show interfaces status`

---

*Documented by Salim Aden*
