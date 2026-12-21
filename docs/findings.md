# Findings (Part 1)

**SQ1: Where and when is crowding worst?** ([`01_where_when_worst.ipynb`](../01_where_when_worst.ipynb))
- Weekdays peak at **8:00 and 18:00**; weekends have no rush (Saturday peaks gently at 16:30, Sunday stays below "all seats taken").
- The worst spots are on **lines 2 and 7**, especially around **사당, 서초 and 방배** (line 2). Only 사당 (outer loop, 8:30) was in the Top 10 in all 8 snapshots.
- Two kinds of hotspot: crowded because **many board there** (가산디지털단지 at 6 PM) or because the train **arrives already full** (동대문, line 4).
- Revisit (stability over 2 years): the pattern barely changes (typical station moves ~2 points between snapshots). Lines 2 and 7 are **steady** hotspots (사당, 방배, 서초, 중곡, 어린이대공원: crowded every time). Line 4 north (한성대입구, 성신여대입구, 혜화) is **jumpy** (~126–166% between snapshots), cause unknown.

**SQ2: Demand** ([`02_demand.ipynb`](../02_demand.ipynb))
- Two hours (8–9 AM and 6–7 PM) carry **~20% of the whole day's riders**; an even spread would be ~5% per hour.
- Homes and offices are in different places: home stations like 신림 and 서울대입구, work stations like 역삼, 강남, 을지로입구, 여의도 and 가산. **Line 7 picks up** the most people from home areas; **line 2 delivers** the most to office areas.
- Lines 8 and 4 are just as crowded with fewer commuters, so demand isn't the whole story. Capacity is next (SQ3).

**SQ3: Capacity** ([`03_capacity.ipynb`](../03_capacity.ipynb))
- Two crowded lines, **two different problems**. Line 2 carries ~56,000 people/hour at its worst morning spot (**demand**). Line 8 is just as crowded (143%) while carrying only ~18,000 (**capacity**: 6-car trains every 4.5 min, a third of line 2's train space).
- → Different lines need different fixes: line 8 needs more train space, line 2 needs its demand spread out.

**SQ4: Flow** ([`04_flow.ipynb`](../04_flow.ipynb))
- Flow problems are mostly at **different stations** from the crowding hotspots (correlation only +0.2, a weak link). The biggest two-way "swap" stations are 구로디지털단지, 잠실, 신도림 and 서울역.
- A few stations have **both** problems: line 8 (장지, 강동구청, 천호), 잠실 and 사당 → priority targets for Part 2.
- Using a dwell time model measured in Seoul (Kim et al. 2014), a few extra seconds at a line's slowest station costs up to **~1 train per hour** on the whole line (~1,300 places/hour on line 7). Speeding up one platform is a cheap way to add capacity.
- Line 8 has the longest stops (small trains → more people per door), linking back to SQ3.
- 충무로 looks ordinary at the ticket gates but has ~141,000 transfers a day (#8 of 73) through a 14-second walk. The official data assumes an empty staircase and can't see the up/down collision → needs the Part 2 simulation.

**Bridge: which cause matters most?** ([`05_bridge_diagnosis.ipynb`](../05_bridge_diagnosis.ipynb))
- A regression of 8 AM crowding on demand, capacity and flow. Station-level causes alone explained only **6%**. Adding **upstream load** (people already on the train from earlier stations), splitting riders by **where the jobs are**, and using a log version raised it to **37%**.
- **Demand carried in from upstream is the main cause of crowding, by far.** Removing it drops the model from 37% to 5%; removing capacity or flow barely changes it.
- Line 2's hotspots (사당, 방배, 서초) are clearly **demand**: trains arrive packed with riders from 신림 and 서울대입구 (matches SQ2).
- Limits: gate counts miss people transferring inside stations, so the model gets capacity backwards and under-predicts line 7 and 8 hotspots (line 8 gets many transfer riders at 잠실 and 천호). For capacity, SQ3's direct comparison is the evidence.

# Findings (Part 2: fixes, in progress)

Fixes are grouped into 4 tracks. Why some fixes were kept or dropped: [`thinking-log.md`](../thinking-log.md) → Session 3.

**A. Demand timing: how many morning riders could shift?** ([`06_part2_A_demand_timing.ipynb`](../06_part2_A_demand_timing.ipynb))
- At 8–9 AM, **~19%** of trips into line 2 neighbourhoods aren't for work or school (rest of Seoul: 27%). Line 2's peak is more locked-in than average.
- Realistic share that could shift: **~5–19%**. Singapore's free pre-peak travel moved ~7%, inside that range: an off-peak fix is plausible but not a big lever on its own.

**B. More space without buying trains** ([`07_part2_B_extra_runs.ipynb`](../07_part2_B_extra_runs.ipynb) · [`08_part2_B_space.ipynb`](../08_part2_B_space.ipynb))
- **Extra runs work.** Line 4's worst morning spots dropped **~25 points more** than comparison lines after extra runs (Jan + May 2024), with no new trains bought. The drop shows up at every busy line 4 spot, mostly the northern section heading south.
- The no-seat car (1 car of 1 train) is too small to show in station-level data; judging it needs per-car data (on hold).
- **Platforms aren't too small overall.** Spread over the whole platform, every platform grades A at 8 AM (tightest: 신림, ~5.5 m² per waiting person). The crush comes from **bunching**: if 신림's crowd uses ~12% of the platform, it falls to grade D.

**C. Inside the station: transfer doors** ([`09_part2_C_transfer_doors.ipynb`](../09_part2_C_transfer_doors.ipynb))
- At 사당, 교대, 충무로 and 신도림, the doors facing the transfer stairs carry **~6–20×** an average door's load → ~15–48 s of getting on/off vs 3–7 s. The slowest door sets the stop, so this is where trains lose time.
- **Door simulator:** if 20% of the transfer crowd boards 1–2 cars away, each stop gets **3–6 s shorter** (~1 s at 5%). If that station limits the line, that's about +0.5–0.9 trains/hour. ([`10_part2_C_door_simulator.ipynb`](../10_part2_C_door_simulator.ipynb))

**D. 충무로 spotlight**
- Line 4 → 3 transfer riders all aim for door 1 of car 5 or 7: the whole transfer crowd converges on a couple of doors.
- **Staircase model** ([`11_part2_D_chungmuro_stairs.ipynb`](../11_part2_D_chungmuro_stairs.ipynb)): when line 3 and 4 trains arrive within 20 s (8 of 24 per hour), the stair wait doubles. Coordinated arrivals cut the average wait from ~24 s to ~10 s; fixed half/half lanes make it worse; flexible lanes help a little. Stair width and usage are assumptions until measured.

**Costs** ([`12_part2_costs.ipynb`](../12_part2_costs.ipynb))
- Cheapest with a measured effect: **extra runs with spare trains** (no purchase). Cheap but unproven: guidance and flexible lanes. A bigger off-peak discount: ≈ ₩12–33억 a year on line 2 for a few crowding points. Most expensive: **new trains**, ~₩75–150억 each.

Sources for every number: [references.md](references.md). How the data was handled: [data-and-method.md](data-and-method.md).

← [Back to README](../README.md)
