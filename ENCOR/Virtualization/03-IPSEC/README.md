
# IPsec Site-to-Site VPN Lab

## Lab Overview

- Configured a **site-to-site IPsec VPN** between two edge routers (R1 and R2) in **Cisco Modeling Labs (CML)**
- Used **IKE Phase 1 (ISAKMP)** to establish a secure control channel between the routers
- Configured **IPsec Phase 2 transform sets** to encrypt data traffic between the two LAN networks
- Defined **interesting traffic** using an access control list
- Applied a **crypto map** to the WAN interfaces to activate the VPN tunnel
- Verified encrypted traffic using `show crypto isakmp sa` and `show crypto ipsec sa`

---

## Topology

![topology](topology.png)

---

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask | Description |
|--------|-----------|------------|-------------|-------------|
| R1 | Ethernet0/0 | 192.168.1.1 | 255.255.255.0 | LAN |
| R1 | Ethernet0/1 | 10.0.12.1 | 255.255.255.252 | WAN |
| R2 | Ethernet0/0 | 192.168.2.1 | 255.255.255.0 | LAN |
| R2 | Ethernet0/1 | 10.0.12.2 | 255.255.255.252 | WAN |

---

## Objectives

- Configure **IKE Phase 1 (ISAKMP)** between two routers
- Configure **IPsec Phase 2 transform sets**
- Define VPN traffic using **ACL-based interesting traffic**
- Apply a **crypto map** to enable IPsec
- Verify encrypted traffic across the tunnel

---

## IPsec Configuration

### R1 ISAKMP Policy

![R1-isakmp-policy](R1-isakmp-policy.png)

crypto isakmp policy 10
encryption aes
hash sha
authentication pre-share
group 2
lifetime 86400

### Pre-Shared Key Configuration

crypto isakmp key CISCO address 10.0.12.2

### Define Interesting Traffic

access-list 100 permit ip 192.168.1.0 0.0.0.255 192.168.2.0 0.0.0.255

### IPsec Transform Set

crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
mode tunnel

### Crypto Map Configuration

crypto map VPN-MAP 10 ipsec-isakmp
set peer 10.0.12.2
set transform-set VPN-SET
match address 100

### Apply Crypto Map to Interface

interface Ethernet0/1
crypto map VPN-MAP

---

### R2 Configuration

![R2-ipsec-config](R2-ipsec-config.png)

### ISAKMP Policy

crypto isakmp policy 10
encryption aes
hash sha
authentication pre-share
group 2
lifetime 86400

### Pre-Shared Key

crypto isakmp key CISCO address 10.0.12.1

### Define Interesting Traffic

access-list 100 permit ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255

### Transform Set

crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
mode tunnel

### Crypto Map

crypto map VPN-MAP 10 ipsec-isakmp
set peer 10.0.12.1
set transform-set VPN-SET
match address 100

### Apply to Interface

interface Ethernet0/1
crypto map VPN-MAP

---

## Verification

### IKE Phase 1 Status

![show-isakmp-sa](show-isakmp-sa.png)

R1# show crypto isakmp sa
dst             src             state          conn-id
10.0.12.2       10.0.12.1       QM_IDLE        1001

State **QM_IDLE** indicates that Phase 1 has successfully completed.

### IPsec Tunnel Status

![show-ipsec-sa](show-ipsec-sa.png)

R1# show crypto ipsec sa

This command displays packet encryption and decryption statistics.

---

## Connectivity Testing

### Generate Interesting Traffic

![vpn-ping-test](vpn-ping-test.png)

R1# ping 192.168.2.1

| Test | Source | Destination | Result |
|------|--------|-------------|--------|
| LAN to LAN | R1 | 192.168.2.1 | ✅ Success |
| LAN to LAN | R2 | 192.168.1.1 | ✅ Success |

Traffic between the two LAN networks is successfully encrypted through the IPsec tunnel.

---

## Show Crypto Commands

show crypto isakmp sa
show crypto ipsec sa

These commands confirm that the IPsec tunnel is established and actively encrypting traffic.

---

## Troubleshooting Notes

- **ISAKMP not forming** — verify matching Phase 1 parameters (encryption, hash, authentication, DH group)
- **Tunnel not encrypting traffic** — ensure the ACL defining interesting traffic is correct
- **Crypto map not applied** — verify the crypto map is applied to the WAN interface
- **No packets encrypted** — generate traffic using `ping` to trigger the tunnel

---

## Lessons Learned

- **IPsec provides encrypted communication between remote networks**
- **IKE Phase 1 builds the secure control channel**
- **IPsec Phase 2 protects actual data traffic**
- **Crypto maps tie together peers, transform sets, and ACLs**
- **VPN tunnels only activate when interesting traffic flows**

---

## Skills Demonstrated

- Site-to-site IPsec VPN configuration
- IKE Phase 1 negotiation
- IPsec transform set configuration
- Crypto map deployment
- VPN verification using show commands

---

*Documented by Salim Aden*
