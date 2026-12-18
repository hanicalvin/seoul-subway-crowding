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
- Idea: color lights above platform doors showing how full each car is (see Research notes #1).
- Idea: Chungmuro line 3 ↔ line 4 staircase, now a spotlight case study (see Research notes #2).

## 2026-12-18 — Session 2: Step 0 (setup and cleaning)

### What I did
- Notebook `00_setup_and_cleaning.ipynb`: load the 18 raw files → standardize → keep lines 1–8 and Dec 2023 – Nov 2025 → check → save 5 cleaned files to `data_clean/`.
- Crowding: two formats (Dec 2023 – Mar 2025 have a row-number column and write the line as "1"; Jun 2025 onward write "1호선") → one format. Blanks and 0 both mean "no train in that slot," so both are treated as blank. Correction to my Data collection note: the blank/0 split isn't old vs. new; Dec 2024 already used 0.
- Train operations: flipped the sideways table; added trains per hour and cars per hour at rush hour.
- Transfers: walking time "02:13" → seconds; renamed stations unified (총신대입구(이수) → 총신대입구, 올림픽공원(한국체대) → 올림픽공원).

### Validation
- My weekday peak per line matched the city's official numbers 16/16 (lines 1–8, 2023 and 2025).

### Odd values
- Sep 2025, 9:30pm, 164.3%: Saturday, line 5, 마포 (nearby 여의도, 여의나루, 공덕 also high) → likely a Yeouido event. Real, so kept. The main analysis uses weekday rush hours anyway.
- 공덕 transfers: normally ~96–99k per weekday, but 66,312 in Dec 2023 (same as its Saturday value) and 71,753 in Mar 2025 → likely recording errors. 당산 and 대림 have identical Dec 2023 Sunday counts (39,631).
- Decision: keep them, flag them as `suspect`, and leave them out of calculations. The citywide effect is tiny (4 of 438 rows), but including them would make 공덕's average ~10% too low (88k vs. 98k).

## 2026-12-18 — Session 2 (cont.): SQ1 and SQ2

### SQ1: Where and when is crowding worst?
- Notebook `01_where_when_worst.ipynb`. Averaged the 8 snapshots into one value per station + direction + 30-min slot. Hotspots = one row per station + direction at its worst time (otherwise one station fills the list at 7:30, 8:00, 8:30…).
- My input: rush hours probably differ by day → compared weekday / Saturday / Sunday. They do: weekdays have two spikes (8:00 and 18:00, avg ~60%); Saturday has one gentle peak (16:30, 47%); Sunday stays below 34% (all seats taken).
- My input: use people getting on/off to guess *why* a hotspot is crowded → two kinds:
  - Crowded because many board there: 가산디지털단지 (line 7) at 6 PM, 9,693 on vs. 1,174 off per day.
  - Arriving already full: 동대문 (line 4) at 8:30, only 245 on vs. 2,083 off, yet still 141%.
  - Caveat: on/off counts are both directions combined and all days of the month.
- Stability: only 사당 (line 2, outer loop) was in the Top 10 in all 8 snapshots. The Top 10 are all within 141–147%, so the group matters more than the exact order.
- Lesson: too much output at once was hard to follow → summarize in 2–3 sentences first, then go step by step.

### SQ2: Demand
- Notebook `02_demand.ipynb`.
- Peak ratio (share of the day in the busiest hour): 8–9 AM = 9.7% and 6–7 PM = 10.1% of the day; an even spread would be ~5%. At 가산디지털단지, 서대문 and 문정, 17% of the whole day arrives in the 8 AM hour.
- My idea (SQ2a): homes and offices are in different places (직주불균형, jobs-housing imbalance), e.g. 신림 one-rooms → 강남 offices, so line 2 is packed. Measured with the 7–9 AM ratio of people getting off ÷ getting on: home < 0.5, work > 2 (my rule of thumb, not an official standard). Result: 108 home, 104 mixed, 66 work stations. 5 of the top 10 home stations are on line 2 in 관악 (신림, 서울대입구, 신대방, 낙성대, 봉천). Work stations cluster in 4 districts: downtown, Gangnam, 여의도, 가산.
- Line link: line 7 picks up the most people at home stations (~86k, 7–9 AM); line 2 drops off the most at work stations (~133k).
- Surprise: lines 8 and 4 are as crowded as line 7 with far fewer commuters → a capacity question for SQ3 (line 8 runs 6-car trains every 4.5 min; line 2 runs 10-car trains every 2.5 min).
- Caveat: counts come from ticket gates, so people changing lines inside a station aren't counted. Seoul Metro's line 1 is only the short downtown section.
- **Key insight (my realization):** SQ2 didn't explain the cause; it narrowed *where* the problem is, from a vague, large time window to 2 weekday hours plus a few corridors. This makes the "least cost" part of the main question realistic.

### SQ3: Capacity
- Notebook `03_capacity.ipynb`.
- Checked the meaning of 100% before using it: 160 people per car (54 seats + 54 standing in the aisle + 52 by the doors), from Seoul city and news sources. This also explains "all seats taken" = 34% (54 ÷ 160).
- Method: capacity = trains per hour × cars per train × 160. Then turned crowding % into people per hour at each line's worst weekday morning spot.
- Result: line 2's worst spot (사당) carries ~56,000 people/hour at 147%; line 8's worst spot (강동구청) carries only ~18,000 at 143%. Line 8 has a third of line 2's train space (80 vs. 240 cars/hour). This answers the SQ2 surprise: line 8 is crowded because it's small, not because it's popular.
- Takeaway: the crowded lines have different problems (demand vs. capacity), so they need different fixes. Feeds Part 2.
- Caveats: people/hour is an estimate (assumes the busiest 30 min lasts an hour at the tightest gap); the schedule data is one snapshot (March 2024).

### Open questions
- SQ2b (my idea): who lives where matters. One-room areas (students, young workers) vs. apartment areas like 반포 (wealthier) may commute to different places (반포 → 여의도 rather than 역삼) and may drive instead of taking the subway. Needs start-to-destination trip data + housing-type data. Checked: Seoul publishes both (수도권 생활이동: trips by neighbourhood, hour and purpose; housing-type and one-person household stats). Catch: the trip data is phone-based, so it covers all transport, not just the subway.

## Research notes
Format: My question → What I searched → What I found → How I could apply it

### 1. Color lights above platform doors
- **My question:** People waiting on the platform can't tell which car of the arriving train is full. If a light above each door showed 여유/혼잡, would people spread out before the train arrives?
- **Searched:** "real-time crowding information" (RTCI), platform crowding displays.
- **Found:**
  - Stockholm metro pilot (Public Transport journal): crowding for each car of the next train was shown on a display and through speakers for 6 days. On already-crowded trains, boarding of the most crowded car fell ~4 percentage points and shifted to the next car. It works, but the effect is modest.
  - Peftitsi, Jenelius & Cats (2022, Transportation Research Part A): a simulation where RTCI evens out crowding between cars; the benefit grows with demand, but only up to a point.
  - Netherlands (NS/ProRail): a 180 m LED screen along the platform shows train position, number of cars, and where to board.
  - Seoul metro study (cited in the Stockholm paper): 77% of riders choose a car on purpose, mostly to shorten their walk at the destination. Lights would have to compete with this habit.
  - Caution: a recent study found crowding displays can cause unexpected shifts and rushed movement on the platform.
- **Does it actually help?** Yes, but modestly. In Stockholm, on already-crowded trains, boarding of the worst car fell 4.3 percentage points (roughly 30 → 26 of every 100 people). The effect is limited because habit beats information (people pick the door nearest their exit), the info often comes too late to move on a packed platform, and it can cause rushed sideways movement. It helps more when shown early (at the stairs or platform entrance) and when crowding is very uneven between cars. Passengers like having it. I found no study measuring how many seconds it saves at the doors.
- **How I could apply it:** Part 2 (SQ5). Frame it as a cheap fix with a small but real effect, and use the simulator to estimate what that small shift is worth in boarding time at the Part 1 hotspots.

### 2. Chungmuro line 3 ↔ line 4 staircase (from my own commute)
- **My question:** One staircase carries people going up and down at once. When line 3 and line 4 trains arrive together, people collide and miss trains.
- **Searched:** news on Chungmuro transfer crowding; "bidirectional pedestrian flow on stairs."
- **Found:**
  - Segye Ilbo (Feb 2024): a commuter describes chaos when both lines' trains arrive at about the same time: people running, bumping, getting caught in doors.
  - Seoul Metro data: the transfer is only 17 m / 14 sec, with ~140,000 transfers per weekday (#8 of 73 stations).
  - Fujiyama & Tyler (2009): on stairs, people swerve at the start of a flight to avoid someone already coming the other way.
  - PLoS ONE (2018): the capacity of two-way pedestrian streams depends on conflicts with the opposite flow and on people forming lanes.
  - Scientific Reports (2024): studies "deadlocks" in two-way flow on stairs.
- **How I could apply it:** a spotlight case study, bigger than an example but smaller than the main question. Show where Chungmuro ranks in the citywide data (whatever the result), then simulate fixes like separate up/down lanes or offset line 3/4 arrival times (simulator B). Limit: no public stair-level counts, so the simulation needs assumptions.
