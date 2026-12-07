# Pi Network Benchmarks

## Index
| ID | Experiment            | Prediction | Result  | Status       |
|----|-----------------------|-----------:|--------:|--------------|
| B  | Baseline ICMP RTT     | —          | 325 µs  | ✅ Done      |
| DF | Ethernet RTT (1 Gbit) | 500 µs     | —       | 🔒 Predicted |

## Setup
- Hosts: Pi 8 GB ↔ Pi 4 GB, direct Ethernet, ~2 m cable
- Link: 1 Gbit/s (verified with `ethtool eth0`)
- OS / kernel: `uname -r` →

---

## DF — Ethernet RTT

**Predicted:** 2026-12-07 22:00 · **Measured:** — · **Status:** 🔒 Predicted

### Question
What is the RTT of a 16-byte ping over 1 Gbit/s Ethernet, and how much of it is physical vs processing?

### Parameters
| Parameter     | Value            | Source       |
|---------------|------------------|--------------|
| Payload       | 16 B             | Set          |
| On-wire size  | 72 B / direction | Calculated   |
| Signal speed  | 0.67c            | ⚠️ Assumed   |

### Theory
| Component       | Round-trip   |
|-----------------|-------------:|
| Transmission    | 1.152 µs     |
| Propagation     | ~0.020 µs    |
| **Lower bound** | **1.172 µs** |

Excludes interframe gaps, hardware processing, software processing and queueing.

### Prediction
**500 µs.** Based on Section B's 325 µs average, so not a blind prediction. I expect hardware and software processing to account for almost all of the RTT.

### Method
```bash
ping -c 1000 -s 16 <host-b-ip>
```

### Results
| Min | Avg | Max | mdev |
|----:|----:|----:|-----:|
|     |     |     |      |

### Analysis
- Prediction vs actual: 500 µs vs ___ µs
- Lower bound as % of RTT: ___ %

### Conclusion
-

---