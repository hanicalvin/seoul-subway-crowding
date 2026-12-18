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

## Spotlight case study
**Chungmuro (충무로) line 3 ↔ line 4 transfer:** one staircase with people going up and down at once. A bottleneck I experience on my own commute, examined up close: where it ranks in the citywide data, plus a transfer-corridor simulation of fixes.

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
