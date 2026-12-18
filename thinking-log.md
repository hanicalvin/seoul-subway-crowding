# Thinking Log

## 2026-12-17 — Session 1: Choosing the project

### Starting point
- Wanted a simpler project than my Medicaid attempt, on a topic I actually care about. It doesn't need to relate to my job.
- How I'm working: I use AI (Claude) for research and heavy lifting. I set the direction and make sure I understand every step.

### Narrowing the topic
- First ideas: A/B test, customer retention, delivery vs. reviews, K-beauty search trends. Dropped them; not interested.
- My real interests: sports, efficient transportation, travel.
- Picked transportation → the Seoul subway. Commuting may be the biggest daily frustration for people in Seoul.
- Scope: citywide, not just my own commute route (too small).

### Choosing the problem
- Options: crowding, transfer waits, delays → chose **crowding**.
- Data check:
  - Seoul Metro publishes 30-min average crowding for lines 1–8 (by station, direction, weekday/Sat/Sun).
  - Hourly boarding/alighting counts by station are also public.
  - No historical transfer-wait data.

### Inspiration: the Steffen method
- Airplane boarding method by astrophysicist Jason Steffen, found through computer simulation. His staggered order beat other methods in a real test.
- Subway version: getting on/off at train doors → affects dwell time (how long a train sits at a station) → delays → more crowding.
- Public data has no door-level counts.
- Decision: use real data to find WHERE the problem is worst, then a simulation to test WHAT fixes it.

### Key framing
- I can't "solve" crowding (budget limits), but I can find the CORRECT problem(s) and test what-if solutions.
- Grouped my ideas into 3 buckets (proposed, not final):
  1. Demand: too many people at once (rush hour)
  2. Capacity: not enough train space (more trains, shorter gaps)
  3. Flow: slow movement through bottlenecks (boarding order, timed transfers, two trains unloading into one corridor)
- Idea to consider: compare what-ifs on impact vs. cost.

### Planning decisions
- Kept the 3 buckets (demand, capacity, flow). I'll adjust them as new ideas come up.
- Main question: "What are the main causes of rush-hour crowding on Seoul's subway, and which what-if fixes would reduce it most for the least cost?" I may drop the cost part later if it gets too heavy.
- Split it into 5 sub-questions: Part 1 finds the problem (where/when, demand, capacity, flow), Part 2 tests what-if fixes.
- What-ifs will use two tools: simple scenario math, and simulators where people get in each other's way. I'll decide the simulator level (one door / transfer corridor / whole line) when I reach Part 2.
- References: awesome-crowdynamics list → Python candidates: JuPedSim, PySocialForce, PedPy (Colab install not tested yet). The C# crowd-simulation repos are mostly Unity game-engine projects, so inspiration only.

### Step plan
- Step 0: Setup: download the data, load it into Colab, clean it.
- SQ1: Heatmap of crowding + Top 10 hotspots (the starting point for SQ2–4).
- SQ2 (Demand): Peak ratio = rush-hour riders ÷ an average hour's riders.
- SQ3 (Capacity): Trains per hour vs. crowding.
- SQ4 (Flow): Stations with heavy on AND off at once; transfer stations.
- Bridge: Diagnosis table, naming the main cause for each hotspot.
- SQ5 (What-ifs): Impact (scenario math or simulator) + rough cost in ₩ → impact-vs-cost chart.
- Final: Findings in the README + Tableau dashboard.

### Data decisions
- Scope: lines 1–8 (Seoul Metro), because the crowding data only covers these lines.
- Datasets: crowding (30-min blocks); hourly on/off counts by station; train operations (gap between trains at rush hour, trains per day per line); full timetable (backup); transfer counts (73 stations); transfer distance/time; transfer routes (car/door positions, useful for a simulator later).
- I'll pick one common time period so the numbers line up.
- I haven't confirmed the exact columns yet; I'll check them in Step 0.

### Data collection
- My workspace couldn't reach data.seoul.go.kr, so I downloaded the files through Chrome and attached them.
- Crowding: 8 files (Dec 2023 – Nov 2025). The format changed in mid-2025: row-number column, line written as "1" vs "1호선", blanks vs 0 for no service. Dec 2024 has extra spaces in day names; Mar 2025 is .xlsx.
- Ridership: 1 file, Jan 2015 – Nov 2026, monthly by station and hour (31.7 MB). Keep Dec 2023 – Nov 2025 and lines 1–8. These are gate card taps, so transfers inside stations aren't counted.
- Train operations: Mar 2024, the only file in my period. A sideways table with text values like "2.5(7.0/10.0)".
- Transfer counts: 6 files (no Mar/Jun 2024). Column names and some station names change between files.
- Transfer distance/time: Mar 2025, 140 connections. Walking time is stored as text ("02:13").
- Seoul city's crowding survey turned out to be the weekday peak per line from the same Seoul Metro data (matched exactly for 2023 and 2025), so it's not a separate source. Kept as a validation check.
- Possible data errors to check: Sep 2025 crowding peak at 9:30pm (164.3%); Dec 2023 transfers: 공덕 weekday = Saturday exactly, and 당산 and 대림 have identical Sunday counts.
- All files use Korean Windows encoding (cp949).

### Open questions
- Which simulator level for Part 2?
- Idea: color lights above each platform door showing how full the arriving car is (Korea already shows 여유/혼잡 in apps). Would waiting passengers spread out along the platform before the train arrives? Right now people wait near the stairs they came down, where lines are long, or where the transfer exit is closest. Related research: "real-time crowding information" (RTCI), e.g. a Stockholm metro pilot and a 2022 simulation study.
- Idea: Chungmuro (충무로) line 3 ↔ line 4 transfer. One staircase carries people going up and down at the same time, so passengers miss trains. Seoul Metro lists this transfer as only 17 m / 14 sec. Related research: bidirectional (counter-flow) pedestrian movement on stairs.
