# Seoul Subway Crowding: Finding the Real Problem

**Status:** Part 1 and Part 2 done (problem → fixes → rough costs). Next: per-car data and real stair measurements from Seoul Metro.

**In short:** rush hour on Seoul's subway is brutal, and everyone seems to just go along with it. The crowding sits in 2 weekday hours on a few corridors, and it's three different problems: **demand** on line 2, **capacity** on line 8, and **flow** at transfer stations. The cheapest fix with a measured effect is extra runs with spare trains (line 4: about −25 points); new trains are the most expensive (₩75–150억 each). → [Full summary](docs/summary.md)

**Why I started:** my commute goes through the 충무로 line 3 ↔ line 4 transfer, and it frustrated me every single time. This project began there.

**Main question:** What are the main causes of rush-hour crowding on Seoul's subway, and which what-if fixes would reduce it most for the least cost?

> **🔍 Key finding so far: the problem is smaller than it looks**
>
> Seoul's subway isn't crowded all day, everywhere. The crowding is concentrated in **2 weekday hours (~8–9 AM and ~6–7 PM)**, which carry ~20% of the whole day's riders, and on **a few corridors** (e.g. 관악 → 강남 on line 2).
>
> **Why it matters:** fixes don't need to cover the whole system all day, only **2 hours × a few corridors**. That makes low-cost fixes (extra trains only at the peak, staggered work start times) realistic.

## Framework: 3 causes of crowding
| Bucket | Meaning |
|---|---|
| Demand | Too many people traveling at the same time |
| Capacity | Not enough train space |
| Flow | People moving slowly through doors, stairs, and transfers |

## Findings at a glance
| Step | One-line answer | Details |
|---|---|---|
| SQ1: Where and when? | Weekdays at 8 AM and 6 PM; worst on lines 2 and 7 (사당, 방배, 서초), the same spots every time. | [findings](docs/findings.md) · [notebook](01_where_when_worst.ipynb) |
| SQ2: Demand | Two hours carry ~20% of the day; homes (신림) and offices (강남) are far apart, so line 7 picks people up and line 2 delivers them. | [findings](docs/findings.md) · [notebook](02_demand.ipynb) |
| SQ3: Capacity | Line 8 is as crowded as line 2 while carrying a third of the people: its trains are small. | [findings](docs/findings.md) · [notebook](03_capacity.ipynb) |
| SQ4: Flow | Door bottlenecks are mostly at different stations from crowding; a few seconds at one station can cost ~1 train/hour. 충무로's problem is hidden from the data. | [findings](docs/findings.md) · [notebook](04_flow.ipynb) |
| Bridge | Crowding is mostly **carried in from upstream** (demand). The model explains 37% of the differences between stations. | [findings](docs/findings.md) · [notebook](05_bridge_diagnosis.ipynb) |

## Part 2: testing fixes (in progress)
| Track | One-line answer so far | Details |
|---|---|---|
| A: Demand timing | ~19% of line 2 morning-peak trips aren't for work or school; an off-peak discount could realistically shift ~5–19%. | [findings](docs/findings.md) · [notebook](06_part2_A_demand_timing.ipynb) |
| B: More space without buying trains | Extra runs cut line 4's worst spots by ~25 points more than comparison lines. Platforms aren't too small overall; people bunch. | [findings](docs/findings.md) · [extra runs](07_part2_B_extra_runs.ipynb) · [space](08_part2_B_space.ipynb) |
| C: Inside the station | Doors facing transfer stairs carry ~6–20× the load. If 20% board 1–2 cars away, each stop is 3–6 s shorter. | [findings](docs/findings.md) · [doors](09_part2_C_transfer_doors.ipynb) · [simulator](10_part2_C_door_simulator.ipynb) |
| D: 충무로 | When line 3 and 4 trains arrive together, the stair wait doubles; coordinated arrivals cut it from ~24 s to ~10 s. | [findings](docs/findings.md) · [notebook](11_part2_D_chungmuro_stairs.ipynb) |
| Costs | Extra runs with spare trains: cheapest with a measured effect. New trains: ~₩75–150억 each. | [notebook](12_part2_costs.ipynb) |

## Where to find things
- [Findings](docs/findings.md): full results for every step (Part 1 and Part 2)
- [Data and method](docs/data-and-method.md): the plan, data sources and main caveats
- [Related research](docs/research.md): studies behind my ideas (crowding lights, staircases, door flow, off-peak pricing, extra runs)
- [References](docs/references.md): every source used
- [`thinking-log.md`](thinking-log.md): my questions, how I worked through them, and my decisions
- Notebooks:
  - [`00_setup_and_cleaning.ipynb`](00_setup_and_cleaning.ipynb): Step 0, loading, cleaning, and validating the data
  - [`01_where_when_worst.ipynb`](01_where_when_worst.ipynb): SQ1, where and when crowding is worst (+ Step 6: hotspot stability)
  - [`02_demand.ipynb`](02_demand.ipynb): SQ2, rush-hour peak and home vs. work stations
  - [`03_capacity.ipynb`](03_capacity.ipynb): SQ3, train space per line vs. crowding
  - [`04_flow.ipynb`](04_flow.ipynb): SQ4, getting on/off, dwell time, line capacity, transfers, 충무로 ranking
  - [`05_bridge_diagnosis.ipynb`](05_bridge_diagnosis.ipynb): Bridge, regression ranking demand vs. capacity vs. flow, plus the diagnosis table
  - [`06_part2_A_demand_timing.ipynb`](06_part2_A_demand_timing.ipynb): Track A, share of peak trips that aren't commuting
  - [`07_part2_B_extra_runs.ipynb`](07_part2_B_extra_runs.ipynb): Track B, did extra runs lower crowding? (difference-in-differences)
  - [`08_part2_B_space.ipynb`](08_part2_B_space.ipynb): Track B, platform space per waiting person
  - [`09_part2_C_transfer_doors.ipynb`](09_part2_C_transfer_doors.ipynb): Track C, load and seconds at the doors facing transfer stairs
  - [`10_part2_C_door_simulator.ipynb`](10_part2_C_door_simulator.ipynb): Track C, what if some of the transfer crowd boards 1–2 cars away
  - [`11_part2_D_chungmuro_stairs.ipynb`](11_part2_D_chungmuro_stairs.ipynb): Track D, 충무로 staircase queue model
  - [`12_part2_costs.ipynb`](12_part2_costs.ipynb): rough ₩ cost of each fix
- [`data_clean/`](data_clean/): cleaned data used by all later steps
- [`data_clean_part2/`](data_clean_part2/): small Part 2 summary files (trip purpose, station areas, fast-transfer doors)

## Tools
Google Colab (Python), Google Sheets, Tableau. AI-assisted with Claude.
