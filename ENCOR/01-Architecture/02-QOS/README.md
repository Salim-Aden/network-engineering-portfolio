# QoS — MQC, LLQ, CBWFQ, WRED, and Policing

> **CCNA/ENCOR Lab | Quality of Service | DiffServ | MQC**

---

## Lab Overview

- Built a two-router topology (R1 ↔ R2) on `10.0.12.0/30`. R1 applies QoS outbound; R2 applies inbound policing.
- Configured four DSCP-based class-maps on R1 — VOICE (EF), VIDEO (AF41–43), DATA (AF21–23), BULK (AF11–13).
- Built policy-map QOS-OUT: VOICE gets LLQ at 128 kbps, VIDEO CBWFQ 256 kbps + WRED, DATA CBWFQ 128 kbps + WRED, BULK 64 kbps, class-default 64 kbps + shape 800 kbps.
- Configured POLICER-IN on R2: CIR 1 Mbps, Bc 1500 bytes — conform transmit, exceed drop.
- Verified with DSCP-marked pings (100% success) and extended size-1500 pings (0% — policer working).

---

## Topology

![topology](topology.png)


---

## Class-Maps — R1

![class-maps](class-maps.png)

| Class | DSCP Match         |
|-------|--------------------|
| VOICE | EF (46)            |
| VIDEO | AF41/AF42/AF43     |
| DATA  | AF21/AF22/AF23     |
| BULK  | AF11/AF12/AF13     |

---

## Policy-Map QOS-OUT — R1

| Class         | Mechanism | Bandwidth | Extra              |
|---------------|-----------|-----------|--------------------|
| VOICE         | LLQ       | 128 kbps  | Strict priority    |
| VIDEO         | CBWFQ     | 256 kbps  | DSCP-based WRED    |
| DATA          | CBWFQ     | 128 kbps  | DSCP-based WRED    |
| BULK          | CBWFQ     | 64 kbps   | —                  |
| class-default | CBWFQ     | 64 kbps   | Shape avg 800 kbps |

```
policy-map QOS-OUT
 class VOICE
  priority 128
 class VIDEO
  bandwidth 256
  random-detect dscp-based
  random-detect dscp 34 26 36 4
  random-detect dscp 36 28 38 3
 class DATA
  bandwidth 128
  random-detect dscp-based
  random-detect dscp 18 24 40 2
  random-detect dscp 20 22 38 3
  random-detect dscp 22 20 36 4
 class BULK
  bandwidth 64
 class class-default
  bandwidth 64
  shape average 800000
```

---

## WRED Thresholds

| Class | DSCP      | Min | Max | Mark Prob |
|-------|-----------|-----|-----|-----------|
| VIDEO | AF41 (34) | 26  | 36  | 1/4       |
| VIDEO | AF42 (36) | 28  | 38  | 1/3       |
| DATA  | AF21 (18) | 24  | 40  | 1/2       |
| DATA  | AF22 (20) | 22  | 38  | 1/3       |
| DATA  | AF23 (22) | 20  | 36  | 1/4       |

---

## Policing — R2

![policer-config](policer-config.png)

```
policy-map POLICER-IN
 class class-default
  police cir 64000 bc 1500
   conform-action transmit
   exceed-action drop

interface Ethernet0/0
 service-policy input POLICER-IN
```

---

## Verification

**DSCP-marked pings — all 100% success (small packets within Bc)**

![Traffic-test-pings](Traffic-test-pings.png)

| Command                  | DSCP      | Result       |
|--------------------------|-----------|--------------|
| ping 10.0.12.2 tos 184   | EF (46)   | ✅ 5/5       |
| ping 10.0.12.2 tos 136   | AF41 (34) | ✅ 5/5       |
| ping 10.0.12.2 tos 72    | AF21 (18) | ✅ 5/5       |
| ping 10.0.12.2 tos 40    | AF11 (10) | ✅ 5/5       |

**Extended ping size 1500 — policer drop confirmed**

![congestion-output](congestion-output.png)

```
R1# ping 10.0.12.2 repeat 50 size 1500
Success rate is 0 percent (0/50)
```

---

## Troubleshooting

- **Voice starving other queues** — `priority` value was too high relative to total bandwidth. Reduced to ≤ 33% of interface rate.
- **AF41 dropping before AF43** — WRED min-thresholds were inverted. Fixed so higher-priority sub-classes (AF41) have higher min-thresholds and drop last.

---

## Skills Demonstrated

- MQC class-map and policy-map configuration (class-maps, bandwidth, priority, shaping)
- LLQ for strict-priority voice forwarding
- CBWFQ for guaranteed bandwidth per traffic class
- DSCP-based WRED with per-subclass drop thresholds
- Single-rate two-color policing (CIR + Bc, conform/exceed actions)
- End-to-end QoS verification using marked pings and `show policy-map interface`

---

*Documented by Salim Aden*
