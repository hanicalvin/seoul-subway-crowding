# Seoul Subway Crowding: Finding the Real Problem

**Status:** 🚧 In progress (Session 1: planning)

## Main Question
What are the main causes of rush-hour crowding on Seoul's subway, and which what-if fixes would reduce it most for the least cost?

## Framework: 3 causes of crowding
| Bucket | Meaning |
|---|---|
| Demand | Too many people traveling at the same time |
| Capacity | Not enough train space |
| Flow | People moving slowly through doors, stairs, and transfers |

## Sub-questions
**Part 1: Find the correct problem**
1. Where and when is crowding worst?
2. Demand: How sharp is the rush-hour peak?
3. Capacity: Are the most crowded spots the ones with fewer trains?
4. Flow: Which stations have the most people getting on and off at the same time?

**Part 2: Test fixes**

5. What-ifs: How much would each fix help, and roughly what would it cost? (scenario math + simulation inspired by the Steffen method)
   - Example fix: **color lights above platform doors** showing how full each arriving car is (여유/혼잡), so waiting passengers can spread out before the train arrives. See Related research.

## Spotlight case study
**Chungmuro (충무로) line 3 ↔ line 4 transfer:** one staircase with people going up and down at once. A bottleneck I experience on my own commute, examined up close: where it ranks in the citywide data, plus a transfer-corridor simulation of fixes.

## Related research
Ideas from my own commute, connected to existing studies. Details in `thinking-log.md` → Research notes.

**Color lights above platform doors → "real-time crowding information" (RTCI)**
- Stockholm metro pilot (*Public Transport* journal): showing each car's crowding for the next train shifted ~4 percentage points of boarders away from the most crowded car. It works, but the effect is modest.
- Peftitsi, Jenelius & Cats (2022, *Transportation Research Part A*): a simulation where RTCI evens out crowding between cars; the benefit grows with demand, up to a point.
- Netherlands (NS/ProRail): a 180 m LED screen along the platform showing train position, cars, and where to board.
- Seoul metro study: 77% of riders choose a car on purpose, mostly to shorten their walk at the destination. Any display has to compete with this habit.

**Chungmuro staircase → "bidirectional (counter-flow) pedestrian flow on stairs"**
- Fujiyama & Tyler (2009, *Environment and Planning B*): on stairs, people swerve at the start of a flight to avoid someone already coming the other way.
- *PLoS ONE* (2018): the capacity of two-way pedestrian streams depends on conflicts with the opposite flow and on people forming lanes.
- *Scientific Reports* (2024): "deadlocks" in two-way flow on stairs.

**Project foundation**
- Steffen & Hotchkiss (*Journal of Air Transport Management*): airplane boarding methods tested experimentally; the inspiration for testing boarding rules with simulation.

## Data (lines 1–8, Seoul Metro)
- Crowding in 30-minute blocks (data.seoul.go.kr)
- Hourly boarding/alighting counts by station (data.seoul.go.kr)
- Train operations: gap between trains and train counts per line (data.seoul.go.kr)
- Transfer counts, distances/times, and routes (data.seoul.go.kr / data.go.kr)

## Files
- `thinking-log.md`: my questions, how I worked through them, and my decisions
- One file per sub-question (coming)

## Tools
Google Colab (Python), Google Sheets, Tableau. AI-assisted with Claude.
