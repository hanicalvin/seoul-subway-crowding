# Seoul Subway Crowding: Finding the Real Problem

**Status:** 🚧 In progress (Step 0, SQ1, SQ2 and SQ3 done)

## Main Question
What are the main causes of rush-hour crowding on Seoul's subway, and which what-if fixes would reduce it most for the least cost?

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

## Sub-questions
**Part 1: Find the correct problem**
1. Where and when is crowding worst?
2. Demand: How sharp is the rush-hour peak, and who travels from where to where?
   - 2a: Home vs. work stations (morning ratio of people getting off to people getting on)
   - 2b: Who lives where (one-room areas vs. apartment areas) and where they commute (needs start-to-destination trip data, which Seoul publishes)
3. Capacity: Are the most crowded spots the ones with fewer trains?
4. Flow: Which stations have the most people getting on and off at the same time?

**Part 2: Test fixes**

5. What-ifs: How much would each fix help, and roughly what would it cost? (scenario math + simulation inspired by the Steffen method)
   - Example fix: **color lights above platform doors** showing how full each arriving car is (여유/혼잡), so waiting passengers can spread out before the train arrives. See Related research.

## Spotlight case study
**Chungmuro (충무로) line 3 ↔ line 4 transfer:** one staircase with people going up and down at once. A bottleneck I experience on my own commute, examined up close: where it ranks in the citywide data, plus a transfer-corridor simulation of fixes.

## Findings so far
**SQ1: Where and when is crowding worst?** (`01_where_when_worst.ipynb`)
- Weekdays peak at **8:00 and 18:00**; weekends have no rush (Saturday peaks gently at 16:30, Sunday stays below "all seats taken").
- The worst spots are on **lines 2 and 7**, especially around **사당, 서초 and 방배** (line 2). Only 사당 (outer loop, 8:30) was in the Top 10 in all 8 snapshots.
- Two kinds of hotspot: crowded because **many board there** (가산디지털단지 at 6 PM) or because the train **arrives already full** (동대문, line 4).

**SQ2: Demand** (`02_demand.ipynb`)
- Two hours (8–9 AM and 6–7 PM) carry **~20% of the whole day's riders**; an even spread would be ~5% per hour.
- Homes and offices are in different places: home stations like 신림 and 서울대입구, work stations like 역삼, 강남, 을지로입구, 여의도 and 가산. **Line 7 picks up** the most people from home areas; **line 2 delivers** the most to office areas.
- Lines 8 and 4 are just as crowded with fewer commuters, so demand isn't the whole story. Capacity is next (SQ3).

**SQ3: Capacity** (`03_capacity.ipynb`)
- Two crowded lines, **two different problems**. Line 2 carries ~56,000 people/hour at its worst morning spot (**demand**). Line 8 is just as crowded (143%) while carrying only ~18,000 (**capacity**: 6-car trains every 4.5 min, a third of line 2's train space).
- → Different lines need different fixes: line 8 needs more train space, line 2 needs its demand spread out.

## Related research
Ideas from my own commute, connected to existing studies. Details in `thinking-log.md` → Research notes.

**Color lights above platform doors → "real-time crowding information" (RTCI)**
- Stockholm metro pilot (*Public Transport* journal): showing each car's crowding for the next train shifted ~4 percentage points of boarders away from the most crowded car. It works, but the effect is modest.
- Peftitsi, Jenelius & Cats (2022, *Transportation Research Part A*): a simulation where RTCI evens out crowding between cars; the benefit grows with demand, up to a point.
- Netherlands (NS/ProRail): a 180 m LED screen along the platform showing train position, cars, and where to board.
- Seoul metro study: 77% of riders choose a car on purpose, mostly to shorten their walk at the destination. Any display has to compete with this habit.
- Bottom line: a small but real effect (~4 points shifted in Stockholm). It works best when shown early and when crowding is uneven between cars. I'll test it in Part 2 at the worst stations found in Part 1.

**Chungmuro staircase → "bidirectional (counter-flow) pedestrian flow on stairs"**
- Fujiyama & Tyler (2009, *Environment and Planning B*): on stairs, people swerve at the start of a flight to avoid someone already coming the other way.
- *PLoS ONE* (2018): the capacity of two-way pedestrian streams depends on conflicts with the opposite flow and on people forming lanes.
- *Scientific Reports* (2024): "deadlocks" in two-way flow on stairs.

**Project foundation**
- Steffen & Hotchkiss (*Journal of Air Transport Management*): airplane boarding methods tested experimentally; the inspiration for testing boarding rules with simulation.

## Data (lines 1–8, Seoul Metro)
- [Crowding in 30-minute blocks](https://data.seoul.go.kr/dataList/OA-12928/S/1/datasetView.do) (data.seoul.go.kr)
- [Hourly boarding/alighting counts by station](https://data.seoul.go.kr/dataList/OA-12252/A/1/datasetView.do) (data.seoul.go.kr)
- [Train operations: gap between trains and train counts per line](https://data.seoul.go.kr/dataList/OA-13318/F/1/datasetView.do) (data.seoul.go.kr)
- [Transfer counts](https://data.seoul.go.kr/dataList/OA-12033/F/1/datasetView.do) and [transfer distances/times](https://data.seoul.go.kr/dataList/OA-13290/F/1/datasetView.do) (data.seoul.go.kr)
- Validation: [Seoul city crowding statistics](https://data.seoul.go.kr/dataList/DT201004I040014/S/2/datasetView.do)

Raw files aren't in this repo; download them from the links above. Cleaned data is in `data_clean/`.

## Files
- `thinking-log.md`: my questions, how I worked through them, and my decisions
- `00_setup_and_cleaning.ipynb`: Step 0, loading, cleaning, and validating the data
- `data_clean/`: cleaned data used by all later steps
- `01_where_when_worst.ipynb`: SQ1, where and when crowding is worst
- `02_demand.ipynb`: SQ2, rush-hour peak and home vs. work stations
- `03_capacity.ipynb`: SQ3, train space per line vs. crowding

## Tools
Google Colab (Python), Google Sheets, Tableau. AI-assisted with Claude.
