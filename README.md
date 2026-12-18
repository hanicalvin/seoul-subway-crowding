# Seoul Subway Crowding: Finding the Real Problem

**Status:** 🚧 In progress (Part 1 done: Step 0, SQ1–SQ4 and the Bridge · Part 2 next)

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

**Next (Part 2):** test what-if fixes at these spots, with rough costs, plus a simulation of the 충무로 line 3 ↔ 4 staircase (a bottleneck on my own commute).

## Where to find things
- [Findings](docs/findings.md): full results for every step
- [Data and method](docs/data-and-method.md): the plan, data sources and main caveats
- [Related research](docs/research.md): studies behind my ideas (crowding lights, staircases, door flow)
- [References](docs/references.md): every source used
- [`thinking-log.md`](thinking-log.md): my questions, how I worked through them, and my decisions
- Notebooks:
  - [`00_setup_and_cleaning.ipynb`](00_setup_and_cleaning.ipynb): Step 0, loading, cleaning, and validating the data
  - [`01_where_when_worst.ipynb`](01_where_when_worst.ipynb): SQ1, where and when crowding is worst (+ Step 6: hotspot stability)
  - [`02_demand.ipynb`](02_demand.ipynb): SQ2, rush-hour peak and home vs. work stations
  - [`03_capacity.ipynb`](03_capacity.ipynb): SQ3, train space per line vs. crowding
  - [`04_flow.ipynb`](04_flow.ipynb): SQ4, getting on/off, dwell time, line capacity, transfers, 충무로 ranking
  - [`05_bridge_diagnosis.ipynb`](05_bridge_diagnosis.ipynb): Bridge, regression ranking demand vs. capacity vs. flow, plus the diagnosis table
- [`data_clean/`](data_clean/): cleaned data used by all later steps

## Tools
Google Colab (Python), Google Sheets, Tableau. AI-assisted with Claude.
