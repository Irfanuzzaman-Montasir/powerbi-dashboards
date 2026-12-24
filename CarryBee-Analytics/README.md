# CarryBee — Operations & Delivery Performance Dashboard

An end-to-end **Power BI operational analytics** project evaluating last-mile delivery performance, hub utilization, workforce capacity, hold/return root causes, and unit delivery cost across CarryBee's 6 hubs and 3 clusters.

> **Reporting Period:** October 13–26, 2026 (2 weeks) &nbsp;|&nbsp; **Forecast Window:** October 27 – November 23, 2026 (4 weeks) &nbsp;|&nbsp; **Currency:** BDT  
> **Dashboard File:** [`carrybee_dashboard.pbix`](./carrybee_dashboard.pbix) &nbsp;|&nbsp; **Tool:** Power BI Desktop

---

## 🎯 Business Problem Solved

CarryBee management needed a single decision-ready dashboard to answer four core operational questions:

1. **Capacity & Utilization:** Which hubs are overloaded relative to the **85% utilization target**, and where is idle capacity sitting?
2. **Workforce Planning:** Given the 4-week volume forecast and operational transfer rules, **where should we transfer vs. hire agents** to minimize cost?
3. **Delivery Quality:** Why are holds and returns spiking at specific hubs, and **which issues are controllable (agent-side) vs. customer-side**?
4. **Unit Cost & ROI:** Which hub has the highest **cost per delivered order**, and which interventions pay back fastest?

---

## 📊 Dashboard Preview

### 1. Executive Overview
Tracks headline KPIs, daily order event trends, Week 1 vs. Week 2 hub utilization against the 85% target, and delivered vs. returned order volume by hub. Includes interactive **Hub**, **Cluster**, and **Date Range** filters.

![Executive Overview Dashboard](./Page%201.png)

**At-a-glance KPIs (Oct 13–26, 2026):**

| Total Orders | Delivered Orders | Total Event Logs | Total Holds | Total Returns | Return Rate | Active Agents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **22,789** | **21,078** *(92.5%)* | **51,190** | **3,042** | **1,475** | **6.47%** | **62** *(of 64)* |

---

### 2. Hub & Workforce Performance
Compares forecasted weekly order volume against available agent headcount (`238` target attempts/agent/week = `40/day × 7 days × 85% target`), highlights staffing gaps across the 4 forecast weeks, and benchmarks actual Week 2 agent productivity per hub.

![Hub & Workforce Performance Dashboard](./page%202.png)

---

### 3. Delivery Quality & Cost Analysis
Breaks down holds by hub and root-cause ownership (**agent-side vs. customer-side**), compares return volume across hubs, and tracks **Week 1 vs. Week 2 cost per delivered order (BDT)** to isolate margin leakage.

![Delivery Quality & Cost Analysis Dashboard](./page%203.png)

---

## 🔍 Key Findings

### Hub Performance Snapshot (Oct 13–26, 2026)

| Hub | Cluster | Active Agents | Total Orders | Return Rate | W1 Util. | W2 Util. | W2 Attempts / Agent | Total Holds | Agent-Side Holds | W1 → W2 Cost / Delivered (BDT) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Hillcrest** | B | 9 | 4,045 | 5.39% | 77.1% | **95.9%** 🔴 | **268** *(+30 vs cap)* | 343 | 73 *(21.3%)* | 31 → **28** |
| **Riverside** | B | 12 | 3,947 | 8.92% | 67.9% | **90.8%** 🔴 | **254** *(+16 vs cap)* | **1,501** | **969** *(64.6%)* | 53 → **46** |
| **Greenfield** | A | 10 | 4,106 | 4.19% | 68.8% | **88.6%** 🔴 | **248** *(+10 vs cap)* | 327 | 67 *(20.5%)* | 34 → **27** |
| **Westwood** | C | 9 | 3,649 | 3.95% | 74.2% | 80.4% | 225 | 270 | 54 *(20.0%)* | 31 → **29** |
| **Brookside** | C | 11 | 3,895 | **11.73%** ⚠️ | 65.7% | 71.5% | 200 | 357 | 99 *(27.7%)* | 40 → **38** |
| **Lakeview** | A | 11 | 3,147 | 4.19% | 53.5% | **56.2%** 🟢 | 157 *(-81 vs cap)* | 244 | 50 *(20.5%)* | 38 → **37** |

> *Utilization and weekly attempts per agent are based on the **25,595 field attempts** (excluding 25,595 `Assigned` events) divided by hub weekly raw capacity (`active agents × 40 attempts/day × 7 days`).*

### Headline Insights

- **3 of 6 hubs exceeded the 85% utilization target in Week 2:** Hillcrest (`95.9%`), Riverside (`90.8%`), and Greenfield (`88.6%`).
- **Severe hold concentration at Riverside:** Riverside alone drove **1,501 of 3,042 holds (49.3%)**, and **64.6% (969)** were **agent-side controllable holds** (`Late Dispatch`: 532, `Not Attempted`: 235, `Agent Time Shortage`: 202). In Week 2 alone, Riverside recorded **563 agent-side holds**.
- **Return-rate outlier at Brookside:** Brookside had the highest return rate at **11.73% (457 returns)** — accounting for **31.0%** of all returns across the network despite having far fewer holds than Riverside.
- **Direct failure costs hit 172,385 BDT in 2 weeks:** Holds cost **91,260 BDT** (`3,042 × 30 BDT`) and returns cost **81,125 BDT** (`1,475 × 55 BDT`).
- **Wide unit-cost spread:** Riverside's Week 2 cost per delivered order (**46 BDT**) is **70% higher** than Greenfield's (**27 BDT**).
- **2-agent forecast shortfall:** Peak forecast weeks (Nov 3–16) require **56 agents** overall, with specific hub deficits at **Greenfield (+1)** and **Hillcrest (+1)**. Lakeview has 4 surplus agents at only **56.2%** Week 2 utilization.

---

## 💡 Recommendations & Quantified Impact

All recommendations strictly follow the operational constraints defined in [`Datasets/rules.csv`](./Datasets/rules.csv) and unit rates in [`Datasets/costs.csv`](./Datasets/costs.csv).

| Priority | Action | Why (Data & Rule Check) | Est. One-Time Cost | Expected Impact / Savings |
| :---: | :--- | :--- | :---: | :--- |
| **1** | **Launch Hold Reduction Programme at Riverside** | **563** Week 2 agent-side holds; programme removes **50%** within 14 days | **15,000 BDT** | Cuts **~282 holds/week** (~**8,445 BDT/week** saved at W2 volume) → **~1.8-week payback** post-ramp |
| **2** | **Transfer 1 agent: Lakeview → Greenfield** | Both in **Cluster A**; Lakeview W2 util is **56.2%** (`< 75%` rule satisfied) | **2,000 BDT** | Closes Greenfield's +1 gap; saves **3,000 BDT** upfront vs. hiring and avoids added monthly salary |
| **3** | **Hire 1 new agent at Hillcrest** | **Cluster B** peer Riverside has 2 surplus forecast agents, but W2 util is **90.8%** (`≥ 75%` → transfer blocked) | **5,000 BDT** *(+ salary)* | Closes Hillcrest's +1 gap (note: 60% speed ramp in first 7 days) |
| **4** | **Audit Brookside return root causes** | Highest return rate (**11.73%**, 457 returns) while hold volume is modest (357) | Operational review | Reducing Brookside from 11.7% to ~5% saves **~260 returns / 2 weeks** (~**14,300 BDT**) |

---

## 🛠️ Tech Stack & Data Model

- **BI & Visualization:** Power BI Desktop (`carrybee_dashboard.pbix` — 3 interactive report pages)
- **Data Model Tables:** `orders`, `order_logs`, `agents`, `hubs`, `agent_salary`, `carrybee_staffing_forecast`
- **Key DAX Measures Implemented:**
  - *Utilization & Capacity:* `Week 1 Utilisation`, `Week 2 Utilisation`, `Target Utilisation`, `Weekly Capacity`, `Weekly Capacity per Agent`, `Week 2 Attempts per Agent`, `Net Additional Agents`
  - *Quality & Cost:* `Total Holds`, `Agent Side Holds`, `Customer Side Holds`, `Total Returns`, `Return Rate`, `Week 1 Cost per Delivered Order`, `Week 2 Cost per Delivered Order`

---

## 📂 Repository Structure

```text
CarryBee-Analytics/
├── carrybee_dashboard.pbix     # Interactive Power BI report (3 pages + data model)
├── Page 1.png                  # Screenshot: Executive Overview
├── page 2.png                  # Screenshot: Hub & Workforce Performance
├── page 3.png                  # Screenshot: Delivery Quality & Cost Analysis
├── README.md                   # Project documentation & insights
└── Datasets/
    ├── orders.csv              # 22,789 orders (hub, timestamp, status, COD, charge)
    ├── order_logs.csv          # 51,190 event logs (agent, status, hold reason, attempt #)
    ├── agents.csv              # 64 agents (hub, salary type, join date, active status)
    ├── hubs.csv                # 6 hubs mapped to 3 operational clusters
    ├── agent_salary.csv        # Fixed vs. Variable compensation structure
    ├── costs.csv               # Unit costs (hold, return, hire, transfer, programme)
    ├── rules.csv               # Capacity, utilization, ramp-up & transfer rules
    └── volume_forecast.csv     # 4-week expected order forecast by hub (Oct 27 – Nov 23)
```

---

## ▶️ How to Use

1. Download or clone this repository.
2. Open [`carrybee_dashboard.pbix`](./carrybee_dashboard.pbix) in **Power BI Desktop**.
3. If prompted to refresh data sources, point the CSV queries to your local `Datasets/` folder.
4. Use the **Hub**, **Cluster**, **Date Range**, and **Week Range** slicers to explore hub-level performance and staffing gaps.

---

## 📌 Notes & Data Scope

- Total order volume covers a **2-week operational window** (Oct 13–26, 2026) totaling **40.76M BDT** in COD value and **1.48M BDT** in delivery charges.
- `order_logs.csv` contains **51,190** total events (`25,595` `Assigned`, `21,078` `Delivered`, `3,042` `Hold`, `1,475` `Returned`); hold reasons are populated exclusively on `Hold` events (`3,042` non-blank rows), with zero missing values across all other columns.
- This is a synthetic operational analytics dataset built for portfolio demonstration and decision-support modeling.
