# Feature definitions (Stage 6)

| Feature | Table | Definition | Used by |
|---|---|---|---|
| order_month | orders | First day of the order month | KPIs 1, 2, 4, 6 |
| order_value | orders | Sum of line_revenue, without tax and shipping; items with no computable revenue are left out | KPI 1, average order value |
| order_value_incomplete | orders | At least one item has no computable revenue (D8) | Dashboard limitation |
| promised_days | orders | Calendar days from order date to promised date | Are promises realistic? |
| handling_days | shipments | Days from order to shipped | KPI 7 |
| delivery_days, transit_days | shipments | Days from order or from shipped to delivered | Delivery story |
| days_vs_promise, days_late | shipments | Delivered date minus promised date in calendar days; early deliveries are 0 in days_late | KPI 3, average days late |
| is_late | shipments | Delivered date after promised date; only eligible shipments (D6) | KPI 3 |
| multiple_attempts | shipments | More than one delivery attempt | Experience question |
| delivery_month, shipped_month | shipments | First day of the delivered or shipped month | KPIs 3 and 7 by month |