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

**Project foundation**
- Steffen & Hotchkiss (*Journal of Air Transport Management*): airplane boarding methods tested experimentally; the inspiration for testing boarding rules with simulation.

← [Back to README](../README.md)
