# References

Every number, formula and study used in this project. Notebooks also cite sources next to each formula.

**Data**
- Seoul Metro (서울교통공사) open data, data.seoul.go.kr: crowding in 30-minute blocks, hourly boarding/alighting by station, train operations, transfer counts, transfer distances/times (links in [data-and-method.md](data-and-method.md)).
- Seoul city crowding statistics (used to validate the cleaned data).
- Part 2: 수도권 생활이동 by trip purpose (Seoul Metropolitan Government + KT), data.seoul.go.kr OA-22298; Seoul Metro station coordinates, data.go.kr/data/15099316; Seoul Metro station areas (역사면적정보), data.go.kr/data/15060120; 국토교통부 fast-transfer info (철도역 빠른 환승 정보), data.go.kr/data/15151816; 행정동 boundaries, github.com/vuski/admdongkor (ver20250101).

**Standards and formulas**
- 100% crowding = 160 people per car (54 seats + 54 standing in the aisle + 52 by the doors): Seoul Metropolitan Government, 내 손안에 서울 (mediahub.seoul.go.kr/archives/1068157); YTN, 1 Nov 2023.
- Kim, J., Kim, M.S., Hong, J.S., Cho, Y.H., & Kim, T. (2014). 도시철도 열차 승하차시간 분석에 관한 연구 (An Analysis of Boarding and Alighting Times for Urban Railway Vehicles). *Journal of the Korean Society for Railway*, 17(3), 210–215. Eq. (8): T = 2.943·CGI + 1.175·P^0.8165 − 1.026.
- Transportation Research Board (2013). *Transit Capacity and Quality of Service Manual*, 3rd ed. (TCRP Report 165), ch. 3 and 8.
- Ortúzar, J. de D. & Willumsen, L.G. *Modelling Transport*. Wiley. (Gravity-style trip distribution; the idea behind the "where the jobs are" direction split, which is my own simplified assumption.)
- Railway stairway flow (~38 people/min/m measured maximum): *Transactions on Transport Sciences* (2026), tots.upol.cz.
- Angrist, J. & Pischke, J.-S. (2009). *Mostly Harmless Econometrics*, ch. 5. (Difference-in-differences.)
- Transportation Research Board. *Highway Capacity Manual* (pedestrian level of service for queuing areas, based on Fruin, J. (1971), *Pedestrian Planning and Design*).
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

**Part 2 sources (policy and news)**
- Singapore free pre-peak travel: LTA via Railway Gazette (2015, 7–8% peak reduction); LTA news release, 4 Mar 2026 (8% of NEL commuters shifted).
- Seoul 조조할인: Seoul Metropolitan Government (news.seoul.go.kr/traffic/archives/32309; mediahub.seoul.go.kr/archives/925370).
- Seoul extra runs timeline and line 8 measures: news.seoul.go.kr/traffic/archives/20267; line 4 186 → 166 → 145%: mediahub.seoul.go.kr/archives/2010746.
- No-seat car pilots: mediahub.seoul.go.kr/archives/2009978 (line 4); 한경 Business, 15 May 2024 (line 7).
- Costs: price per car by order batch, news.seoul.go.kr/traffic/archives/20267 (2025-03-19); fares ₩1,550 / early-bird ₩1,240 (Segye Ilbo, 28 Apr 2025); arrival-display fix ₩2.37억 for 634 cars (Yonhap, 6 May 2025).
- 충무로 layout and commuter account: itwiki.kr; Segye Ilbo, 12 Feb 2024.
- 별내선 opening (10 Aug 2024): news.seoul.go.kr/citybuild/archives/524420.
- Per-car crowding: SK Telecom newsroom (news.sktelecom.com/138970); SK open API "지하철 혼잡도" (transit.tmapmobility.com/docs/puzzle/car).

← [Back to README](../README.md)
