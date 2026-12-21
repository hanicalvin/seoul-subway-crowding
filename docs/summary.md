# In short

Rush hour on Seoul's subway is brutal. What's weird is that it's been decades, and everyone just seems to go along with it. So I asked: **what causes rush-hour crowding on Seoul's lines 1–8, and which fixes would cut it most for the least cost?**

**Where and when:** crowding is packed into **2 weekday hours** (8–9 AM, 6–7 PM) on a few corridors. The worst spot is **line 2, 사당→방배, ~150%**, which matches Seoul's own 2025 survey.

**Why (3 different problems):**
- **Line 2 is a demand problem.** About 4 in 5 trips arriving near line 2 at 8–9 AM are for work or school, so most riders can't change their timing.
- **Line 8 is a capacity problem.** It has too few trains, and it got worse after the 별내선 extension (Aug 2024).
- **Transfer stations are a flow problem.** Platforms aren't too small overall. People bunch at the doors facing the transfer stairs, and those doors slow the whole train.

**Fixes, cheapest first:**

| # | Fix | Effect found | Cost |
|---|---|---|---|
| 1 | Extra runs with spare trains | Line 4: about −25 points (measured) | Running costs only |
| 2 | Spreading people along the platform (per-car info, signs, stair layout) | 3–6 s faster per stop if 20% move | Small, but untested |
| 3 | Coordinating train arrivals at transfer bottlenecks (충무로) | Stair wait 24 → 10 s | A timetable change |
| 4 | Bigger off-peak discount | About −3 to −10 points on line 2 | ₩12–33억 a year |
| 5 | New trains | Right for line 8 | ₩75–150억 each |

**Limits:** most numbers are station averages or models, not per-car measurements. The 충무로 model rests on two guesses (stair width and how many people use it).

**Next:** per-car data (SKT API, on hold) and real stair measurements from Seoul Metro (e.g. through a 정보공개청구 request), plus testing one fix as a small pilot.

Details: [findings](findings.md) · [data and method](data-and-method.md) · [thinking log](../thinking-log.md)
