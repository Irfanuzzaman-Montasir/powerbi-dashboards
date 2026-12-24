# Power BI Dashboards

A collection of Power BI dashboard projects analyzing real-world and assessment datasets.

## Projects

### [CarryBee Operations & Delivery Analytics](./CarryBee-Analytics)

Built as part of an online assessment for a Data Analyst position at CarryBee. The report reviews two weeks of delivery operations (October 13–26, 2026) and a four-week volume forecast across 6 hubs and 3 clusters to track utilization, staffing gaps, agent-side vs. customer-side holds, returns, and cost per delivered order.

- **Key metrics:** 22,789 orders, 92.5% delivered, 6.47% return rate, 3,042 holds, 62 active agents
- **Files:** Power BI report (`carrybee_dashboard.pbix`), 8 CSV datasets, and full analysis in [`CarryBee-Analytics/README.md`](./CarryBee-Analytics/README.md)

| Executive Overview | Hub & Workforce Performance | Delivery Quality & Cost Analysis |
| :---: | :---: | :---: |
| ![Executive Overview](./CarryBee-Analytics/Page%201.png) | ![Hub & Workforce Performance](./CarryBee-Analytics/page%202.png) | ![Delivery Quality & Cost Analysis](./CarryBee-Analytics/page%203.png) |

## Repository Structure

```text
powerbi-dashboards/
├── README.md
└── CarryBee-Analytics/
    ├── carrybee_dashboard.pbix
    ├── Page 1.png
    ├── page 2.png
    ├── page 3.png
    ├── README.md
    └── Datasets/
        ├── agents.csv
        ├── agent_salary.csv
        ├── costs.csv
        ├── hubs.csv
        ├── orders.csv
        ├── order_logs.csv
        ├── rules.csv
        └── volume_forecast.csv
```

## How to Use

1. Clone this repository:
   ```bash
   git clone https://github.com/Irfanuzzaman-Montasir/powerbi-dashboards.git
   ```
2. Open any project's `.pbix` file in **Power BI Desktop**.
3. If prompted when refreshing data, update the CSV file paths to match the `Datasets/` folder on your machine.
4. Read the project folder's `README.md` for background, findings, and recommendations.
