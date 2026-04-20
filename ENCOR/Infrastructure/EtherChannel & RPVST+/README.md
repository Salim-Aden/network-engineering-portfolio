# EtherChannel + Rapid PVST+ Lab


---

## Lab Overview

- Built a triangle topology with three switches (SW1, SW2, SW3) in **Cisco Modeling Labs (CML)**
- Configured LACP EtherChannel between SW2 and SW3 using two physical links (Et0/1 and Et0/2) bundled into Port-channel1
- Enabled Rapid PVST+ on all switches and set SW1 as root bridge (priority 0)
- Verified that STP treats the EtherChannel as a single logical link — one port role, one cost, one BPDU path
- Tested EtherChannel member failure — shut one physical link, confirmed Port-channel1 stayed up and traffic continued uninterrupted
- Tested RSTP convergence — shut the Root Port on a non-root switch, confirmed the Alternate Port transitioned to Forwarding in approximately 6 seconds

---

## Topology

![topology](topology.png)


---

## Objectives

- Configure LACP EtherChannel between two switches and verify bundle formation
- Enable Rapid PVST+ and manipulate root bridge election using priority
- Verify STP treats EtherChannel as a single logical link with combined bandwidth
- Test and observe EtherChannel resilience when a member link fails
- Test and measure RSTP convergence time when a Root Port fails and an Alternate Port takes over

---

## Rapid PVST+ Configuration

![RSTP-mode](RSTP-mode.png)

Rapid PVST+ was enabled on all switches using `spanning-tree mode rapid-pvst`. SW1 was set as root bridge with `spanning-tree vlan 1 priority 0`, giving it an effective Bridge ID priority of 1 (0 + sys-id-ext 1).

![root-bridge](root-bridge.png)

| Switch | Priority | Role |
|--------|----------|------|
| SW1 | 1 (priority 0 + sys-id-ext) | ✅ Root Bridge |
| SW2 | 32769 | Non-root |
| SW3 | 32769 | Non-root |

---

## EtherChannel — LACP Configuration

![no_etherchannel](no_etherchannel.png)

Before EtherChannel was configured, SW2 and SW3 had two separate physical links. STP blocked one of them as a redundant path, leaving only one active link between the two switches — wasting half the available bandwidth.

![sw2-lacp-config](sw2-lacp-config.png)

LACP was configured on SW2 and SW3 with SW2 set to `active` and SW3 set to `passive`. LACP active initiates negotiation; passive responds but does not initiate — at least one side must be active for the bundle to form.

```
! SW2 — LACP Active
interface range Ethernet0/1 - 2
 channel-group 1 mode active

! SW3 — LACP Passive
interface range Ethernet0/1 - 2
 channel-group 1 mode passive
```

---

## EtherChannel Verification

![etherchannel-up](etherchannel-up.png)

Port-channel1 formed successfully. The bundle shows **BW 20000 Kbit/sec** — double the bandwidth of a single 10 Mbps link — confirming both member links are active and contributing.

```
Port-channel1 is up, line protocol is up (connected)
  BW 20000 Kbit/sec
  Members in this channel: Et0/1 Et0/2
```

| Parameter | Value |
|-----------|-------|
| Interface | Port-channel1 |
| Status | Up / Up |
| Bandwidth | 20,000 kbps (2 × 10 Mbps) |
| Members | Et0/1, Et0/2 |
| Protocol | LACP |

> STP sees Port-channel1 as a **single logical interface** — it assigns one port role, one path cost, and exchanges BPDUs on the bundle rather than on each physical member. This means EtherChannel does not consume extra STP topology resources regardless of how many physical links are bundled.

---

## Failover Test 1 — EtherChannel Member Failure

![(etherchannel-after-link-failure](etherchannel-after-link-failure.png)

One physical member (Et0/1) was shut down to simulate a link failure. Port-channel1 remained up, traffic continued without interruption, and STP required no topology recalculation — because from STP's perspective, the logical link never went down.

![etherchannel-after-restore](etherchannel-after-restore.png)

When Et0/1 was restored, LACP automatically renegotiated and re-added it to the bundle. Bandwidth returned to 20,000 kbps with no manual intervention required.

| Event | Port-channel1 State | Traffic Impact |
|-------|---------------------|----------------|
| Et0/1 shut (1 of 2 links) | ✅ Still up | None — remaining link carries traffic |
| Et0/1 restored | ✅ Up (full bundle) | None — LACP re-adds link automatically |

---


## STP + EtherChannel Interaction

| Feature | Without EtherChannel | With EtherChannel |
|---------|---------------------|-------------------|
| Links between SW2–SW3 | 2 physical links (1 blocked by STP) | 1 logical Port-channel (both links active) |
| Available bandwidth | 10 Mbps (one link blocked) | 20 Mbps (both links bundled) |
| STP port role | Two separate ports — one Root, one Alternate/BLK | One Port-channel — single Root port |
| STP topology change on member failure | Would trigger TCN and reconvergence | No STP event — bundle stays up |
| Load balancing | None (one link blocked) | LACP distributes across members |

---



## Skills Demonstrated

- LACP EtherChannel configuration — channel-group active/passive, bundle verification
- Rapid PVST+ configuration — spanning-tree mode, root bridge priority manipulation
- STP port role verification across a triangle topology with a logical EtherChannel link
- EtherChannel resilience testing — member link failure and automatic LACP re-negotiation
- RSTP convergence testing — Root Port failure and Alternate Port promotion timing
- Understanding of how EtherChannel and STP interact to eliminate blocked links and reduce convergence events

---

*Documented by Salim Aden*
