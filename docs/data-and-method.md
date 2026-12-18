# Data and method

## Plan: sub-questions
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

**Part 2: Test fixes** (4 tracks; how fixes were kept or dropped is in [`thinking-log.md`](../thinking-log.md) → Session 3)
- **A. Demand timing:** off-peak discount, staggered hours. First: share of peak trips that aren't commuting (trip-purpose data).
- **B. More space without buying trains:** extra runs (before/after test with comparison lines), no-seat cars (priority seats kept), space per person on platforms.
- **C. Inside the station:** per-car crowding information (RTCI, e.g. **color lights above platform doors**), platform guidance, stair and exit layout; transfer-door loads, then a door simulator.
- **D. 충무로 spotlight.**

## Spotlight case study
**Chungmuro (충무로) line 3 ↔ line 4 transfer:** one staircase with people going up and down at once. A bottleneck I experience on my own commute, examined up close: where it ranks in the citywide data, plus a transfer-corridor simulation of fixes.

## Data (lines 1–8, Seoul Metro)
- [Crowding in 30-minute blocks](https://data.seoul.go.kr/dataList/OA-12928/S/1/datasetView.do) (data.seoul.go.kr)
- [Hourly boarding/alighting counts by station](https://data.seoul.go.kr/dataList/OA-12252/A/1/datasetView.do) (data.seoul.go.kr)
- [Train operations: gap between trains and train counts per line](https://data.seoul.go.kr/dataList/OA-13318/F/1/datasetView.do) (data.seoul.go.kr)
- [Transfer counts](https://data.seoul.go.kr/dataList/OA-12033/F/1/datasetView.do) and [transfer distances/times](https://data.seoul.go.kr/dataList/OA-13290/F/1/datasetView.do) (data.seoul.go.kr)
- Validation: [Seoul city crowding statistics](https://data.seoul.go.kr/dataList/DT201004I040014/S/2/datasetView.do)

**Part 2 data**
- [수도권 생활이동 by trip purpose](https://data.seoul.go.kr/dataList/OA-22298/F/1/datasetView.do) (Seoul + KT; phone-based, all modes)
- [Station coordinates](https://www.data.go.kr/data/15099316/fileData.do) and [station areas](https://www.data.go.kr/data/15060120/fileData.do) (Seoul Metro)
- [Fast-transfer car/door info](https://www.data.go.kr/data/15151816/fileData.do) (국토교통부)
- [행정동 boundaries](https://github.com/vuski/admdongkor) (vuski/admdongkor)

Raw files aren't in this repo; download them from the links above. Cleaned data is in [`data_clean/`](../data_clean/) (Part 1) and [`data_clean_part2/`](../data_clean_part2/) (Part 2 summaries).

## Main caveats
- On/off counts come from ticket gates: both directions combined, all days, and people changing lines inside a station aren't counted.
- Crowding is measured on the train as it leaves a station, per direction, in 30-minute blocks (8 snapshots, Dec 2023 – Nov 2025).
- The train schedule is one snapshot (March 2024).
- Statistics show relationships, not proof of cause. Each notebook lists its own caveats next to the results.

← [Back to README](../README.md)
