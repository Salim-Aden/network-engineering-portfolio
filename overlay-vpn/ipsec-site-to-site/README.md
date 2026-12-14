
# IPsec over GRE Lab

## Lab Overview

- Built a GRE tunnel between R1 and R3 through R2 (same topology as GRE Lab)
- Secured the existing GRE tunnel with IPsec using IKEv1 (ISAKMP) and IPsec transform-set
- Configured IKE Phase 1 (ISAKMP policy) for control plane security — encryption AES 256, hash SHA256, pre-shared key authentication, DH group 16
- Configured IKE Phase 2 (IPsec transform-set) for data plane encryption — esp-aes 256 esp-sha256-hmac
- Applied IPsec profile to Tunnel0 using `tunnel protection ipsec profile`
- Verified IPsec SAs using `show crypto isakmp sa` and `show crypto ipsec sa`
- Confirmed end-to-end connectivity still works (now encrypted)

---

## Topology

![topology](topology.png)

---

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask | Role |
|--------|-----------|------------|-------------|------|
| R1 | Ethernet0/0 | 10.0.12.1 | 255.255.255.252 | WAN toward Provider |
| R1 | Tunnel0 | 10.0.0.1 | 255.255.255.252 | GRE tunnel endpoint |
| R1 | Loopback0 | 2.2.2.2 | 255.255.255.255 | Simulated LAN/host |
| R2 | Ethernet0/0 | 10.0.12.2 | 255.255.255.252 | WAN toward R1 |
| R2 | Ethernet0/1 | 10.0.23.1 | 255.255.255.252 | WAN toward R3 |
| R3 | Ethernet0/0 | 10.0.23.2 | 255.255.255.252 | WAN toward Provider |
| R3 | Tunnel0 | 10.0.0.2 | 255.255.255.252 | GRE tunnel endpoint |
| R3 | Loopback0 | 1.1.1.1 | 255.255.255.255 | Simulated LAN/host |

---

## Objectives

- Secure an existing GRE tunnel with IPsec encryption
- Configure IKE Phase 1 (ISAKMP policy) for control plane security
- Configure IKE Phase 2 (IPsec transform-set) for data plane encryption
- Apply IPsec profile to tunnel interface
- Verify IPsec Security Associations (SAs) are established
- Confirm end-to-end connectivity remains functional (now encrypted)

---

## IPsec Configuration

### R1 IPsec Config

![crypto-config-r1](crypto-config-r1.png)

**IKE Phase 1 (ISAKMP):**
```
crypto isakmp policy 10
 encryption aes 256
 hash sha256
 authentication pre-share
 group 16
 lifetime 86400
```

```
crypto isakmp key LABKEY address 10.0.23.2
```

**IKE Phase 2 (IPsec):**
```
crypto ipsec transform-set TSET esp-aes 256 esp-sha256-hmac
 mode tunnel
```

```
crypto ipsec profile IPSEC-PROFILE
 set transform-set TSET
```

**Apply to Tunnel0:**
```
interface Tunnel0
 tunnel protection ipsec profile IPSEC-PROFILE
```

### R3 IPsec Config

![crypto-config-r3](crypto-config-r3.png)

**IKE Phase 1 (ISAKMP):**
```
crypto isakmp policy 10
 encryption aes 256
 hash sha256
 authentication pre-share
 group 16
 lifetime 86400
```

```
crypto isakmp key LABKEY address 10.0.12.1
```

**IKE Phase 2 (IPsec):**
```
crypto ipsec transform-set TSET esp-aes 256 esp-sha256-hmac
 mode tunnel
```

```
crypto ipsec profile IPSEC-PROFILE
 set transform-set TSET
```

**Apply to Tunnel0:**
```
interface Tunnel0
 tunnel protection ipsec profile IPSEC-PROFILE
```

---

## Verification

### Before IPsec — Tunnel Already Up

![tunnel-before-ipsec](tunnel-before-ipsec.txt)

```
Tunnel0 is up, line protocol is up
  Internet address is 10.0.0.1/30
  Tunnel source 10.0.12.1, destination 10.0.23.2
```

### Before IPsec — Loopback Reachable (No Encryption)

![ping-before ip sec-r1-to-r3-loopback](ping-before ip sec-r1-to-r3-loopback.png)

| Test | Source | Destination | Result |
|------|--------|-------------|--------|
| Loopback over GRE | R1 | 1.1.1.1 (R3 Lo0) | ✅ 5/5 — 100% |

### IKE Phase 1 (ISAKMP SA)

![crypto-isakmp-sa](crypto-isakmp-sa.png)

```
R3# show crypto isakmp sa
IPv4 Crypto ISAKMP SA
dst           src           state         conn-id   status
10.0.12.1     10.0.23.2     QM_IDLE       1001      ACTIVE
```

**State `QM_IDLE`** indicates IKE Phase 1 is complete and ready for Phase 2.

### IKE Phase 2 (IPsec SA)

![crypto-ipsec-sa](crypto-ipsec-sa.txt)

```
R3# show crypto ipsec sa

interface: Tunnel0
    local ident (addr/mask/prot/port): (10.0.23.2/255.255.255.255/47/0)
    remote ident (addr/mask/prot/port): (10.0.12.1/255.255.255.255/47/0)
    current_peer 10.0.12.1 port 500
```

**Protocol 47** confirms GRE traffic is being encrypted by IPsec.

### After IPsec — Connectivity Still Works (Now Encrypted)

![ping-after-ipsec-r3-to-r1](ping-after-ipsec-r3-to-r1.png)

| Test | Source | Destination | Result |
|------|--------|-------------|--------|
| Physical ping (unencrypted) | R3 | 10.0.12.1 | ✅ 5/5 — 100% |

| Test | Source | Destination | Result |
|------|--------|-------------|--------|
| Loopback over IPsec-GRE | R1 | 1.1.1.1 (R3 Lo0) | ✅ 5/5 — 100% |

---

## IPsec Protocol Numbers

| Protocol | Number | Purpose |
|----------|--------|---------|
| AH (Authentication Header) | 51 | Integrity only (not used in this lab) |
| ESP (Encapsulation Security Payload) | 50 | Encryption + integrity (used in this lab) |
| GRE | 47 | Encapsulation (carried inside IPsec) |

---

## IKEv1 Phases Summary

| Phase | Purpose | Key Exchange | Result |
|-------|---------|--------------|--------|
| Phase 1 (Main Mode) | Authenticate peers, establish secure control channel | Diffie-Hellman, PSK | ISAKMP SA (QM_IDLE) |
| Phase 2 (Quick Mode) | Negotiate IPsec SA for data traffic | Transform-set | IPsec SA |

---

## Troubleshooting Notes

- **`show crypto isakmp sa` shows `MM_WAIT_MSG` or nothing** — IKE Phase 1 failed. Check pre-shared keys match and ISAKMP policies are compatible
- **`show crypto ipsec sa` shows no SAs** — IKE Phase 2 failed. Verify transform-set matches on both ends and crypto profile is applied to tunnel
- **Tunnel still works but no IPsec SAs** — IPsec profile not applied or applied incorrectly. Check `show run interface tunnel0` for `tunnel protection ipsec profile`
- **Ping fails after IPsec** — check ACLs or firewalls blocking ESP (protocol 50) or ISAKMP (UDP 500)
- **Protocol 47 appears in IPsec SA** — this is correct. GRE (protocol 47) is the traffic being protected by IPsec

---

## Lessons Learned

- **IPsec does not replace GRE — it protects GRE** — GRE provides the tunnel encapsulation; IPsec adds encryption and integrity
- **IKE Phase 1 establishes the control plane** — ISAKMP SA must be in `QM_IDLE` state before Phase 2 can proceed
- **IKE Phase 2 establishes the data plane** — IPsec SA is where actual user traffic is encrypted
- **`tunnel protection ipsec profile` is the critical command** — without this, IPsec is not applied to the tunnel
- **Pre-shared keys must match exactly** — even a single character difference breaks IKE Phase 1
- **ESP (protocol 50) and ISAKMP (UDP 500) must be allowed** — firewalls between peers need to permit these for IPsec to establish

---

## Skills Demonstrated

- IKE Phase 1 (ISAKMP) policy configuration — encryption, hash, authentication, DH group
- IKE Phase 2 (IPsec) transform-set configuration — esp-aes 256 esp-sha256-hmac
- IPsec profile creation and application to tunnel interface
- IPsec SA verification using `show crypto isakmp sa` and `show crypto ipsec sa`
- Understanding of GRE protocol 47 inside IPsec SAs
- End-to-end connectivity verification across encrypted tunnel

---

*Documented by Salim Aden*
