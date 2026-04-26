# EIGRP Named Mode Lab

---

## Lab Overview

- Built a triangle topology with 3 routers (R1, R2, R3) in **Cisco Modeling Labs (CML)**
- Configured IP addresses on all physical interfaces and loopbacks — R1 (1.1.1.1), R2 (2.2.2.2), R3 (3.3.3.3)
- Configured EIGRP named mode on all routers using process name **CCNP**, AS **100**, with IPv4 unicast address family
- Advertised all connected networks and set each router's EIGRP router-id to its loopback address
- Verified EIGRP neighbour adjacencies and confirmed full routing table convergence with all loopbacks reachable
- Verified loopback-to-loopback reachability using sourced pings (R1 ping 3.3.3.3 source 1.1.1.1)
- Observed ECMP (Equal-Cost Multi-Path) on R1 for the `10.0.23.0/30` subnet — two equal-cost paths via Et0/0 and Et0/1
- Configured variance to demonstrate unequal-cost load balancing behaviour

---

## Topology

![topology](topology.png)


---

## Objectives

- Configure EIGRP named mode with IPv4 unicast address family on all routers
- Advertise all connected networks and loopbacks into EIGRP AS 100
- Verify neighbour adjacency formation and routing table convergence
- Test end-to-end loopback reachability using sourced pings
- Observe ECMP routing and configure variance for unequal-cost load balancing

---

## IP Addressing Table

| Router | Interface | IP Address | Role |
|--------|-----------|------------|------|
| R1 | Ethernet0/0 | 10.0.12.1/30 | Link to R2 |
| R1 | Ethernet0/1 | 10.0.13.1/30 | Link to R3 |
| R1 | Loopback0 | 1.1.1.1/32 | Router ID / reachability test |
| R2 | Ethernet0/0 | 10.0.12.2/30 | Link to R1 |
| R2 | Ethernet0/1 | 10.0.23.1/30 | Link to R3 |
| R2 | Loopback0 | 2.2.2.2/32 | Router ID / reachability test |
| R3 | Ethernet0/0 | 10.0.23.2/30 | Link to R2 |
| R3 | Ethernet0/1 | 10.0.13.2/30 | Link to R1 |
| R3 | Loopback0 | 3.3.3.3/32 | Router ID / reachability test |

---

## EIGRP Named Mode Configuration

![r3-eigrp-ocnf](r3-eigrp-ocnf.png)

EIGRP named mode was configured on all routers. R3's configuration is shown above — it uses process name **CCNP**, address-family ipv4 unicast AS 100, advertises all connected networks with wildcard masks, and sets the router-id to its loopback address.

| Parameter | Value |
|-----------|-------|
| Process name | CCNP |
| Address family | IPv4 unicast |
| Autonomous System | 100 |
| Router IDs | R1 = 1.1.1.1 / R2 = 2.2.2.2 / R3 = 3.3.3.3 |
| Networks advertised | All connected (loopbacks + physical links) |

> **Named mode vs classic mode:** Named mode consolidates all EIGRP configuration under a single `router eigrp <name>` hierarchy. It supports both IPv4 and IPv6 under the same process and provides more granular per-interface tuning. Classic mode (`router eigrp <ASN>`) is still valid but is being superseded by named mode in modern deployments.

---

## Baseline Connectivity — Before EIGRP

![ping-before-eigrp](ping-before-eigrp.png)

Before EIGRP was configured, R1 could reach its directly connected neighbour (`10.0.12.2`) but had no knowledge of remote networks or loopbacks. This confirmed physical connectivity was working before routing was enabled.

---

## Interface Verification — R1

![ip-brief](ip-brief.png)

R1's interfaces: Ethernet0/0 (`10.0.12.1`) and Ethernet0/1 (`10.0.13.1`) are both up/up. Loopback0 (`1.1.1.1`) is up. Et0/2 and Et0/3 are administratively down and unused.

---

## EIGRP Neighbour Verification

![stub-verfication](stub-verfication.png)

R1 has established EIGRP neighbours with both R2 and R3. The `show ip eigrp neighbors detail` output confirms adjacency via AS(100), with prefixes being exchanged and topology base being advertised to both peers.

| Neighbour | Interface | Hold | SRTT | Prefixes |
|-----------|-----------|------|------|----------|
| 10.0.13.2 (R3) | Et0/1 | 11 sec | 2 ms | 4 |
| 10.0.12.2 (R2) | Et0/0 | 11 sec | 6 ms | 4 |

---

## Routing Table — After EIGRP Convergence

![routing-table](routing-table.png)


R1's full routing table shows all loopbacks and remote subnets learned via EIGRP (marked **D**). Metric `[90/1024640]` for remote loopbacks, `[90/1536000]` for the R2–R3 link.

| Network | Type | Next Hop | Interface |
|---------|------|----------|-----------|
| 2.2.2.2/32 | D — EIGRP | 10.0.12.2 | Et0/0 |
| 3.3.3.3/32 | D — EIGRP | 10.0.13.2 | Et0/1 |
| 10.0.23.0/30 | D — EIGRP | 10.0.13.2 | Et0/1 |
| 10.0.23.0/30 | D — EIGRP | 10.0.12.2 | Et0/0 |

> R1 has **two equal-cost paths** to `10.0.23.0/30` — one via R3 and one via R2. EIGRP installs both into the routing table as ECMP.

---

## Loopback Reachability — Sourced Ping

![ping-loopback](ping-loopback.png)

R1 successfully pings R3's loopback (`3.3.3.3`) sourced from its own loopback (`1.1.1.1`), confirming end-to-end EIGRP reachability across the full topology — 5/5, 100% success.

---

## Variance — Unequal-Cost Load Balancing

### Before Variance

![routes-beofre-varince](routes-beofre-varince.png)

Before variance was configured, R1's EIGRP routing table shows only the best-cost paths installed. `10.0.23.0/30` shows two equal-cost paths (ECMP) but any unequal-cost paths are excluded.

### After Variance

![routes-after-variance](routes-after-variance.png)

After configuring `variance 2` under the EIGRP address family, EIGRP installs additional unequal-cost paths into the routing table — any feasible successor with a metric within 2× the successor's metric is included. This enables true unequal-cost load balancing across multiple paths.

| State | Paths Installed | Load Balancing |
|-------|----------------|----------------|
| Before variance | Best-cost paths only | ECMP (equal cost only) |
| After variance 2 | Successor + feasible successors within 2× metric | Unequal-cost (proportional) |

---

## Troubleshooting Notes

- **Neighbours not forming** — most common causes are mismatched AS number, K-values, or authentication. EIGRP named mode and classic mode cannot form adjacency with each other
- **Routes missing from routing table** — if a network is advertised but not in the routing table, check the feasibility condition. A route must satisfy `RD < FD` to be a feasible successor and eligible for the routing table
- **Variance not installing additional paths** — variance only works for feasible successors. If a path doesn't meet the feasibility condition, variance alone will not install it. Use `show ip eigrp topology all-links` to see all paths including non-feasible ones
- **Router-id conflict** — if two routers share the same router-id, EIGRP adjacency issues can occur. Always set router-id explicitly to the loopback address

---

## Lessons Learned

- **EIGRP named mode is the modern standard** — it consolidates IPv4 and IPv6 under one process and gives per-interface granularity not available in classic mode. All new deployments should use named mode
- **EIGRP's DUAL algorithm pre-computes backup paths** — feasible successors are ready before a failure occurs. When the successor goes down, the feasible successor is promoted instantly with no query process needed
- **Variance enables asymmetric load balancing** — unlike OSPF which only does ECMP, EIGRP with variance can distribute traffic across links with different metrics, proportional to their cost
- **Sourced pings are essential for loopback reachability testing** — a plain `ping 3.3.3.3` from R1 would source from the exit interface, not the loopback. Using `source 1.1.1.1` confirms the loopback itself is reachable end-to-end

---

## Skills Demonstrated

- EIGRP named mode configuration — process name, address-family ipv4 unicast, AS number, network advertisement, router-id
- EIGRP neighbour adjacency verification using `show ip eigrp neighbors detail`
- Routing table verification and EIGRP metric analysis (`show ip route eigrp`)
- End-to-end loopback reachability testing using sourced pings
- ECMP observation and variance configuration for unequal-cost load balancing
- Understanding of DUAL feasibility condition and feasible successor selection

---

*Documented by Salim Aden*
