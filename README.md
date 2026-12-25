<div align="center">

# Multi-Microgrid Energy Management System using Differential Evolution

**24-hour optimal scheduling of four cooperative microgrids on the IEEE 33-bus distribution network**

![MATLAB](https://img.shields.io/badge/Simulated%20in-MATLAB-orange)
![Algorithm](https://img.shields.io/badge/Algorithm-Differential%20Evolution-blue)
![Network](https://img.shields.io/badge/Network-IEEE%2033--Bus-green)

[Read the paper](docs/Multi-Microgrid_EMS_Differential_Evolution.pdf) · [Results](#results) · [Method](#how-it-works) · [Citation](#citation)

</div>

---

## Overview

Solar and wind power are cheap but variable. Without coordination, one microgrid may export surplus energy at $0.06/kWh while its neighbour imports at $0.28/kWh.

This project develops a supervisory **Energy Management System (EMS)** that schedules four grid-connected microgrids as one cluster. Each has solar PV, a wind turbine, battery storage and a fuel cell. A **Differential Evolution (DE)** optimizer finds the 24-hour battery schedule that minimizes operating cost, while accounting for network losses, voltage limits and battery constraints.

**Compared with the unoptimized base case:**

| Daily operating cost | Peak-window grid import | Daily energy loss | Energy not supplied |
|:---:|:---:|:---:|:---:|
| **22.73% lower** | **62.69% lower** | **13.40% lower** | **74.96% lower** |

## Key features

- **Peer-to-peer sharing:** surplus power is shared within the cluster before trading with the utility.
- **Time-of-use arbitrage:** batteries charge off-peak and discharge during the evening peak.
- **Loss modelling:** includes 2% converter losses and I²R line losses.
- **Radial load flow:** Backward-Forward Sweep (BFS) calculates voltages and losses across all 33 buses.
- **Reliability assessment:** a 16-state outage model gives LOLE, LOLP and EENS.

## System architecture

![Four-microgrid system architecture](docs/images/system-architecture.png)

The microgrids connect to buses 10, 18, 25 and 33 of the 12.66 kV radial feeder.

![IEEE 33-bus feeder with four microgrids](docs/images/ieee33-topology.png)

| Component | MG1 (Bus 10) | MG2 (Bus 18) | MG3 (Bus 25) | MG4 (Bus 33) |
|:---|:---:|:---:|:---:|:---:|
| Solar PV (kW) | 250 | 200 | 300 | 220 |
| Wind turbine (kW) | 300 | 250 | 200 | 280 |
| Fuel cell (kW) | 100 | 100 | 100 | 100 |
| Battery power (kW) | ±120 | ±120 | ±120 | ±120 |
| Battery energy (kWh) | 600 | 600 | 600 | 600 |

<details>
<summary><b>Inside each microgrid</b></summary>

![Power conversion and control inside a microgrid](docs/images/microgrid-internals.png)

</details>

<details>
<summary><b>Tariffs and cost parameters</b></summary>

| Parameter | Value |
|:---|:---:|
| Off-peak purchase, hours 1–6 and 23–24 | $0.08/kWh |
| Mid-peak purchase, hours 7–16 | $0.14/kWh |
| Evening peak purchase, hours 17–22 | $0.28/kWh |
| Grid export | $0.06/kWh |
| Fuel cell generation | $0.16/kWh |
| Battery wear | $0.02/kWh |
| Loss penalty | $0.12/kWh |
| Battery charge / discharge efficiency | 95% / 95% |

</details>

## How it works

### Objective

The EMS minimizes the total 24-hour net operating cost, covering fuel cell generation, battery wear, grid trading and losses:

```math
\min J = \sum_{t=1}^{24} \left[ \sum_{m=1}^{4} \left( C_{FC} P_{FC,m}(t) + C_B |P_{B,m}(t)| \right) + C_{buy}(t) P_{grid}^{buy}(t) - C_{sell}(t) P_{grid}^{sell}(t) + C_{loss} P_{loss}^{tot}(t) \right] \Delta t
```

Subject to:

- Power balance in every hour
- Battery state of charge between 20% and 90%, starting and ending at 50%
- Battery and fuel cell power limits
- Bus voltages between 0.95 and 1.05 p.u.

### Optimization

Each DE candidate is a 24-hour battery dispatch profile. Its score is the daily cost plus penalties for constraint violations.

| DE setting | Value |
|:---|:---:|
| Strategy | DE/current-to-best/1 |
| Population size | 50 |
| Generations | 300 |
| Mutation factor, F | 0.50 |
| Crossover rate, CR | 0.85 |
| SoC limit penalty | 5000 |
| End-of-day SoC penalty | 2000 |

<details>
<summary><b>DE-EMS flowchart</b></summary>

![Differential Evolution EMS flowchart](docs/images/de-ems-flowchart.png)

</details>

<details>
<summary><b>Hourly peer-to-peer dispatch flowchart</b></summary>

![Peer-to-peer dispatch flowchart](docs/images/p2p-dispatch-flowchart.png)

</details>

## Results

| Metric | Base case | DE-EMS | Change |
|:---|:---:|:---:|:---:|
| Daily operating cost | $612.66 | **$473.38** | −22.73% |
| Daily energy loss | 208.90 kWh | **180.90 kWh** | −13.40% |
| Peak-window grid import | 335 kW | **125 kW** | −62.69% |
| Feeder peak loss | 202.68 kW | **90.68 kW** | −55.26% |
| Minimum voltage (Bus 18) | 0.9131 p.u. | **0.9542 p.u.** | +0.0411 p.u. |
| LOLE | 4.00 h/day | **1.12 h/day** | −72.00% |
| LOLP | 0.1667 | **0.0467** | −72.00% |
| EENS | 184.50 kWh/day | **46.20 kWh/day** | −74.96% |
| Load supply reliability | 83.33% | **95.33%** | +12.00 points |

### Optimal dispatch

![Optimal 24-hour dispatch](docs/images/optimal-dispatch.png)

1. **Hours 1–5:** batteries charge from 50% to 90% at the off-peak rate.
2. **Hours 12–14:** surplus renewable power is exported.
3. **Hours 17–22:** fuel cells and batteries reduce expensive peak imports.
4. **Hours 23–24:** batteries recharge to 50% for the next day.

### Battery state of charge and tariff

<p align="center">
  <img src="docs/images/battery-soc.png" alt="Battery state of charge against time-of-use tariff" width="600">
</p>

### Hourly cost and losses

| Operating cost | Power loss |
|:---:|:---:|
| ![Hourly operating cost comparison](docs/images/hourly-cost.png) | ![Hourly power loss comparison](docs/images/hourly-losses.png) |

<details>
<summary><b>Load and renewable profiles</b></summary>

![Load, solar and wind profiles](docs/images/load-renewable-profiles.png)

</details>

<details>
<summary><b>DE convergence</b></summary>

The best cost falls from $513.80 to $474.00 within 16 iterations, then settles at $473.38.

![DE convergence curve](docs/images/de-convergence.png)

</details>

## Repository contents

```text
.
├── README.md
└── docs/
    ├── Multi-Microgrid_EMS_Differential_Evolution.pdf
    └── images/
```

## Citation

```bibtex
@misc{kumari2026mmgems,
  author = {Amrita Kumari},
  title  = {Differential Evolution-Based Energy Management System for a
            Cooperative Multi-Microgrid Cluster on the IEEE 33-Bus
            Distribution Network},
  year   = {2026}
}
```

## Key references

- M. E. Baran and F. F. Wu, "Network reconfiguration in distribution systems for loss reduction and load balancing," *IEEE Trans. Power Delivery*, 1989. [doi:10.1109/61.25627](https://doi.org/10.1109/61.25627)
- R. Storn and K. Price, "Differential evolution – A simple and efficient heuristic for global optimization over continuous spaces," *J. Global Optimization*, 1997. [doi:10.1023/A:1008202821328](https://doi.org/10.1023/A:1008202821328)
- X. Wu et al., "A multi-objective optimization dispatch method for microgrid energy management considering the power loss of converters," *Energies*, 2019. [doi:10.3390/en12112160](https://doi.org/10.3390/en12112160)

The full reference list is in the [paper](docs/Multi-Microgrid_EMS_Differential_Evolution.pdf).

## Author

**Amrita Kumari**, Department of Electrical Engineering
