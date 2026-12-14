# Flexible NetFlow Lab


## Lab Overview

- Configured Flexible NetFlow on R2 in **Cisco Modeling Labs (CML)** to capture and export traffic flow data from a monitored interface
- Built a Flow Record defining IPv4 match and collect fields, a Flow Exporter targeting a simulated collector, and a Flow Monitor binding them together
- Applied the monitor to R2's Ethernet0/0 in the output direction and verified all components using `show flow` commands

---

## Topology

![Lab Topology](topology.png)

```
R1 (10.0.12.1) --- R2 (10.0.12.2 / 192.168.1.1) --- PC Collector (192.168.1.100)
                        ↑
                   FLOW-MONITOR applied
                   outbound on Et0/0
```

---

## IP Addressing

| Device | Interface | IP Address | Role |
|--------|-----------|------------|------|
| R1 | Ethernet0/0 | 10.0.12.1/30 | Traffic source |
| R2 | Ethernet0/0 | 10.0.12.2/30 | Monitored interface |
| R2 | Ethernet0/1 | 192.168.1.1/24 | Collector-facing interface |
| PC | Ethernet0 | 192.168.1.100/24 | NetFlow collector |

---

## NetFlow Configuration Summary

### Build Order

```
Flow Record → Flow Exporter → Flow Monitor → Apply to Interface
```

### Flow Record — FLOW-RECORD

Defines what fields are captured per flow.

| Field Type | Fields |
|------------|--------|
| Match | IPv4 source/destination address, source/destination port, protocol, input interface |
| Collect | Output interface, IPv4 next-hop, forwarding status |

![Flow Record](Flow-record.png)

### Flow Exporter — FLOW-EXPORTER

Defines where flow data is sent.

| Parameter | Value |
|-----------|-------|
| Destination | 192.168.1.100 |
| Port | 9996 (UDP) |
| Source | 192.168.1.1 (R2 Et0/1) |
| Transport | UDP |

![Flow Exporter](flow-exporter.png)

### Flow Monitor — FLOW-MONITOR

Binds the record and exporter into a single monitor instance.

![Flow Monitor](FLOW-MONITOR.png)

### Interface Application

Monitor applied to R2 Ethernet0/0 in the **output** direction — captures all traffic leaving toward R1.

![Flow Monitor Session](flow-monitor-session.png)

---

## Verification

**R2 — Interface Summary**

![IP Brief R2](ip-breif-r2.png)

**Flow Cache**

![Flow Cache](flow-cache.png)

Cache shows empty — no traffic was generated through the monitored interface after the monitor was applied. Flows only appear in the cache once matching traffic traverses the interface in the configured direction.

**Flow Exporter Statistics**

![Flow Exporter Stats](flow-exporter-stats.png)

Export statistics confirm the exporter is active and configured correctly. Packets exported will increment once flows are generated.

---

## Troubleshooting Notes

- **Cache empty after applying monitor** — traffic must traverse the interface in the exact direction the monitor is applied (input or output). If the monitor is outbound, only egress traffic generates flows
- **No exports received at collector** — verify the collector IP is reachable from R2's source interface (`192.168.1.1`) and that UDP port 9996 is not blocked
- **Wrong direction** — applying the monitor `input` vs `output` changes which traffic is captured. Output captures traffic leaving R2 toward R1; input captures traffic arriving from R1

---

## Skills Demonstrated

- Flexible NetFlow flow record configuration — match and collect field definition
- Flow exporter configuration — destination IP, UDP port, source interface
- Flow monitor configuration — binding record and exporter
- Applying a flow monitor to an interface in a specified direction
- NetFlow cache and exporter statistics verification

---

*Documented by Salim Aden*
