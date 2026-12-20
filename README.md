# Inter-AS Routing Simulator

A set of [ns-3](https://www.nsnam.org/) simulations of routing between autonomous systems (ASes). Each experiment models a small multi-AS network and measures how topology, routing metrics, explicit policies and link failures change path selection, latency and packet delivery.

## Experiments

| Experiment | Source | Topology | What it shows |
|---|---|---|---|
| Baseline | [`src/baseline.cc`](src/baseline.cc) | AS1 – AS2 – AS3 – AS4 (line) | Reference path and latency |
| Direct peering | [`src/direct-peering.cc`](src/direct-peering.cc) | Baseline + a direct AS1–AS4 link | Shortest-path selection and the latency gained by peering |
| Policy routing | [`src/policy-routing.cc`](src/policy-routing.cc) | Same as direct peering | Forcing the longer AS1→AS2→AS3→AS4 path with static routes (`--mode=static`) or interface metrics (`--mode=metric`) |
| Failure and recovery | [`src/failure-recovery.cc`](src/failure-recovery.cc) | Same as direct peering | The AS1–AS4 link fails at 6 s and comes back at 9 s; delivery and delay before, during and after |
| Dual-path rerouting | [`src/dual-path-rerouting.cc`](src/dual-path-rerouting.cc) | Five ASes with two disjoint paths | Route changes and convergence time when the primary path fails and recovers |

All links are point-to-point (6–10 Mbps, 2–4 ms). Traffic is UDP echo, and statistics come from ns-3's FlowMonitor.

### Key results

**Failure and recovery** ([`interval-stats.txt`](experiments/failure-recovery/results/interval-stats.txt)):

| Interval | Delivered | Lost | Avg. delay |
|---|---|---|---|
| Before failure (0–6 s) | 20 | 0 | 2.43 ms |
| During failure (6–9 s) | 15 | 0 | 11.81 ms |
| After recovery (9–13 s) | 20 | 0 | 2.43 ms |

**Dual-path rerouting** ([`run.log`](experiments/dual-path-rerouting/logs/run.log)): on failure the route moves from R1-R4-R5 to R1-R2-R3-R5 (convergence 11.81 ms). On recovery it moves back (4.87 ms). No packets were lost.

The full analysis is in [`reports/`](reports).

## Project structure

```
.
├── src/                        # One ns-3 program per experiment
├── experiments/
│   └── <experiment>/
│       ├── logs/               # Console output of the run
│       └── results/            # FlowMonitor XML, CSV, plots
├── reports/                    # Per-experiment reports (PDF)
├── research/                   # Real-world BGP study: an AS's prefixes and upstreams via RIPEstat and Hurricane Electric
└── README.md
```

## Requirements

- Ubuntu 24.04 or later
- ns-3.48
- A C++ compiler that supports C++23 (as required by ns-3.48)

## Running

ns-3 builds programs placed in its `scratch/` directory. From the root of an ns-3.48 installation:

```sh
cp /path/to/this/repo/src/*.cc scratch/

./ns3 run scratch/baseline
./ns3 run scratch/direct-peering
./ns3 run "scratch/policy-routing --mode=static"
./ns3 run "scratch/policy-routing --mode=metric"
./ns3 run scratch/failure-recovery
./ns3 run scratch/dual-path-rerouting
```

Each run writes its FlowMonitor XML (and for failure-recovery, a delay CSV and interval stats) to the current directory. The copies under `experiments/` are the results reported here.
