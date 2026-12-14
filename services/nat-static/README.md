# NAT — Static NAT and PAT Lab

---

## Lab Overview

- Configured Static NAT and PAT on R1 to enable private LAN access to a simulated internet host (`8.8.8.8`) in **Cisco Modeling Labs (CML)**
- Static NAT maps PC1 (`192.168.1.10`) to a fixed public IP (`203.0.113.10`)
- PAT translates the entire `192.168.1.0/24` subnet through R1's outside interface
- Verified translation table entries and confirmed end-to-end reachability post-NAT

---

## Topology

![Lab Topology](topology.png)

---

## IP Addressing

| Device | Interface | IP Address | Role |
|--------|-----------|------------|------|
| PC1 | eth0 | 192.168.1.10/24 | LAN host |
| R1 | Ethernet0/0 | 192.168.1.1/24 | NAT inside |
| R1 | Ethernet0/1 | 203.0.113.1/30 | NAT outside |
| R2 | Ethernet0/0 | 203.0.113.2/30 | ISP uplink |
| R2 | Loopback0 | 8.8.8.8/32 | Simulated internet |

---

## NAT Configuration

| Type | Inside Local | Inside Global |
|------|-------------|---------------|
| Static NAT | 192.168.1.10 | 203.0.113.10 |
| PAT | 192.168.1.0/24 | 203.0.113.1 (Et0/1) |

| Interface | NAT Role |
|-----------|----------|
| Ethernet0/0 | `ip nat inside` |
| Ethernet0/1 | `ip nat outside` |

---

## Verification

**R1 Interfaces**

![IP Brief R1](ip-brief-R1.png)

**Before NAT — Network Unreachable**

![Ping Before NAT](ping-before-nat.png)

**Static NAT Translation Table**

![Static NAT Translation](static_nat-translation.png)

`show ip nat translations` confirms Inside Global `203.0.113.10` → Inside Local `192.168.1.10`. PC1 reached `8.8.8.8` successfully after NAT was applied.

---

## Skills Demonstrated

- Static NAT and PAT (NAT Overload) configuration
- NAT inside/outside interface designation
- NAT translation table verification using `show ip nat translations`
- End-to-end connectivity testing through a NAT gateway

---

*Documented by Salim Aden*
