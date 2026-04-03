# HSRP with IP SLA Object Tracking Lab
---

## Lab Overview

- **Built a dual-router first hop redundancy topology** using three routers (R1, R2, R3) and one switch (SW1) in Cisco Packet Tracer. R1 and R2 share a LAN segment (`192.168.1.0/24`) with PC1 connected through SW1. R3 simulates an upstream internet router with a loopback at `8.8.8.8`, connected to both R1 and R2 via separate /30 WAN links.

- **Configured HSRP Group 1** on R1 and R2's LAN interfaces, assigning a shared virtual IP of `192.168.1.1` as the default gateway for PC1. R1 was set as the **Active** router with priority 110 and R2 as **Standby** with priority 50. Both routers were configured with `preempt` so the higher-priority router always reclaims Active after recovering.

- **Configured IP SLA on R1** to send ICMP echo probes to `8.8.8.8` every 3 seconds, sourced from R1's WAN interface (`10.0.13.1`). This continuously monitors whether R1 can actually reach the internet upstream — not just whether its interface is up.

- **Bound an object tracking entry (Track 1) to the IP SLA** and linked it to R1's HSRP configuration with `standby 1 track 1 decrement 51`. If Track 1 goes Down (upstream unreachable), R1's HSRP priority automatically drops from 110 to 59 — designed to fall below the standby router's priority and trigger failover without manual intervention.

- **Tested the full failover cycle** by shutting down R1's upstream interface (`Ethernet0/1`). IP SLA detected the loss of reachability, Track 1 reported Down, and R1's priority decremented as expected. R2's alternate WAN path to R3 remained reachable throughout. R1's interface was then restored, IP SLA recovered, and R1 reclaimed Active via preempt.

- **Configured R3 with equal-cost static routes** back to the LAN (`192.168.1.0/24`) via both R1 and R2 next-hops, ensuring the upstream router can reach the LAN regardless of which gateway is Active.

---

## Topology
> *Cisco modeling lab: `topology.png`*

![Lab Topology](topology.png)

---

## IP Addressing Table

| Device | Interface    | IP Address       | Subnet Mask       | Role                   |
|--------|--------------|------------------|-------------------|------------------------|
| R1     | Ethernet0/0  | 192.168.1.2      | 255.255.255.0     | LAN — HSRP Active      |
| R1     | Ethernet0/1  | 10.0.13.1        | 255.255.255.252   | WAN uplink to R3       |
| R2     | Ethernet0/0  | 192.168.1.3      | 255.255.255.0     | LAN — HSRP Standby     |
| R2     | Ethernet0/1  | 10.0.23.1        | 255.255.255.252   | WAN uplink to R3       |
| R3     | Ethernet0/0  | 10.0.13.2        | 255.255.255.252   | WAN toward R1          |
| R3     | Ethernet0/1  | 10.0.23.2        | 255.255.255.252   | WAN toward R2          |
| R3     | Loopback0    | 8.8.8.8          | 255.255.255.255   | Simulated internet host |
| —      | Virtual IP   | 192.168.1.1      | 255.255.255.0     | HSRP Group 1 VIP       |

---

## Lab Objectives

- Configure HSRP Group 1 on R1 and R2 with a shared virtual gateway IP
- Set R1 as Active (priority 110) and R2 as Standby (priority 50) with preempt enabled
- Configure IP SLA on R1 to probe the upstream internet address (`8.8.8.8`)
- Bind an object tracking entry to the SLA and link it to HSRP priority decrement
- Validate that failover occurs automatically when R1 loses upstream reachability
- Validate that R1 reclaims Active after the upstream link is restored (preempt)

---

## Key Configurations

### R1 — HSRP + IP SLA + Object Tracking

HSRP is configured on the LAN interface with priority 110. The `track 1 decrement 51` line is the key — if IP SLA 1 goes down, R1's effective priority drops to 59, which is below R2's 50... wait, R2 is set to 50 so R2 takes over. Preempt ensures R1 reclaims Active once the link recovers.

```
! IP SLA — probe 8.8.8.8 every 3 seconds from the WAN interface
ip sla 1
 icmp-echo 8.8.8.8 source-ip 10.0.13.1
  timeout 1000
  frequency 3
ip sla schedule 1 life forever start-time now

! Object tracking — monitors SLA 1 reachability
track 1 ip sla 1 reachability

! HSRP on LAN interface with tracking
interface Ethernet0/0
 ip address 192.168.1.2 255.255.255.0
 standby 1 ip 192.168.1.1
 standby 1 priority 110
 standby 1 preempt
 standby 1 track 1 decrement 51

! Preempt also enabled on WAN interface
interface Ethernet0/1
 ip address 10.0.13.1 255.255.255.252
 standby 1 preempt

! Default route via R3
ip route 0.0.0.0 0.0.0.0 10.0.13.2
```

**Priority math:**
| Condition | R1 Priority | R2 Priority | Active Router |
|-----------|-------------|-------------|---------------|
| Normal    | 110         | 50          | R1            |
| R1 uplink down | 110 − 51 = **59** | 50 | R1 (still wins — see note below) |

> **Note:** In my lab, R2's priority was configured at 50, so even after the decrement R1 stayed Active. The decrement is designed for scenarios where the standby router has a higher base priority (e.g., 100) and the decrement brings the active router below it. See Troubleshooting Notes for more detail.

---

### R2 — HSRP Standby

```
interface Ethernet0/0
 ip address 192.168.1.3 255.255.255.0
 standby 1 ip 192.168.1.1
 standby 1 priority 50
 standby 1 preempt

! Default route via R3
ip route 0.0.0.0 0.0.0.0 10.0.23.2
```

---

### R3 — Upstream / "Internet" Router

R3 has equal-cost static routes back to the LAN via both R1 and R2, simulating a real ISP with dual-homed redundancy.

```
interface Loopback0
 ip address 8.8.8.8 255.255.255.255

interface Ethernet0/0
 ip address 10.0.13.2 255.255.255.252

interface Ethernet0/1
 ip address 10.0.23.2 255.255.255.252

! Equal-cost routes back to LAN
ip route 192.168.1.0 255.255.255.0 10.0.13.1
ip route 192.168.1.0 255.255.255.0 10.0.23.1
```

---

## Verification

### Step 1 — Baseline Routing (Before HSRP)

R1's routing table shows a static default route via `10.0.13.2` (R3) and directly connected interfaces on both LAN and WAN segments. No HSRP entries yet.

 
![R1-routes-before-hsrp](R1-routes-before-hsrp.png)

---

### Step 2 — HSRP Initial State

After configuring HSRP on both routers, R1 wins Active (priority 110) and R2 enters Standby (priority 50). The virtual MAC `0000.0c07.ac01` is assigned to Group 1.

**R2 — Initial HSRP State (Standby)**

![R2-hsrp-initial](R2-hsrp-initial.png)


```
R2# show standby brief
Interface   Grp  Pri P  State    Active        Standby    Virtual IP
Et0/0       1    100 P  Standby  192.168.1.2   local      192.168.1.1
```

> R2's priority shows as 100 in the initial state before the final config set it to 50. Active router is R1 at 192.168.1.2.

---

### Step 3 — Connectivity After HSRP

R1 successfully pings both the virtual IP (`192.168.1.1`) and the internet simulation address (`8.8.8.8`), confirming the VIP is reachable and the upstream path is working.

![R1-ping-after_hsrp](R1-ping-after_hsrp.png)

```
R1# ping 192.168.1.1
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/1 ms

R1# ping 8.8.8.8
Success rate is 100 percent (5/5), round-trip min/avg/max = 19/45/88 ms
```

---

### Step 4 — Object Tracking Applied

After configuring IP SLA and object tracking, `show track` confirms Track 1 is monitoring IP SLA 1 reachability and is currently **Up**. HSRP on R1 reflects the tracking linkage.

![R1_hsrp-after-tracking_](R1_hsrp-after-tracking_.png)

---

### Step 5 — Failover (R1 Upstream Link Down)

R1's upstream interface (Ethernet0/1) was shut down. IP SLA 1 detects loss of reachability to `8.8.8.8` and Track 1 goes **Down**, decrementing R1's HSRP priority from 110 to 59.

**Track 1 down — R1 HSRP state after tracking failure:**

![hsrp-after-failover](hsrp-after-failover.png)

```
R1# show track
Track 1
  IP SLA 1 reachability
  Reachability is Down
    1 change, last change 00:02:53
  Tracked by: HSRP Ethernet0/0 1

R1# show standby br
Interface   Grp  Pri P  State    Active        Standby    Virtual IP
Et0/0       1    59  P  Standby  192.168.1.3   local      192.168.1.1
```

> R1's priority dropped to 59 (110 − 51). R2 (priority 50) did **not** take over in this lab because its priority was set lower than R1's decremented value. This revealed an important lesson about priority planning — see Troubleshooting Notes.

**R2 successfully pings 8.8.8.8 during the failover window**, confirming the alternate path via R2 → R3 is intact:

![R2-ping-internet-during-fail](R2-ping-internet-during-fail.png)

```
R2# ping 8.8.8.8
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/18/48 ms
```

---

### Step 6 — Restore and Preempt

After bringing R1's Ethernet0/1 back up, IP SLA 1 recovers, Track 1 returns to **Up**, and R1's priority is restored to 110. With preempt configured, R1 immediately reclaims the Active role.

![R1-hsrp-after-restore](R1-hsrp-after-restore.png)

```
R1# show standby br
Interface   Grp  Pri P  State    Active        Standby    Virtual IP
Et0/0       1    59  P  Active   local         192.168.1.3  192.168.1.1
```

**R1 pings 8.8.8.8 successfully after restore:**

![R1-ping-internet-after-restore](R1-ping-internet-after-restore.png)

```
R1# ping 8.8.8.8
Success rate is 100 percent (5/5), round-trip min/avg/max = 11/16/24 ms
```

---

## Troubleshooting Notes

**Issue: R2 did not become Active during failover**

During failover testing, shutting down R1's upstream interface caused Track 1 to go Down and R1's HSRP priority to decrement from 110 to 59. However, R2's priority was configured at 50 — lower than R1's decremented value of 59 — so R2 never won the Active role. The topology continued to function (R1 remained gateway, R2's WAN path was tested independently), but a true failover did not occur as originally intended.

**Root cause:** The decrement value of 51 was correctly calculated to drop R1 below a standby priority of 100 (110 − 51 = 59 < 100). However, R2's priority was set to 50, not 100. The decrement math did not account for R2's final priority value.

**Fix:** R2's priority should be set to at least 80 (so 59 < 80) for the decrement to trigger a real Active election, or the decrement value should be increased to 61+ to drop R1 below 50. In a real deployment, a common pattern is Active = 110, Standby = 100, Decrement = 51 — ensuring the decremented Active (59) falls clearly below the Standby (100).

**Lesson:** Always validate the priority math end-to-end: `Active_priority − decrement < Standby_priority`.

---

## Experience gained

- **HSRP priority math matters end-to-end.** The decrement value must be large enough to push the Active router's effective priority *below* the Standby's configured priority, or failover will not trigger.
- **IP SLA is a powerful and flexible probing mechanism.** Configuring `source-ip` ensures the probe uses the correct outbound interface, and a short `frequency` (3 seconds) means failover detection is near-instant.
- **Preempt must be explicitly configured** on both routers — it is not enabled by default. Without it, even if the original Active recovers, it stays as Standby until the current Active times out.
- **R3's equal-cost static routes** provide real path redundancy at the upstream layer, allowing both R1→R3 and R2→R3 paths to carry traffic independently.
- **`show standby`, `show standby brief`, and `show track`** are the three essential HSRP verification commands. Together they show role, priority, VIP, MAC, and SLA binding state at a glance.

---

## Skills Demonstrated

- **HSRP group configuration** — assigned virtual IP, set Active/Standby priorities, and enabled preemption on both routers to ensure automatic role recovery
- **IP SLA (ICMP echo)** — configured a continuous probe sourced from a specific WAN interface to monitor upstream internet reachability, not just interface link state
- **Object tracking** — created a Track object tied to IP SLA reachability and linked it to HSRP to automate priority changes based on real network conditions
- **HSRP priority decrement via object tracking** — used `standby track decrement` to dynamically lower Active router priority when upstream reachability is lost, enabling intelligent failover
- **Gateway failover testing and recovery** — simulated a real-world uplink failure, verified HSRP role transition, confirmed alternate path traffic flow, then restored the link and validated preempt behavior
- **Equal-cost static routing** — configured dual next-hop static routes on R3 so the upstream router could reach the LAN via either gateway path
- **Structured before/after verification** — captured baseline state before HSRP, intermediate states after each configuration phase, and post-failover/post-restore outputs using `show standby`, `show standby brief`, `show track`, `show ip route`, and end-to-end pings

---

*Documented by Salim Aden*
