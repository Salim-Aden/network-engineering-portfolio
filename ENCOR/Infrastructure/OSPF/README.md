# OSPF Multi-Area Corporate Lab


---

## Lab Overview

- Built a corporate OSPF topology with 7 routers, 3 switches, and 3 PCs in **Cisco Packet Tracer**
- Configured OSPFv2 across all routers — Area 0 backbone at HQ, Area 10 (Stub), Area 20 (Totally Stubby), Area 30 (NSSA) at branches
- Verified full adjacency formation, routing table convergence, area-specific LSA filtering, external route redistribution via inter-area summarization

---

## Topology

![Lab Topology](topology.png)

---

## OSPF Area Design

| Area | Type | Routers | Key Behaviour |
|------|------|---------|---------------|
| 0 | Backbone | R-HQ-CORE, R1-HQ, R2-HQ, R3-HQ | Full LSA flooding |
| 10 | Stub | R1-HQ (ABR), R4-BR1 | Blocks Type 5 — ABR injects default route |
| 20 | Totally Stubby | R2-HQ (ABR), R5-BR2 | Blocks Type 3, 4, 5 — only default route |

---

## IP Addressing

| Device | Area | Loopback | Key Links |
|--------|------|----------|-----------|
| R-HQ-CORE | 0 | 100.100.100.1/32 | 10.0.1.1, 10.0.2.1, 10.0.3.1 |
| R1-HQ | 0 | 1.1.1.1/32 | 10.0.1.2, 10.0.14.1 |
| R2-HQ | 0 | 2.2.2.2/32 | 10.0.2.2, 10.0.25.1 |
| R3-HQ | 0 | 3.3.3.3/32 | 10.0.3.2, 10.0.36.1 |
| R4-BR1 | 10 | 4.4.4.4/32 | 10.0.14.2, 10.10.0.1/24 |
| R5-BR2 | 20 | 5.5.5.5/32 | 10.0.25.2, 20.20.0.1/24 |
| R6-BR3 | 30 | 6.6.6.6/32 | 10.0.36.2, 30.30.0.1/24 |

---

## Verification

**Baseline — Before OSPF**

![Ping Before OSPF](ping-before-ospf.png)

**R-HQ-CORE Interfaces**

![IP Brief R-HQ-CORE](ip-brief_r-hq-core.png)

**OSPF Neighbours — R-HQ-CORE**

![OSPF Neighbours Core](ospf-neighbours-core.png)

| Neighbour | State | Interface |
|-----------|-------|-----------|
| 1.1.1.1 (R1-HQ) | FULL/BDR | GigEth0/0 |
| 2.2.2.2 (R2-HQ) | FULL/BDR | GigEth0/1 |
| 3.3.3.3 (R3-HQ) | FULL/BDR | GigEth0/2 |

**Routing Table — R-HQ-CORE**

![Routing Table Core](routing-table-core.png)

**Before Stub Configuration — Area 10**

![Routes Before Stub](routes-before-stub.png)

**Totally Stubby — Area 20**

![Total Stub Routes](total-stub-routes.png)

**Route Summarization — 10.10.0.0/16 via Null0**

![Routes After Summary](routes-after-summary.png)

---

## Area Behaviour Comparison

| Feature | Stub | Totally Stubby 
|---------|------|---------------|
| Blocks Type 5 (External) | ✅ | ✅ |
| Blocks Type 3 (Inter-area) | ❌ | ✅ | 
| Default route from ABR | ✅ | ✅ |
| External redistribution inside area | ❌ | ❌ |

---

## Skills Demonstrated

- Multi-area OSPFv2 design — backbone, stub, totally stubby, and NSSA configuration
- ABR configuration for area-specific LSA filtering and default route injection
- External route redistribution via NSSA (Type 7 → Type 5 at ABR)
- Inter-area route summarization with Null0 loop prevention
- OSPF adjacency and routing table verification across all areas

---

*Documented by Salim Aden*
