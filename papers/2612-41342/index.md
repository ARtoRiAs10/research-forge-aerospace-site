# The Operational Value of Learned Traffic Information in Electric Vehicle Routing and Recharging

- Paper: [2612.41342](https://arxiv.org/abs/2612.41342v1)
- Authors: Golman Rahmanifar, Mostafa Mohammadi, Tom Van Woensel, Magnus Stalhane, Natalia Isaenko, Gaetano Fusco, Chiara Colombaroni
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Traffic uncertainty poses a particular challenge for electric vehicle routing, where travel-time fluctuations interact with customer time windows, battery constraints, and recharging operations. Historical traffic data can improve routing reliability, but richer traffic representations do not necessarily lead to better operational decisions. This paper investigates which characteristics of traffic uncertainty are worth learning and how their operational value depends on the flexibility of routing decisions and the stage at which traffic information is incorporated into the planning process. Using floating-car data from a real urban road network, we learn time-dependent travel-time patterns, their variability, and correlations between travel-time fluctuations across roads. We incorporate this information into a learning-enhanced adaptive large neighborhood search (ALNS) that optimizes vehicle routes, charging-station visits, and departure times, and further investigate physical path selection between consecutive stops. Reliability is assessed through customer lateness and route infeasibility. Out-of-sample evaluation on seven unseen traffic days shows that learned uncertainty reduces the infeasible-route rate from 9.56% to 2.02%, compared with mean-based planning with optimized departure times. When vehicle routes are held fixed, selecting road-network paths between consecutive stops independently based on historical mean costs reduces travel costs but increases battery-related route infeasibility. In contrast, route-aware path selection reduces penalized operational loss by 4.8% relative to the free-flow shortest-path baseline. Additional same-day traffic information provides only limited further improvements. The results highlight that the operational value of traffic learning depends not only on what is learned, but also on how that information is used in routing decisions.

## Summary (pipeline, original wording)

_No summary generated._
