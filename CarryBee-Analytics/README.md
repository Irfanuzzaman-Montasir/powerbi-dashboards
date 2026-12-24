# CarryBee Operations & Delivery Analytics

This Power BI project was completed as part of an online assessment for a Data Analyst position at CarryBee. It analyzes two weeks of delivery operations (October 13–26, 2026) and a four-week volume forecast (October 27 – November 23, 2026) across 6 hubs and 3 clusters.

Dashboard file: [`carrybee_dashboard.pbix`](./carrybee_dashboard.pbix)

## What I Solved

- Checked which hubs were operating above the 85% utilization target and where spare capacity existed.
- Built a four-week staffing plan based on forecast volume, agent capacity, and hub transfer rules.
- Separated agent-side holds from customer-side holds to find controllable failure points.
- Compared unit delivery costs across hubs and evaluated the cost and payback of each recommended action.

## Dashboards

### Executive Overview
Shows total orders, delivered orders, event logs, holds, returns, active agents, daily order trends, Week 1 vs. Week 2 hub utilization against the 85% target, and delivered vs. returned volume by hub. Includes hub, cluster, and date filters.

![Executive Overview](./Page%201.png)

### Hub & Workforce Performance
Compares forecasted weekly orders against active agents (`238` attempts/agent/week = `40/day × 7 days × 85% target`), shows staffing gaps across the four forecast weeks, and compares Week 2 actual attempts per agent against weekly capacity.

![Hub & Workforce Performance](./page%202.png)

### Delivery Quality & Cost Analysis
Breaks down holds by hub and reason type (agent-side vs. customer-side), shows return counts by hub, and compares Week 1 vs. Week 2 cost per delivered order in BDT.

![Delivery Quality & Cost Analysis](./page%203.png)

## Key Numbers (Oct 13–26, 2026)

- **Orders:** 22,789 total (21,078 delivered, 1,475 returned, 236 still on hold)
- **Return rate:** 6.47%
- **Event logs:** 51,190 rows (25,595 `Assigned` + 25,595 field attempts: `Delivered`, `Hold`, `Returned`)
- **Active agents:** 62 active (64 total; 35 fixed salary, 27 variable)
- **Direct hold and return costs:** 172,385 BDT over two weeks (3,042 holds × 30 BDT + 1,475 returns × 55 BDT)

| Hub | Cluster | Active Agents | Orders | Return Rate | W1 Util. | W2 Util. | W2 Attempts/Agent | Total Holds | Agent-Side Holds | W1 → W2 Cost/Delivered (BDT) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Hillcrest | B | 9 | 4,045 | 5.39% | 77.1% | 95.9% | 268 | 343 | 73 | 31 → 28 |
| Riverside | B | 12 | 3,947 | 8.92% | 67.9% | 90.8% | 254 | 1,501 | 969 | 53 → 46 |
| Greenfield | A | 10 | 4,106 | 4.19% | 68.8% | 88.6% | 248 | 327 | 67 | 34 → 27 |
| Westwood | C | 9 | 3,649 | 3.95% | 74.2% | 80.4% | 225 | 270 | 54 | 31 → 29 |
| Brookside | C | 11 | 3,895 | 11.73% | 65.7% | 71.5% | 200 | 357 | 99 | 40 → 38 |
| Lakeview | A | 11 | 3,147 | 4.19% | 53.5% | 56.2% | 157 | 244 | 50 | 38 → 37 |

## Findings & Recommendations

- **3 of 6 hubs went over 85% utilization in Week 2:** Hillcrest (95.9%), Riverside (90.8%), and Greenfield (88.6%).
- **Riverside accounted for nearly half of all holds:** 1,501 of 3,042 holds (49.3%), and 969 of those were agent-side (`Late Dispatch`: 532, `Not Attempted`: 235, `Agent Time Shortage`: 202). In Week 2 alone, Riverside had 563 agent-side holds, pushing its cost per delivered order to 46 BDT (compared to 27 BDT at Greenfield).
- **Brookside had the highest return rate:** 11.73% (457 returns), roughly double most other hubs despite average hold volume.

Based on the constraints in [`Datasets/rules.csv`](./Datasets/rules.csv) and unit rates in [`Datasets/costs.csv`](./Datasets/costs.csv):

1. **Start the hold reduction program at Riverside (15,000 BDT one-time):** Cuts 50% of agent-side holds within 14 days. At Week 2's rate of 563 agent-side holds, that removes about 282 holds/week (~8,445 BDT/week saved), paying back in roughly 1.8 weeks after reaching full effect.
2. **Transfer 1 agent from Lakeview to Greenfield (2,000 BDT one-time):** Both hubs are in Cluster A, and Lakeview's Week 2 utilization is 56.2% (below the 75% transfer threshold). This covers Greenfield's +1 forecast gap for 3,000 BDT less than hiring and avoids adding monthly salary.
3. **Hire 1 agent at Hillcrest (5,000 BDT one-time + salary):** Hillcrest is short by 1 agent in the forecast. Riverside has 2 surplus forecast agents in the same cluster (Cluster B), but its Week 2 utilization is 90.8%, so transferring out of Riverside is not allowed under the rules. New agents operate at 60% speed during their first 7 days.
4. **Review Brookside's return causes:** Reducing returns from 11.7% closer to 5% would prevent roughly 260 returns per two weeks (~14,300 BDT in direct return cost).

## Tools & Data Model

- **Tool:** Power BI Desktop
- **Tables used:** `orders`, `order_logs`, `agents`, `hubs`, `agent_salary`, `carrybee_staffing_forecast`
- **DAX measures:** `Week 1 Utilisation`, `Week 2 Utilisation`, `Target Utilisation`, `Weekly Capacity`, `Weekly Capacity per Agent`, `Week 2 Attempts per Agent`, `Net Additional Agents`, `Total Holds`, `Agent Side Holds`, `Customer Side Holds`, `Total Returns`, `Return Rate`, `Week 1 Cost per Delivered Order`, `Week 2 Cost per Delivered Order`
- **Data note:** Utilization and attempts per agent use the 25,595 actual field attempts (excluding `Assigned` log rows). `hold_reason` is filled only for `Hold` rows (3,042 records); all other columns have no missing values. This is synthetic assessment data.

## Repository Structure

```text
CarryBee-Analytics/
├── carrybee_dashboard.pbix
├── Page 1.png
├── page 2.png
├── page 3.png
├── README.md
└── Datasets/
    ├── orders.csv
    ├── order_logs.csv
    ├── agents.csv
    ├── hubs.csv
    ├── agent_salary.csv
    ├── costs.csv
    ├── rules.csv
    └── volume_forecast.csv
```

## How to Use

1. Clone or download the repository.
2. Open [`carrybee_dashboard.pbix`](./carrybee_dashboard.pbix) in Power BI Desktop.
3. If Power BI asks for data source paths on refresh, update them to point to the local `Datasets/` folder.
4. Use the hub, cluster, date range, and week range filters to inspect each view.
