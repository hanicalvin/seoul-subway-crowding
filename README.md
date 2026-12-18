# Seoul Subway Crowding: Finding the Real Problem

**Status:** 🚧 In progress (Part 1 done: Step 0, SQ1–SQ4 and the Bridge)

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
   - Revisit: how stable is each hotspot over the 8 snapshots (standard deviation)?
2. Demand: How sharp is the rush-hour peak, and who travels from where to where?
   - 2a: Home vs. work stations (morning ratio of people getting off to people getting on)
   - 2b: Who lives where (one-room areas vs. apartment areas) and where they commute (needs start-to-destination trip data, which Seoul publishes)
3. Capacity: Are the most crowded spots the ones with fewer trains?
4. Flow: Which stations have the most people getting on and off at the same time?
   - Clash score (people getting on and off at once) and flow risk (clash × train already crowded)
   - Dwell time model: how long trains stop at each station (Seoul-measured model if verified, otherwise Boston model, labelled)
   - Line capacity: extra stop time → fewer trains per hour on the whole line
   - Correlation: do high-clash stations also have high crowding?
   - Transfer stations and the 충무로 spotlight ranking

**Bridge: diagnosis table**: multiple regression of crowding on demand, capacity and flow → which cause matters most where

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
- Revisit (stability over 2 years): the pattern barely changes (typical station moves ~2 points between snapshots). Lines 2 and 7 are **steady** hotspots (사당, 방배, 서초, 중곡, 어린이대공원: crowded every time). Line 4 north (한성대입구, 성신여대입구, 혜화) is **jumpy** (~126–166% between snapshots), cause unknown.

**SQ2: Demand** (`02_demand.ipynb`)
- Two hours (8–9 AM and 6–7 PM) carry **~20% of the whole day's riders**; an even spread would be ~5% per hour.
- Homes and offices are in different places: home stations like 신림 and 서울대입구, work stations like 역삼, 강남, 을지로입구, 여의도 and 가산. **Line 7 picks up** the most people from home areas; **line 2 delivers** the most to office areas.
- Lines 8 and 4 are just as crowded with fewer commuters, so demand isn't the whole story. Capacity is next (SQ3).

**SQ3: Capacity** (`03_capacity.ipynb`)
- Two crowded lines, **two different problems**. Line 2 carries ~56,000 people/hour at its worst morning spot (**demand**). Line 8 is just as crowded (143%) while carrying only ~18,000 (**capacity**: 6-car trains every 4.5 min, a third of line 2's train space).
- → Different lines need different fixes: line 8 needs more train space, line 2 needs its demand spread out.

**SQ4: Flow** (`04_flow.ipynb`)
- Flow problems are mostly at **different stations** from the crowding hotspots (correlation only +0.2, a weak link). The biggest two-way "swap" stations are 구로디지털단지, 잠실, 신도림 and 서울역.
- A few stations have **both** problems: line 8 (장지, 강동구청, 천호), 잠실 and 사당 → priority targets for Part 2.
- Using a dwell time model measured in Seoul (Kim et al. 2014), a few extra seconds at a line's slowest station costs up to **~1 train per hour** on the whole line (~1,300 places/hour on line 7). Speeding up one platform is a cheap way to add capacity.
- Line 8 has the longest stops (small trains → more people per door), linking back to SQ3.
- 충무로 looks ordinary at the ticket gates but has ~141,000 transfers a day (#8 of 73) through a 14-second walk. The official data assumes an empty staircase and can't see the up/down collision → needs the Part 2 simulation.

**Bridge: which cause matters most?** (`05_bridge_diagnosis.ipynb`)
- A regression of 8 AM crowding on demand, capacity and flow. Station-level causes alone explained only **6%**. Adding **upstream load** (people already on the train from earlier stations), splitting riders by **where the jobs are**, and using a log version raised it to **37%**.
- **Demand carried in from upstream is the main cause of crowding, by far.** Removing it drops the model from 37% to 5%; removing capacity or flow barely changes it.
- Line 2's hotspots (사당, 방배, 서초) are clearly **demand**: trains arrive packed with riders from 신림 and 서울대입구 (matches SQ2).
- Limits: gate counts miss people transferring inside stations, so the model gets capacity backwards and under-predicts line 7 and 8 hotspots (line 8 gets many transfer riders at 잠실 and 천호). For capacity, SQ3's direct comparison is the evidence.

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

**Dwell time and door flow (SQ4)**
- Kim et al. (2014, *Journal of the Korean Society for Railway*): a get-on/off time model measured on Seoul line 2 and the Bundang line. Foreign models don't fit because Korean riders get on and off at the same time. Used in SQ4.
- Lin & Wilson (1992) and Puong (2000): the classic dwell time models from Boston; stop time depends on people getting off, getting on, and people already on board.
- Fang et al. (2019, UCL): a stop has three parts (getting on/off, doors, safety check), and the slowest door sets the stop for the whole train.
- *Transit Capacity and Quality of Service Manual* (TCRP Report 165): longer stops → bigger gap between trains → fewer trains per hour.
- Seriani, Fernandez, Luangboriboon & Fujiyama (2019, *Journal of Advanced Transportation*): lab experiments on two-way flow at train doors; flow drops once the train passes ~4 people per m².
- Seoul Metro "4-line queueing" campaign (2004): at 60 busy stations, waiting in four lines instead of two to reduce platform crowding and delays. A fix idea for Part 2.

**Project foundation**
- Steffen & Hotchkiss (*Journal of Air Transport Management*): airplane boarding methods tested experimentally; the inspiration for testing boarding rules with simulation.

## Data (lines 1–8, Seoul Metro)
- [Crowding in 30-minute blocks](https://data.seoul.go.kr/dataList/OA-12928/S/1/datasetView.do) (data.seoul.go.kr)
- [Hourly boarding/alighting counts by station](https://data.seoul.go.kr/dataList/OA-12252/A/1/datasetView.do) (data.seoul.go.kr)
- [Train operations: gap between trains and train counts per line](https://data.seoul.go.kr/dataList/OA-13318/F/1/datasetView.do) (data.seoul.go.kr)
- [Transfer counts](https://data.seoul.go.kr/dataList/OA-12033/F/1/datasetView.do) and [transfer distances/times](https://data.seoul.go.kr/dataList/OA-13290/F/1/datasetView.do) (data.seoul.go.kr)
- Validation: [Seoul city crowding statistics](https://data.seoul.go.kr/dataList/DT201004I040014/S/2/datasetView.do)

Raw files aren't in this repo; download them from the links above. Cleaned data is in `data_clean/`.


## References
Every number, formula and study used in this project. Notebooks also cite sources next to each formula.

**Data**
- Seoul Metro (서울교통공사) open data, data.seoul.go.kr: crowding in 30-minute blocks, hourly boarding/alighting by station, train operations, transfer counts, transfer distances/times (links in the Data section).
- Seoul city crowding statistics (used to validate the cleaned data).

**Standards and formulas**
- 100% crowding = 160 people per car (54 seats + 54 standing in the aisle + 52 by the doors): Seoul Metropolitan Government, 내 손안에 서울 (mediahub.seoul.go.kr/archives/1068157); YTN, 1 Nov 2023.
- Kim, J., Kim, M.S., Hong, J.S., Cho, Y.H., & Kim, T. (2014). 도시철도 열차 승하차시간 분석에 관한 연구 (An Analysis of Boarding and Alighting Times for Urban Railway Vehicles). *Journal of the Korean Society for Railway*, 17(3), 210–215. Eq. (8): T = 2.943·CGI + 1.175·P^0.8165 − 1.026.
- Transportation Research Board (2013). *Transit Capacity and Quality of Service Manual*, 3rd ed. (TCRP Report 165), ch. 3 and 8.
- Ortúzar, J. de D. & Willumsen, L.G. *Modelling Transport*. Wiley. (Gravity-style trip distribution; the idea behind the "where the jobs are" direction split, which is my own simplified assumption.)
- Seabold, S. & Perktold, J. (2010). statsmodels: Econometric and Statistical Modeling with Python. *Proceedings of the 9th Python in Science Conference*. (Regression tool.)

**Studies**
- Fang, J. et al. (2019). Modelling Passenger Distribution on Metro Platforms Based on Passengers' Choices for Boarding Cars. UTSG, University College London.
- Fujiyama, T. & Tyler, N. (2009). *Environment and Planning B*. (Bidirectional pedestrian flow on stairs.)
- Lin, T. & Wilson, N. (1992). Dwell time model for light rail, Boston.
- Peftitsi, S., Jenelius, E. & Cats, O. (2022). *Transportation Research Part A*, 166. (Real-time crowding information, simulation.)
- Puong, A. (2000). *Dwell Time Model and Analysis for the MBTA Red Line*. MIT.
- Seriani, S., Fernandez, R., Luangboriboon, N. & Fujiyama, T. (2019). Exploring the Effect of Boarding and Alighting Ratio on Passengers' Behaviour at Metro Stations by Laboratory Experiments. *Journal of Advanced Transportation*.
- Steffen, J. & Hotchkiss, J. *Journal of Air Transport Management*. (Airplane boarding experiments.)
- Zhang, Y., Jenelius, E. & Kottenhoff, K. (2017). *Public Transport*, 9(3). (Stockholm real-time crowding information pilot.)
- *PLoS ONE* (2018) and *Scientific Reports* (2024): two-way pedestrian flow capacity and deadlocks on stairs.
- Seoul Metro / 내 손안에 서울 (2004): "4열 승차대기" (4-line queueing) campaign.
- Segye Ilbo (Feb 2024): commuter account of 충무로 transfer crowding.
- NS/ProRail (Netherlands): platform screen showing train position and where to board.

## Files
- `thinking-log.md`: my questions, how I worked through them, and my decisions
- `00_setup_and_cleaning.ipynb`: Step 0, loading, cleaning, and validating the data
- `data_clean/`: cleaned data used by all later steps
- `01_where_when_worst.ipynb`: SQ1, where and when crowding is worst (+ Step 6: hotspot stability)
- `02_demand.ipynb`: SQ2, rush-hour peak and home vs. work stations
- `03_capacity.ipynb`: SQ3, train space per line vs. crowding
- `04_flow.ipynb`: SQ4, getting on/off, dwell time, line capacity, transfers, 충무로 ranking
- `05_bridge_diagnosis.ipynb`: Bridge, regression ranking demand vs. capacity vs. flow, plus the diagnosis table

## Tools
Google Colab (Python), Google Sheets, Tableau. AI-assisted with Claude.
