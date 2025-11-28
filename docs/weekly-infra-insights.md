<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:000000,50:FF0033,100:FF1A4A&height=160&section=header&text=Weekly%20Infra%20Insights&fontSize=40&fontAlignY=50&fontColor=FFFFFF" />
</p>

<p align="center">
  <b><i style="color:#FF1A4A; text-shadow:0px 0px 10px #FF0033;">
    Real-world infrastructure observations for Polkadot & Kusama
  </i></b>
</p>

---

# 📊 Weekly Infra Insights  
### Real-world Polkadot/Kusama node behavior under real network load

This page collects practical, real-time infrastructure notes based on operating Polkadot/Kusama nodes in production.

Insights include:

- networking anomalies and routing behavior  
- disk I/O characteristics under replay or high TPS  
- peer churn patterns and gossip stability  
- CPU-bound import scenarios  
- provider-specific performance  
- real incidents observed across high-load validators and RPC nodes  

These insights help node operators and Decentralized Nominee (DN) candidates better understand:

- performance limits  
- replay and bootstrapping bottlenecks  
- hardware patterns (CPU / RAM / NVMe)  
- peer churn and connectivity degradation  
- syncing anomalies  
- risks that can lead to downtime or slashing  

---

# 🗂 Weekly Notes  
Each entry includes:

- **Incident Summary**  
- **Affected Components**  
- **Root Causes**  
- **Provider Notes**  
- **Mitigation / Recommendations**  
- **Relevant Commands / Metrics**

---

## 🗓 Week 01 — Peer Churn & Replay I/O Spikes  
**Summary:**  
Unusual peer churn around peak hours caused slower block propagation for nodes with low outbound bandwidth.

**Key Observations:**  
- Nodes with <300 Mbit/s experienced propagation delays  
- NVMe pressure increased during partial replay  
- Consumer-grade SSDs degraded by 40–60% under sustained writes  

**Mitigation:**  
- Increase max outbound peers  
- Prefer enterprise NVMe with high sustained write IOPS  
- Tune pruning for replay-heavy workloads  

---

## 🗓 Week 02 — Provider Latency Clusters  
**Summary:**  
Multiple operators observed increased RTT to bootnodes caused by routing changes.

**Key Observations:**  
- EU→US routes demonstrated instability  
- Kusama gossip traffic dropped first  
- Nodes with poor peer diversity lagged behind finality  

**Mitigation:**  
- Refresh peer lists weekly  
- Add region-diverse persistent peers  
- Monitor RTT via: `ping -c 20 <peer-ip>`  

---

## 🗓 Week 03 — CPU Saturation on Block Import  
**Summary:**  
Block import became CPU-bound on mid-range hardware during high network load.

**Key Observations:**  
- 8 vCPU systems reached 85–95% usage  
- Archive nodes showed 2–3× higher CPU load  
- Systems with 3200 MHz RAM experienced import stalls  

**Mitigation:**  
- Prefer CPUs with 4.2+ GHz single-core turbo  
- Avoid low-frequency cloud instances  
- Use pruned mode unless archive is required  

---

*(More weekly updates will be added as they occur.)*

---

# 📈 Core Metrics We Track

All weekly insights rely on continuous monitoring across different hardware, providers, and regions:

- **P2P:** peer churn, handshake latency, block propagation time  
- **Disk I/O:** NVMe latency, sustained write IOPS, QD behavior, 100–300 ms pauses  
- **CPU:** block import saturation, verification overhead, iowait pressure  
- **Network:** RTT, jitter, packet loss, IX-level anomalies  
- **Replay:** MB/s throughput, verification time, state-cache pressure  
- **Providers:** noisy-neighbor effects, ASN routing differences, IX proximity  

---

# 🎯 Why These Insights Matter

For validators and DN candidates, this data helps:

- prevent block-authoring delays  
- avoid finality stalls  
- catch NVMe degradation early  
- identify poor hosting providers  
- optimize CPU/IO balance  
- reduce the risk of offline time or penalties  
- ensure sustainable performance under real chain load  

---

# ⚠️ Common Issues Observed Weekly

- Misconfigured `min-peers` causing slow syncing  
- NVMe degradation during replay/import  
- Peer lists limited to a single region  
- Low-frequency CPU throttling during verification  
- High iowait during gossip bursts  
- Unstable routing on large cloud providers (EU↔US)  

---

# 🛠 Recommended Hardware Patterns

| Component | Recommendation |
|----------|----------------|
| **CPU** | 4+ GHz turbo, 8–16 cores |
| **RAM** | 32–64 GB (validator), 64–128 GB (archive) |
| **Disk** | NVMe Gen4, ≥700k write IOPS |
| **Network** | 1 Gbit/s symmetrical |
| **OS** | Ubuntu 22.04 LTS + tuned kernel |

---

# 🔧 Diagnostic Commands  
(Used for generating the weekly observations.)

```bash
# Measure peer count stability
curl -s localhost:9933 | jq '.result.peers | length'

# Check NVMe latency spikes
iostat -x 1

# Replay performance evaluation
polkadot --chain=polkadot --pruning=archive --state-cache-size=1GiB

# Quick RTT profiling
mtr -rw <peer>
```

---

# 🧰 Recommended Tooling Stack
These tools generate almost all metrics used in Weekly Reports:

- Prometheus + Node Exporter  
- Grafana dashboards  
- Polkadot/Kusama telemetry  
- iostat / pidstat / perf  
- mtr / traceroute / tcpdump  
- Loki or journald for log analysis  

---

# 🤝 Contribute Your Observations
Operators are welcome to contribute real-world findings.  
Open a PR with:

- summary  
- key metrics  
- diagnosis  
- provider notes  
- recommendations  
- tags: `#cpu`, `#io`, `#nvme`, `#latency`, `#replay`, `#peers`

This repository grows through shared operational experience and helps increase the resilience of the entire ecosystem.
