
# GRE Tunnel Lab

## Lab Overview

- Built a GRE tunnel between Customer-A (R1) and Customer-B (R3) transiting through a Provider router (R2) in **Cisco Modeling Labs (CML)**
- R2 has no knowledge of the tunnel — it only forwards the encapsulated packets between its two interfaces as plain IP
- Configured Tunnel0 on R1 and R3 with tunnel source/destination pointing at their physical WAN interfaces
- Assigned a `/30` tunnel address space (`10.0.0.0/30`) for tunnel endpoint communication
- Added static routes on both R1 and R3 to route loopback traffic over Tunnel0 and to provide reachability to the remote physical subnet for tunnel keepalive
- Verified tunnel state, MTU, and end-to-end loopback reachability across the overlay

---

## Topology

![topology](topology.png)

---

## IP Addressing Table

| Device     | Interface  | IP Address   | Subnet Mask       | Role                  |
|------------|------------|--------------|-------------------|-----------------------|
| R1         | Ethernet0/0| 10.0.12.1    | 255.255.255.252   | WAN toward Provider   |
| R1         | Tunnel0    | 10.0.0.1     | 255.255.255.252   | GRE tunnel endpoint   |
| R1         | Loopback0  | 2.2.2.2      | 255.255.255.255   | Simulated LAN/host    |
| R2         | Ethernet0/0| 10.0.12.2    | 255.255.255.252   | WAN toward R1         |
| R2         | Ethernet0/1| 10.0.23.1    | 255.255.255.252   | WAN toward R3         |
| R3         | Ethernet0/0| 10.0.23.2    | 255.255.255.252   | WAN toward Provider   |
| R3         | Tunnel0    | 10.0.0.2     | 255.255.255.252   | GRE tunnel endpoint   |
| R3         | Loopback0  | 1.1.1.1      | 255.255.255.255   | Simulated LAN/host    |

---

## Objectives

- Configure a GRE tunnel between R1 and R3 transiting an untrusted provider network
- Route private loopback addresses over the tunnel without exposing them to the provider
- Verify tunnel state and end-to-end reachability across the overlay
- Understand GRE encapsulation overhead and its effect on MTU

---

## Tunnel Configuration

### R1

![R1-tunnel-config ](R1-tunnel-conf.png)

```
interface Tunnel0
 ip address 10.0.0.1 255.255.255.252
 tunnel source 10.0.12.1
 tunnel destination 10.0.23.2
```

### R3

![R3-tunnel-config](R3-tunnel-config.png)

```
interface Tunnel0
 ip address 10.0.0.2 255.255.255.252
 tunnel source 10.0.23.2
 tunnel destination 10.0.12.1
```

The tunnel source and destination mirror each other — R1 sources from its physical WAN IP and targets R3's physical WAN IP, and R3 does the reverse. R2 only sees the outer IP header and forwards the packets without any tunnel awareness.

---

## Static Routes

| Router | Destination         | Next Hop / Exit    | Purpose                                  |
|--------|---------------------|--------------------|------------------------------------------|
| R1     | 1.1.1.1/32          | Tunnel0            | Route R3 loopback over the tunnel        |
| R1     | 10.0.23.0/30        | 10.0.12.2          | Reachability to R3's physical subnet     |
| R3     | 2.2.2.2/32          | Tunnel0            | Route R1 loopback over the tunnel        |
| R3     | 10.0.12.0/30        | 10.0.23.1          | Reachability to R1's physical subnet     |

The routes to the remote physical subnets (`10.0.23.0/30` on R1 and `10.0.12.0/30` on R3) are required so the tunnel endpoints can actually reach each other's tunnel destination address — without these, the tunnel stays down.

---

## Verification

### Baseline — Before GRE (No End-to-End Reachability)

![before-gre-ping-r1-r2-r3](before-gre-ping-r1-r2-r3.png)
![before-gre-ping-r3-r2](before-gre-ping-r3-r2.png)

R1 could reach its directly connected neighbor (`10.0.12.2`) but could not reach R3's subnet (`10.0.23.1`) — confirming there was no cross-provider reachability before the tunnel was built.

### After GRE — Tunnel Up and Loopbacks Reachable

![ping-tunnel-r1-to-r3](ping-tunnel-r1-to-r3.png)
![ping-over-tunnel-r1-r3-loopback](ping-over-tunnel-r1-r3-loopback.png)
![ping-over-tunnel-r3-r1-loopback](ping-over-tunnel-r3-r1-loopback.png)

| Test | Source | Destination | Result |
|------|--------|-------------|--------|
| Tunnel endpoint ping | R1 | 10.0.23.2 | ✅ 5/5 — 100% |
| Loopback over tunnel | R1 | 1.1.1.1 (R3 Lo0) | ✅ 5/5 — 100% |
| Loopback over tunnel | R3 | 2.2.2.2 (R1 Lo0) | ✅ 5/5 — 100% |

### Tunnel Interface State

```
Tunnel0 is up, line protocol is up
  Internet address is 10.0.0.1/30
  MTU 17916 bytes
  Tunnel transport MTU 1476 bytes
  Tunnel source 10.0.12.1, destination 10.0.23.2
  Tunnel protocol/transport GRE/IP
```

---

## GRE MTU and Overhead

![tunnel-mtu](tunnel-mtu.png)

GRE adds a **24-byte overhead** to every packet — 20 bytes for the outer IP header and 4 bytes for the GRE header itself. This reduces the effective tunnel transport MTU from the standard 1500 bytes to **1476 bytes**.

| Layer | Header Size | Notes |
|-------|-------------|-------|
| Outer IP header | 20 bytes | Added by GRE encapsulation |
| GRE header | 4 bytes | Tunnel protocol header |
| **Total overhead** | **24 bytes** | — |
| Standard Ethernet MTU | 1500 bytes | Physical interface default |
| **Tunnel transport MTU** | **1476 bytes** | 1500 − 24 = 1476 |

In production this matters for applications sending large frames — without MTU adjustment or TCP MSS clamping, packets exceeding 1476 bytes will be fragmented or dropped silently.

---

## Troubleshooting Notes

- **Tunnel stays down** — most common cause is missing reachability to the tunnel destination. The route to the remote physical subnet (`10.0.23.0/30` from R1, `10.0.12.0/30` from R3) must exist before the tunnel can come up
- **Tunnel up but loopbacks unreachable** — the static routes pointing loopback traffic via `Tunnel0` are missing or pointing to the wrong exit. Check `show ip route` on both ends
- **Recursive routing loop** — if the default route and the tunnel destination route overlap incorrectly, the router may try to route tunnel traffic back into the tunnel. Always use a specific host or subnet route to reach the tunnel destination via the physical next hop
- **MTU-related drops** — large packets may fail silently if the application doesn't respect the 1476-byte transport MTU. Configure `ip tcp adjust-mss 1452` on the tunnel interface to clamp TCP MSS and prevent fragmentation issues

---

## Lessons Learned

- **GRE tunnels are stateless by default** — the tunnel comes up as long as the endpoints are reachable, regardless of whether the far-end router is actually running the tunnel config. Always verify with `show interface tunnel0` on both sides
- **The provider router needs no tunnel configuration** — R2 only sees the outer IP header and routes it like any other packet. This is the core value of overlay tunneling: the underlay network stays untouched
- **Reachability to the tunnel destination is a prerequisite, not an afterthought** — the route to the remote physical WAN subnet must be in place before the tunnel protocol can form
- **MTU overhead is real and must be planned for** — GRE's 24-byte overhead silently reduces effective payload size. In environments with large frames or VoIP, this needs to be addressed at design time

---

## Skills Demonstrated

- GRE tunnel interface configuration — source, destination, tunnel IP addressing
- Overlay tunnel design separating logical topology from physical underlay
- Static route design for tunnel destination reachability and loopback routing over tunnel
- GRE encapsulation overhead analysis and MTU impact
- Tunnel state verification using `show interface tunnel0`
- End-to-end connectivity testing across a provider network using loopback pings

---

*Documented by Salim Aden*
