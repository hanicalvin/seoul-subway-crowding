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

### Open questions
- Is train-frequency data public? (needed for sub-question 3)
- Which simulator level for Part 2?
