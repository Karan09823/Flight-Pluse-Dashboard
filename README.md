# ✈️ FlightPulse — Network Performance & Demand Intelligence Dashboard

An end-to-end Power BI dashboard analyzing airline network performance, booking behavior, and ancillary revenue — built to simulate how a network operations or commercial-strategy team would monitor and act on route-level flight data.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-blue)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📌 Problem Statement

Airlines operate on thin margins where small inefficiencies in punctuality, booking follow-through, and ancillary sales compound quickly across a network. This project simulates a scenario where a network performance team needs a single source of truth to answer three recurring business questions:

1. **Where in the network are we losing operational reliability** (delays, low OTP), and is it route-specific or aircraft-specific?
2. **Where are we losing confirmed revenue** before it's flown — through no-shows and cancellations — and which customer segments drive that risk?
3. **How much non-ticket (ancillary) revenue are we generating per passenger**, and which products/routes are underperforming?

FlightPulse consolidates flight operations, booking, and ancillary data into a single interactive Power BI model to answer these questions at both a network-wide and route-level granularity.

---

## 🎯 Objective

Build a multi-page, filterable Power BI dashboard that enables a network/commercial analyst to:
- Monitor on-time performance (OTP) and delay trends across routes, aircraft types, and time
- Quantify revenue leakage from no-shows and cancellations, segmented by loyalty tier and route type
- Track ancillary revenue performance by product, route, and passenger demographic
- Roll all of the above into a single Network Health Scorecard for leadership-level reporting

---

## 🗂️ Dataset Overview

| Attribute | Details |
|---|---|
| Domain | Airline network operations, booking, and ancillary revenue |
| Granularity | Per-flight / per-booking records |
| Total Flights Analyzed | 4,315 |
| Time Range | 12 months (Jan–Dec) |
| Key Dimensions | Route (Origin–Destination), Aircraft Type, Route Type (Domestic/International), Frequent Flyer Tier, Product Type, Cancellation Reason, Quarter/Month/Day of Week |
| Key Measures | On-Time Performance, Average Delay, No-Show Rate, Cancellation Rate, Booking Survival Rate, Revenue at Risk, Ancillary Revenue, Ancillary Per Passenger, Booking/Demand Conversion |

> Note: This is a self-sourced/simulated dataset used purely for analytical practice — figures represent modeled network behavior, not a real airline's operational data.

---

## 🧰 Tools & Techniques

- **Power BI Desktop** — data modeling, report design, interactivity
- **Power Query** — data cleaning, transformation, shaping fact/dimension tables
- **DAX** — 15+ custom measures (OTP %, delay averages, no-show/cancellation rates, booking survival rate, revenue at risk, ancillary per passenger, YoY/QoQ trend calculations)
- **Data Modeling** — star-schema design with a dedicated date table and route/aircraft dimension tables to support cross-filtering across all four report pages

---

## 📊 Dashboard Pages

### 1. Operations Overview
Tracks network-wide punctuality and delay performance.
- **4,315** total flights | **86.19%** on-time performance | **7.49 min** average delay
- Delay distribution by route and average delay by aircraft type, so operational issues can be isolated to a specific corridor or airframe rather than treated as a network-wide problem
- Monthly OTP vs. delay trend line to separate seasonal effects from structural ones
- Day-of-week × hour-of-day OTP heatmap to identify recurring operational pinch points (e.g., Saturday shows the widest OTP swing across the week, from 66.67% to 100%)

<img width="1311" height="737" alt="image" src="https://github.com/user-attachments/assets/c1df2cfb-2dbb-4247-bf2a-ab10b3e5860a" />


### 2. Demand Intelligence
Quantifies revenue at risk from bookings that never fly.
- **3.80%** no-show rate | **20.85%** cancellation rate | **69.84%** booking survival rate | **₹9.07 Cr (₹90.74M)** revenue at risk
- Loyalty Tier Risk table shows the **None/unregistered tier carries the highest revenue at risk (₹4.06 Cr)** despite a comparable cancellation rate to paid tiers — suggesting loyalty enrollment itself correlates with booking follow-through
- Cancellation Reasons breakdown: **"Found Cheaper Flight" (28.6%) and "Schedule Change" (21.6%)** are the two largest drivers — a signal that pricing competitiveness and schedule reliability, not just customer behavior, are contributing to lost bookings
- Route Risk Matrix (bubble chart) plots no-show rate against cancellation rate by route type, isolating which domestic vs. international routes are structurally riskier

<img width="1312" height="740" alt="image" src="https://github.com/user-attachments/assets/977b07e4-b32e-4737-ba48-4b2579cce170" />


### 3. Ancillary Revenue
Breaks down non-ticket revenue performance.
- **$21.52M** total ancillary revenue | **$770.37** ancillary revenue per passenger
- Extra Baggage and Seat Selection are the top two ancillary revenue contributors by product
- Ancillary spend segmentation by age group and loyalty tier shows **Young Adults (25–34) consistently outspend Youth (18–24) across every tier**, useful for targeting upsell campaigns
- Ancillary Network View (treemap) surfaces which specific routes over- or under-index on ancillary spend relative to network average — useful for route-level pricing/bundling decisions

<img width="1313" height="735" alt="image" src="https://github.com/user-attachments/assets/d1e2b0cf-9eaf-424a-b712-e5bdbffe2d8d" />


### 4. Network Health Scorecard
A consolidated, route-level view for leadership reporting — combining OTP, no-show rate, cancellation rate, demand conversion, and ancillary revenue per passenger into one conditional-formatted table, plus network-wide gauges and quarterly trend.

**Key takeaways surfaced on this page:**
- **DEL-CCU, DEL-PNQ, and DEL-HYD** are the weakest-performing routes — each combines below-average OTP with above-average cancellation/no-show rates, making them priority candidates for operational review
- No-show rates run higher on international routes than domestic, pointing to weaker booking commitment on long-haul segments
- Lower loyalty tiers (Silver/None) disproportionately drive cancellation rate and revenue at risk, reinforcing the Demand Intelligence finding that loyalty engagement correlates with booking reliability
- Baggage and seat selection remain the strongest non-ticket revenue contributors network-wide
- Quarterly operations show a clear seasonal pattern, with performance dipping in peak-travel quarters — indicating that demand surges are currently outpacing operational capacity rather than being absorbed by it

<img width="1316" height="742" alt="image" src="https://github.com/user-attachments/assets/a82adbae-cab9-4653-af19-5c13eb3f5469" />


---

## 🔑 Key Insights (Summary)

- Network-wide OTP of 86.19% is being pulled down by a small set of identifiable routes (DEL-CCU, DEL-PNQ, DEL-HYD), not evenly distributed delay — meaning targeted fixes could move the network average more efficiently than broad operational changes
- Nearly 1 in 4 bookings (20.85%) cancel before departure, with "found cheaper flight" and "schedule change" as leading causes — both addressable through pricing strategy and schedule communication rather than only customer-side interventions
- Loyalty tier engagement is a stronger predictor of booking follow-through than route type — a finding with direct implications for retention/CRM strategy
- Ancillary revenue per passenger ($770.37) is heavily concentrated in two products (baggage, seat selection), suggesting untapped upsell potential in lounge access, meal upgrades, and priority boarding

---

## 🧠 Skills Demonstrated

`Data Modeling` · `DAX` · `Power Query (ETL)` · `Business KPI Design` · `Root-Cause Style Analysis` · `Dashboard/UX Design` · `Cross-functional Reporting (Ops + Commercial + Revenue)`

---

## 📁 Repository Structure

```
FlightPulse-PowerBI-Dashboard/
│
├── FlightPulse.pbix              # Power BI report file
├── README.md                     # Project documentation (this file)
├── images/                       # Dashboard screenshots
│   ├── operations_overview.png
│   ├── demand_intelligence.png
│   ├── ancillary_revenue.png
│   └── network_health_scorecard.png
└── data/                         
```

---

## 🚀 How to Use

1. Clone this repository
2. Open `FlightPulse.pbix` in Power BI Desktop
3. Use the slicers on each page (Month, Route & Aircraft, Route Type, Loyalty Tier, Quarter) to explore the network at different levels of granularity

---

## 🔮 Future Improvements

- Add a predictive model (e.g., logistic regression) to flag high-risk bookings for cancellation before departure
- Incorporate weather and airport congestion data to explain delay variance by route
- Build a what-if parameter to simulate revenue impact of ancillary pricing changes

---

## 👤 Author

**Karan Kumar Sahu**
Data Analyst | SQL · Python · Power BI
