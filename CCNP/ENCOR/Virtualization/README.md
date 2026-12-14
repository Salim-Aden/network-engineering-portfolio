# Virtualization

## Overview

This domain i have covered network virtualization technologies including VRF-lite, GRE tunnels, IPsec, LISP, and VXLAN. All hands-on labs were completed in Cisco Modeling Labs (CML) with full documentation

**Labs:**
|VRF-Lab|
|GRE-Lab|
|IPsec-GRE-Lab|

---

## What I Did and Learned

**VRF-lite(lab 01)**
- Built topology with R1, R2, R3
- Created VRF_RED and VRF_BLUE on R2
- Assigned eth0 to VRF_RED, eth1 to VRF_BLUE
- When `vrf forwarding` applied, IP address is removed — must reapply
- Each VRF has its own routing table
- After VRF config, R1 cannot ping R3 — isolation works
- RD/RT not needed for VRF-lite (only for MPLS L3VPN)

**GRE Tunnel(lab 02)**
- Built GRE tunnel between R1 and R3 through R2
- R2 has no tunnel config — only forwards IP packets
- Configured Tunnel0 with source and destination IPs
- GRE adds 24 bytes overhead (20 IP + 4 GRE)
- Tunnel MTU = 1476 bytes (1500 - 24)
- Recursive routing: advertising tunnel destination into overlay causes tunnel to flap
- Need static route to reach remote physical subnet for tunnel to come up

**IPsec over GRE(lab 03)**
- Secured existing GRE tunnel with IPsec (IKEv1)
- IKE Phase 1 (ISAKMP): control plane — creates ISAKMP SA
- IKE Phase 2 (IPsec): data plane — creates IPsec SA
- ESP = protocol 50 (encryption + integrity)
- AH = protocol 51 (integrity only, no encryption)
- Tunnel mode more secure than transport mode
- Applied IPsec profile to Tunnel0 with `tunnel protection ipsec profile`
- Verified with `show crypto isakmp sa` (QM_IDLE) and `show crypto ipsec sa` (protocol 47)

**LISP (conceptual)**
- Separates EID (who) from RLOC (where)
- Map Server stores mappings
- Map Resolver answers queries
- SD-Access uses LISP for control plane only

**VXLAN (conceptual)**
- L2 over L3 tunneling
- UDP port 4789
- 24-bit VNI = 16 million segments (vs VLAN 4096)
- 50 byte overhead (needs underlay MTU 1550+)
- SD-Access uses VXLAN for data plane only

**Virtual Switching**
- Same vSwitch = direct communication
- Different vSwitches = traffic must leave host
- Pinning prevents loops (no STP)

---

## Skills Demonstrated

| Technology | Skills |
|------------|--------|
| VRF-lite | vrf definition, vrf forwarding, show ip route vrf | 
| GRE | tunnel source/destination, MTU 1476, recursive routing | 
| IPsec| isakmp policy, transform-set, tunnel protection ipsec profile, show crypto isakmp sa, show crypto ipsec sa | 
| LISP | EID vs RLOC, Map Server/Resolver |
| VXLAN | UDP 4789, 24-bit VNI, 16M segments |

---

*Documented by Salim Aden*
