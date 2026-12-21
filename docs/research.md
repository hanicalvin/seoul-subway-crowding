# Related research

Ideas from my own commute, connected to existing studies. Details in [`thinking-log.md`](../thinking-log.md) → Research notes. Full citations: [references.md](references.md).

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

**Off-peak pricing (Track A)**
- Singapore free pre-peak MRT travel (2013): ~7–8% fewer riders in the 8–9 AM peak, stable after two years.
- Singapore North East Line free morning off-peak rides (Dec 2025): ~8% of commuters shifted out of 7:30–9 AM.
- Seoul 조조할인 (since 2015): 20% off before 6:30 AM; ~2% of riders used it in its first 100 days.

**Extra runs and no-seat cars in Seoul (Track B)**
- Extra peak runs with spare trains: lines 2/3/5 (Apr 2023), lines 4 and 7 (Oct 2023), line 4 (Jan 2024), lines 4 and 7 (May 2024), line 2 (Mar 2025). Seoul Metro reports line 4 crowding 186% → 166% → 145%.
- No-seat car pilots: line 4 (Jan 2024) and line 7 (May 2024), 1 car of 1 train each, priority seats kept.

**Pedestrian level of service (Track B)**
- Highway Capacity Manual / Fruin: waiting areas graded A–F by space per person (A > 1.2 m², F ≤ 0.19 m²).

**Per-car crowding data (Track C)**
- Seoul Metro + SKT per-car crowding in the 또타 and TMAP apps (real-time on line 2), 4 levels: 여유 ≤ 80%, 보통 80–130%, 주의 130–150%, 혼잡 ≥ 150%. Seoul says the 4-colour app display reduced variation between time slots by ~30%; that's their claim about the app, not a test of platform lights.
- SK open API "지하철 혼잡도" sells per-car crowding by station, weekday and hour (on hold: account issue).

**Project foundation**
- Steffen & Hotchkiss (*Journal of Air Transport Management*): airplane boarding methods tested experimentally; the inspiration for testing boarding rules with simulation.

← [Back to README](../README.md)
