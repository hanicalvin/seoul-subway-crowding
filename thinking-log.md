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

## 2026-12-18 — Session 2 (cont.): SQ1–SQ4 and the Bridge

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

### Plan update (after SQ3)
- My keyword "theory and study" for SQ4 → found dwell-time research (stop time depends on people getting off, getting on, and how crowded the train already is; the slowest door holds the whole train). Details → Research notes #3.
- Decided to add formulas: line capacity (trains per hour = 3600 ÷ gap in seconds; longer stops → bigger gap → fewer trains) and a dwell time model. A Seoul-measured model exists (Kim et al. 2014, Journal of the Korean Society for Railway, line 2 + Bundang line); I need to verify its exact equation before using it. Backup: Puong's Boston model, labelled as borrowed.
- Decided to add statistics: correlation in SQ4, multiple regression for the Bridge (which cause matters most), standard deviation to revisit SQ1 stability. Caveat to state: these show relationships, not proof of cause, and the causes overlap.

### SQ4: Flow
- Notebook `04_flow.ipynb`.
- My keyword "theory and study" → found dwell-time research (Research notes #3). Then asked whether there are formulas, and whether there are statistical formulas too. Decided: line capacity formula + Seoul dwell time model in SQ4; correlation in SQ4; regression for the Bridge; standard deviation to revisit SQ1.
- Verified the Seoul model in the original PDF before using it: T = 2.943·CGI + 1.175·P^0.8165 − 1.026 (Kim et al. 2014, Eq. 8). A text extract had shown a wrong shape, so checking the original mattered.
- My question: the paper is hard to read; is it OK to use the formula without understanding every step? Answer I agreed with: yes, if I know what goes in and out, where it was measured (Seoul line 2 + Bundang, 2012), its limits (up to ~90 people per door, standard 1,300 mm door, only the get-on/off part of the stop), whether my case fits, and I cite it.
- Results:
  - Busiest doors at 8 AM: 가산디지털단지, 구로디지털단지, 역삼 (~13,000 on+off). But most are one-way (역삼: ~11,800 off vs ~900 on).
  - Clash score (smaller of on/off): 구로디지털단지, 잠실, 신도림, 서울역, 홍대입구 at 8 AM; line 2 has 9 of the top 10. Evening clashes are bigger (잠실 7,956).
  - Dwell model: the number of people matters far more than crowding (100% → 150% adds ~1.5 s; 10 → 20 people per door adds ~6 s). Line 8's 문정 has the slowest stop (small trains → more people per door).
  - Line capacity: a few extra seconds at a line's slowest station ≈ up to 1 train/hour (line 7: ~1,300 places/hour). Rough, errors both ways.
  - Flow risk (clash × crowding): 장지, 잠실, 강동구청, 천호, 구로디지털단지. Correlation of flow with crowding is weak (rho ≈ +0.2) → mostly different stations, different problems.
  - Transfers: 신도림 ~274,000/day (#1). 신도림, 서울역, 잠실, 사당 carry gate traffic + transfers + crowding at once.
  - 충무로: ordinary at the gates (clash rank 126 of 284), but #8 of 73 for transfers (~141,000/day) with a 14-second official walk. The data assumes an empty staircase → needs the Part 2 simulation.
- Data quirk: at 충무로 all gate counts are booked under line 4 (line 3 ≈ 0); same at 연신내 (booked under line 3).
- Caveats: per-door numbers are averages (both directions, all doors, all days), so the busiest door is worse; correlation is partly circular and doesn't prove cause.
- Correction logged: my notebook text first said "10 → 20 people adds ~8 s"; the right number is ~6 s. Fixed.

### SQ1 revisit: hotspot stability
- Added Step 6 to `01_where_when_worst.ipynb`: each station + direction's weekday peak in all 8 snapshots → mean, standard deviation (SD: how much it jumps around), and SD ÷ mean.
- The pattern barely changes: the typical station's peak moves ~2.2 points between snapshots.
- Steady hotspots (high mean, low SD): line 2 (사당 SD 4.2, in the Top 10 in 8 of 8; 방배, 서초 SD ~2.4) and line 7 (중곡, 어린이대공원, 군자, 철산). Structural problems.
- Jumpy hotspots: line 4 north (한성대입구, 성신여대입구, 혜화), ~126–166% between snapshots (SD ~10–12). I can't tell why from this data; flagged, not explained.
- Note: this ranking uses each snapshot's own daily peak, so a few stations (몽촌토성, 한성대입구) appear that weren't in the original Top 10.

### Bridge: which cause matters most?
- Notebook `05_bridge_diagnosis.ipynb`. Multiple regression: 8 AM crowding (about 540 station + direction rows) explained by demand, capacity and flow variables from SQ2–SQ4, all standardized.
- v1, station-level causes only: R² = 0.06. Too weak to trust. Why: crowding is measured on the train as it leaves, and most riders boarded at earlier stations (like 동대문 in SQ1). The model was missing "how full the train already was".
- My reaction: I wanted the fix (option A) but worried it was beyond me. The idea turned out simple, like a bus: the load leaving a stop = everyone who got on earlier − everyone who already got off. Claude did the technical part (direction order, the line 2 loop, the line 5 branches).
- v2, + upstream load with riders split 50/50 between directions: R² = 0.20.
- v3, riders split by "where the jobs are" (boarders head toward the side where more people get off at 8 AM): R² = 0.29. Predicted vs. real crowding improved from r = 0.48 to 0.59.
- v4, log version (crowding = people ÷ space is dividing; logs turn it into subtracting so a regression can handle it): R² = 0.37. Final model.
- Results: demand carried in from upstream dominates (removing demand: 37% → 5%; capacity or flow: almost no change). One SD more "already on board" ≈ 58% more crowding. Line 2 hotspots (사당, 방배, 서초) = demand.
- Limits: capacity comes out backwards (more space → more crowding), because gate counts miss transfer riders, who are biggest on lines 2 and 4 (also the high-capacity lines). Line 7 and 8 hotspots are badly under-predicted (e.g. 강동구청: predicted ~43% vs. 133%), likely transfers from lines 2 and 5 at 잠실 and 천호. Don't trust the model's capacity/flow labels; SQ3 stays the capacity evidence.
- Decision: stop at v4 (option A) and report it with these limits. Adding transfer riders would need more assumptions for smaller gains.

### README restructure
- My call: the README had become too long ("we shoved everything into it"). Split it without cutting content: a short front page (key finding, one-line findings table, links) plus 4 pages in `docs/`: findings, data and method, related research, references. Chose 4 pages over 1 for easier navigation.

### Open questions
- SQ2b (my idea): who lives where matters. One-room areas (students, young workers) vs. apartment areas like 반포 (wealthier) may commute to different places (반포 → 여의도 rather than 역삼) and may drive instead of taking the subway. Needs start-to-destination trip data + housing-type data. Checked: Seoul publishes both (수도권 생활이동: trips by neighbourhood, hour and purpose; housing-type and one-person household stats). Catch: the trip data is phone-based, so it covers all transport, not just the subway.

## 2026-12-18 — Session 3: Part 2 (solutions)

### Why 충무로 matters to me
- 충무로 is the reason I started this project. My commute goes through its line 3 ↔ line 4 transfer, and it frustrated me every single time. Track D keeps it as a personal spotlight: small, but it's where this whole project came from.

### Organizing the fixes: tracks A–D
- Part 1 found the problem; Part 2 is about fixes, the most research-heavy part. 11 candidate fixes were too many to follow, so I grouped them into 4 tracks:
  - **A. Demand timing:** a bigger or later off-peak discount; staggered work hours.
  - **B. More space without buying trains:** extra runs with spare trains (증회); no-seat cars; space per person.
  - **C. Inside the station:** per-car crowding information (RTCI, my favourite); platform guidance and spreading people along the platform; stair placement and exit-door habits (my idea: people heading for the door nearest their exit create small conflicts that cause traffic); 4-line queueing (decide after the others).
  - **D. 충무로 spotlight:** kept small and personal.
- **How I decided what to keep (4 questions):**
  1. Does it target a cause Part 1 found?
  2. Can our data measure or estimate it?
  3. Does it add insight, or is it an obvious budget decision?
  4. Is it practical and fair (safety, priority seats, roads, operators)?

| Fix | Decision | Why |
|---|---|---|
| Off-peak discount, staggered hours | Keep (A) | Targets demand (Part 1's main cause); measurable with trip-purpose data |
| Extra runs with spare trains | Keep (B) | Happened inside our data period → before/after test |
| No-seat cars | Keep (B), with a condition | Only if priority seats (노약자·임산부석) are kept or increased |
| Space per person (trains, platforms, stairs) | Keep (B) | My idea; station area data exists |
| RTCI, platform guidance, stair/exit layout | Keep (C) | Targets where people bunch; links to SQ4 |
| 4-line queueing | Decide later (C) | After RTCI and guidance |
| More line 8 trains | Parked | Too obvious ("buy more trains"); kept only as a cost benchmark |
| Feeder buses | Dropped | Road congestion and operating issues; not our data |
| Lane separation, offset arrivals | Only inside D | Crowd-control ideas, tested only at 충무로 |

### Track A: how many morning riders could shift? (`06_part2_A_demand_timing.ipynb`)
- My question: to judge an off-peak discount, I first need to know how many people at the peak *aren't* commuting.
- Data: 수도권 생활이동 (trips by purpose, hour and neighbourhood; Seoul + KT, phone-based), Nov 2025 weekdays. Line 2 neighbourhoods = any 행정동 within ~500 m of a line 2 station.
- Result: at 8–9 AM, **~19%** of trips into line 2 neighbourhoods aren't for work or school (rest of Seoul: 27%). 7–8 AM is looser (27%). Line 2's peak is more locked-in than average.
- Working range of riders who could shift: ~5–19% ("other" is vague). Singapore's free pre-peak travel moved ~7%, inside that range: plausible but not a big lever alone.
- Limits: all modes, not subway only; purpose codes inferred from daily patterns; the evening can't be measured this way.

### Track B: did extra runs work? (`07_part2_B_extra_runs.ipynb`)
- Method: difference-in-differences. Did a line's worst spots drop *more than* lines with no change (1, 3, 5, 6)?
- Line 4 (extra runs in Jan + May 2024 inside our window; +4 more in Oct 2023 before it): **~25 points** more drop than the comparison lines. Every busy line 4 spot fell, mostly the northern section heading south (~−30 each), matching Seoul Metro's own 186 → 166 → 145%.
- The no-seat car can't explain it: it was 1 car of 1 train, at first one run per morning. Station averages can't see it; that needs per-car data.
- Line 7: no measurable drop after +2 runs in May 2024 (≈ +4 net); two runs may be too small for this data to see. Line 2: ≈ 0 after +1 run in March 2025, as expected for one run.
- Also seen: line 4 partly rebounds; line 8 keeps rising after the 별내선 extension (10 Aug 2024); line 3 drops ~10 points in mid-2025 (unknown).
- Correction (made twice): on 18 Dec I wrongly "corrected" my notes to say line 2 and line 7 had no extra runs in our window. Seoul's full timeline (Mar 2025 update) shows line 4 and 7 +2 runs each in May 2024 and line 2 +1 run in March 2025. Notebook 07 now uses the full timeline. Lesson: check the complete official list, not one article.

### Track B: is there enough platform space? (`08_part2_B_space.ipynb`)
- My idea: density = people ÷ floor area. Data: Seoul Metro station areas (concourse and platform m²). Stairs and passages aren't in public data.
- Result: spread over the whole platform, **every platform grades A** (best) at 8 AM. Tightest: 신림, ~5.5 m² per waiting person.
- But if the crowd bunches into ~12% of 신림's platform (~24% if a train is skipped), it falls to grade D. → The problem isn't platform size; it's **where people stand**. Supports track C.

### Track C: transfer doors (`09_part2_C_transfer_doors.ipynb`)
- Data: 국토부 fast-transfer file (the car and door nearest each transfer passage; what Naver/Kakao use).
- Estimate: at 사당, 교대, 충무로 and 신도림, the doors facing the transfer stairs carry ~6–20× an average door's load → ~15–48 s of getting on/off vs 3–7 s (Kim 2014 model). The slowest door sets the stop, so this is where trains lose time.
- 충무로: line 4 → 3 transfer riders all aim for door 1 of car 5 or 7.
- Next: a simple door simulator ("if X% move two cars over, how many seconds saved?").

### Track C: door simulator (`10_part2_C_door_simulator.ipynb`)
- 40 doors; the transfer crowd gets off around the stair door (±3 doors), then X% moves 1–2 cars over. The slowest door (Kim 2014) sets the stop.
- 5% moved (≈ Stockholm effect) → ~1 s saved per stop; 20% → 3–6 s; 50% → 8–14 s. If that station limits the line, 20% ≈ +0.5–0.9 trains/hour (~800–1,500 places/hour).
- Conservative: only riders getting off are modelled.

### Track D: 충무로 staircase (`11_part2_D_chungmuro_stairs.ipynb`)
- Second-by-second queue model for one stair at 8 AM. Line 4 every 150 s, line 3 every 180 s, so arrivals keep lining up: 8 of 24 line 4 trains per hour have a line 3 train within 20 s, and then the wait doubles (36 s vs 17 s).
- Base case avg wait: now 24 s; fixed half/half lanes 31 s (worse); flexible lanes 18 s; coordinated arrivals 10 s.
- Unknowns: stair width and the share of transfers using it. Next step: measure them myself on my commute.

### Costs (`12_part2_costs.ipynb`)
- New cars ₩11.87–14.63억 each (Seoul's 2025 table): ~₩75–77억 per line 8 train, ~₩119–146억 per line 4 train.
- Bigger off-peak discount (₩310/ride): line 2 ≈ ₩12–33억/yr for a 2–7% shift, mostly paid to people already riding early.
- Extra runs, guidance and lanes: no public ₩ figures. Ladder: extra runs (cheap, measured) → guidance/lanes (cheap, unproven) → discount (tens of 억/yr) → new trains.

### Per-car crowding data: on hold
- Searched for per-car crowding (needed to test RTCI and the no-seat car). Found: the 또타 and TMAP apps show it (real-time on line 2), and SKT's open API sells it (per car, 10-minute slots, ₩33 per call). Couldn't sign in to SKT → on hold. Backups: a formal information request (정보공개청구) to Seoul Metro, or collecting 또타 screenshots by hand.
- Correction: I earlier presented Seoul's "~30% lower standard deviation after the 4-colour display" as evidence for my door-light idea. It's Seoul Metro/SKT's own claim about the **app**, not a test of platform lights, and not our result. RTCI is still untested by us.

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

### 3. Dwell time and two-way flow at the doors (for SQ4)
- **My question:** When lots of people get off and on at the same time, does that slow the trains down, and is there a theory or formula for it?
- **Searched:** dwell time models, boarding/alighting at the platform–train interface, Seoul studies on 승하차 시간.
- **Found:**
  - A stop has three parts: getting on/off, doors opening and closing, and a safety check; the slowest door sets the stop for the whole train (Fang et al. 2019, UCL).
  - Classic models (Lin & Wilson 1992; Puong 2000, Boston) use people getting off, people getting on, and people already on board.
  - Kim et al. (2014): a model measured on Seoul line 2 and the Bundang line (958 measurements, 2012). Foreign models don't fit Korean riders, who get on and off at the same time.
  - Seriani et al. (2019): lab experiments; boarders step aside for people getting off, people getting off form lanes, and door flow drops once the train passes ~4 people per m².
  - TCQSM: longer stops stretch the gap between trains, so fewer trains per hour.
  - Seoul Metro's 2004 "4-line queueing" campaign at 60 busy stations (교대, 신도림…), because two-line queues were making platforms more crowded and delaying trains.
- **How I applied it:** SQ4 uses the Kim et al. model to turn on/off counts into seconds per stop, then the line capacity formula to turn seconds into trains per hour. The clash score and flow risk come from the two-way-flow research. The 4-line queueing campaign is a fix to test in Part 2.

### 4. Off-peak pricing (for Track A)
- **My question:** if people pay less outside the peak, do they actually move?
- **Searched:** Singapore free pre-peak travel; Seoul 조조할인.
- **Found:**
  - Singapore (2013): free MRT rides into the city before 7:45 AM. About 7–8% fewer riders in the 8–9 AM peak, stable after two years (LTA, via Railway Gazette).
  - Singapore North East Line (from Dec 2025): free morning off-peak rides; ~8% of commuters shifted out of 7:30–9 AM (LTA, Mar 2026).
  - Seoul 조조할인 (since 27 Jun 2015): 20% off the base fare before 6:30 AM. In its first 100 days, ~2% of riders used it.
- **How I applied it:** Track A compares these shifts with the share of line 2 peak riders who aren't commuting (~19%).

### 5. Extra runs and no-seat cars in Seoul (for Track B)
- **Found:** extra peak runs with spare trains: lines 2/3/5 +4 each (Apr 2023), line 4 +4 and line 7 +2 (Oct 2023), line 4 +2 (Jan 2024), lines 4 and 7 +2 each (May 2024), line 2 +1 (Mar 2025). No-seat car pilots: line 4 from 10 Jan 2024, line 7 from 16 May 2024, 1 car of 1 train each, priority seats kept.
- **How I applied it:** a before/after test inside our data (line 4), with lines 1/3/5/6 as the comparison.

### 6. Pedestrian level of service (for Track B)
- **Found:** the Highway Capacity Manual grades waiting areas A–F by space per person (Fruin): A > 1.2 m², D 0.28–0.65 m², F ≤ 0.19 m².
- **How I applied it:** graded each platform's space per waiting person at 8 AM.
