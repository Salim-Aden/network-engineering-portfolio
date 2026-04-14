
# Architecture

In this domain i covered core architecture topics including first hop redundancy with intelligent failover using HSRP, and traffic prioritization using QoS with MQC and DiffServ. All labs were built and tested hands-on in **Cisco Modeling Labs (CML)**.

---

## Objectives

**LAB 01- HSRP with IP SLA Object Tracking**
- Configure HSRP with a shared virtual gateway IP and set Active/Standby roles using priority
- Enable preemption so the higher-priority router automatically reclaims Active after recovery
- Use IP SLA to monitor real upstream reachability rather than just interface link state
- Link object tracking to HSRP priority decrement to trigger intelligent automated failover
- Simulate and verify a full failover and recovery cycle end-to-end

**LAB 02- QoS — MQC, LLQ, CBWFQ, WRED, and Policing**
- Classify traffic into DSCP-based forwarding classes using MQC class-maps
- Apply LLQ to guarantee strict-priority, low-latency forwarding for voice traffic
- Apply CBWFQ to guarantee minimum bandwidth for video, data, and bulk classes
- Configure DSCP-based WRED for differentiated drop behavior within AF classes
- Apply traffic shaping on class-default to smooth egress bursts
- Configure inbound policing to enforce a hard rate limit and validate drop behavior

---

## What I Learned

- **HSRP failover is only as good as the priority math.** The decrement must push the Active router's priority below the Standby's — if the numbers don't work out, failover never triggers regardless of the config
- **IP SLA makes redundancy intelligent.** Without it, HSRP only reacts to physical interface failures. IP SLA tracks actual upstream reachability, which is what matters in a real outage
- **Preempt must always be explicitly configured** — without it, the original Active never reclaims its role even after full recovery
- **LLQ is strict and must be sized carefully.** If priority bandwidth is too high, voice preempts all other queues during bursts and starves real-time and bulk traffic alike
- **WRED drop-precedence only works if thresholds are configured correctly.** Higher-priority AF sub-classes must have higher min-thresholds so they drop last — inverting this breaks the entire DiffServ model
- **Policing and shaping solve different problems.** Policing drops excess immediately — no delay, but lossy. Shaping buffers and smooths — adds latency, but lossless. The right choice depends on whether the network can absorb loss or delay

---

## Skills Demonstrated

- HSRP group configuration — virtual IP, Active/Standby priority, preemption
- IP SLA ICMP echo probing with source interface binding
- Object tracking tied to IP SLA reachability with HSRP priority decrement
- MQC class-map and policy-map design using DSCP-based classification
- LLQ strict-priority queuing for real-time traffic
- CBWFQ guaranteed minimum bandwidth per traffic class
- DSCP-based WRED with per-subclass drop thresholds
- Traffic shaping and single-rate two-color policing
- End-to-end QoS and redundancy verification methodology

---

*Documented by Salim Aden*
