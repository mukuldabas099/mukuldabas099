<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=Mukul%20Dabas&fontSize=58&fontColor=ffffff&animation=fadeIn&fontAlignY=40&desc=Edge-IoT%20%C2%B7%20Distributed%20Systems%20%C2%B7%20Embedded%20ML&descAlignY=60&descSize=19" alt="Mukul Dabas"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3200&pause=1000&color=00E5FF&center=true&vCenter=true&width=720&lines=Resource-aware+coordination+for+edge+meshes;Firmware+to+backend+to+ML+inference;IEEE-published+in+smart+agriculture+IoT" alt="typing"/>

</div>

---

## About

I'm an engineer working across the full edge-IoT stack: **firmware** on ESP32, **messaging and APIs** over MQTT and FastAPI, **time-series storage**, and **on-device or service-side ML inference** with ONNX. My research focuses on making decentralized device meshes last longer and communicate less, without giving up correctness.

**School of Computer Science Engineering and Technology, Bennett University**

| | |
|---|---|
| **Research focus** | Energy-aware coordination in decentralized edge-IoT meshes |
| **Published** | IEEE TEMSMET 2026, IoT-based soil monitoring and crop advisory |
| **Core stack** | C++, Java, Python, ESP-IDF, MQTT, FastAPI, TimescaleDB, Docker |
| **Interests** | Distributed protocols, embedded systems, network simulation, time-series data |

---

## Research

### [RA-CoMesh: Resource-Aware Performance Optimization for Decentralized Edge-IoT Meshes](https://github.com/mukuldabas099/Resource-Aware-CoMesh)

`May – Sep 2026` &nbsp; `Java` &nbsp; `Maven` &nbsp; `Simulation`

Extends the CoMesh simulator (Karanika et al., *IEEE TNSM 2026*) so that coordination accounts for battery, CPU load, task priority and planned sleep, while preserving CoMesh's zero-message coordination, quorum safety, liveness and locality.

**Five extensions**

| # | Extension | Mechanism |
|:-:|---|---|
| 1 | Resource-aware leader election | Eligible = `battery > 30%` and `CPU < 70%`, lowest hash wins, hash-only fallback keeps liveness |
| 2 | Energy-aware coterie membership | At least one stable device per coterie, with neighbor-bucket search and an infeasibility flag |
| 3 | Smart predicate push-down | Predicates evaluated at device coteries, `FALSE` suppressed, only relevant fields forwarded |
| 4 | Priority-aware lock scheduling | HIGH > NORMAL > LOW with anti-starvation aging, bounded waiting, `O(log K)` per operation |
| 5 | Sleep-aware membership | Announced sleep windows mark devices `SLEEPING` instead of `FAILED` |

**Results against baseline CoMesh (simulation)**

| Extension | Result |
|---|---|
| Leader election | Re-elections **-18.1%**, fairness (Gini) **+23.8%** at S=100. Critically low-battery leaders **35.7% to 0.0%** at S=150 |
| Coterie membership | **100%** of hazardous all-low-energy formations eliminated (168/168 at S=100, 4,608/4,608 at S=150) |
| Predicate push-down | **~99.2%** fewer messages, hop-messages and bytes at S=100 and S=500, no added detection latency |
| Lock scheduling | Proven deadlock-free with bounded waiting |
| Sleep-aware membership | 8/8 announced sleeps recognized, 8/8 genuine failures handled in a 9-node run |

<details>
<summary><b>Limitations and a finding in the baseline</b></summary>

- Simulation only. Hardware validation is future work.
- At S=150, T=30 the eligibility filter concentrates leadership, raising re-elections by 20.0% versus baseline, though critical-battery protection held.
- Extensions 4 and 5 were validated at small scale and by formal argument. Large-scale evaluation is planned.
- The CoMesh paper specifies `K = 2f + 1`, but its reference code enforces `K ≥ 4f + 1`. Quorum reachability under `f` failures forces the stricter bound, so all experiments use `K ≥ 4f + 1`.

</details>

---

## Publication

**FarmCare: An IoT-Enabled Smart Agriculture System for Real-Time Soil Health Monitoring and AI-Driven Crop Advisory**

Sakshi, Abhinav Singh, Ketenshu Chaudhary, Mukul Dabas
*2026 IEEE 5th International Conference on Technology, Engineering, Management for Societal Impact using Marketing, Entrepreneurship and Talent (TEMSMET)*

</div>
