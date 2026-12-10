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
| total_orders, completed_orders, failed_orders | customers | Order counts by status group; orders with a blank customer are excluded | Customer KPIs |
| total_order_value, avg_order_value | customers | Sum and average of order_value of completed orders, before refunds | Customer value |
| is_buyer, is_repeat_buyer | customers | 1+ and 2+ completed orders (KPI 8) | KPI 8 |
| repeat_eligible | customers | First order at least 90 days before 31 Oct 2026 (D12) | KPI 8 denominator |
| first_order_delivery | customers | Late, On time or Not judged for the first completed order | Experience question |
| order_segment, value_segment | customers | Frequency groups, and thirds of buyers by total value (relative) | Segments |
| first_order_before_signup | customers | First order dated before signup; flagged, not changed | Data limitation |
| item_order_status, item_order_month | order_items | Status group and month of the item's order | Slices of KPIs 1 and 4 |
| category | order_items | Product category; missing stays missing | KPIs by category |
| is_returned, return_reason, return_status | order_items | From the return record, one return per item | KPI 4, returns question |
| refund_countable_amount, net_line_revenue | order_items | Countable refund (D8); line_revenue minus refund | KPI 1 |
| order_is_late, order_handling_days | order_items | Delivery result and handling days of the item's order | KPI 3 and 7 slices |
| items_sold, completed_orders, gross/net revenue, refund_amount | sellers | From completed orders (D1) | Seller scorecard |
| return_rate | sellers | Returned items / items sold | KPI 4 |
| on_time_rate | sellers | 1 - late / judged, once per seller and order (D14) | KPI 3 |
| avg_rating, review_count, low_rating_share | sellers | Ratings only; low means 1 or 2 stars | KPI 5 |
| handling_gap_days | sellers | Average handling days minus declared days | KPI 7 |
| revenue_share, revenue_rank, revenue_cum_share | sellers | Share, rank and running share of net revenue | Concentration question |
| low_volume | sellers | Fewer than 30 completed orders (D13) | Honest ranking |

D12: the repeat rate counts only buyers whose first order is at least 90 days old at 31 Oct 2026; cohorts use the first order month, not the signup month.

D13: sellers with fewer than 30 completed orders are shown but flagged.

D14: an order with two sellers counts once for each seller in on-time and handling results.