Rule: every insight appears on one chart only. the Actions and note page summarises them and is the only place they repeat.

Status = Verified = re-checked on the cleaned data in python.
Raw = found on the raw files, not re_checked.

## Insights on the dashboard

| Page | Chart | Insight | Evidence | Decision it supports | Status |
|---|---|---|---|---|---|
| Overview | Promise vs arrival | Every shipping speed arrives later than it promises | Average promise 4.0 days, average gap 2.0 days | Set promises you can keep | Verified |
| Delivery | Late share by carrier | RapidRoute is the late carrier | 85.9% late vs about 76% for the others (77.7% overall) | Carrier review | Verified |
| Delivery | Packing uses the promise | Packing alone uses up the promise on fast speeds | Same Day 55%, Expedited 19%, Standard 0% | Look at packing time for fast speeds | Verified |
| Delivery | Promise what-if | A longer promise removes most lateness | +3 days: 77.7% to 23.4% late (+1: 61.1, +2: 41.7, +4: 10.4, +5: 3.6, +6: 1.0, +7: 0.3). Sales effect not tested. | Pilot longer promises | Verified |
| Delivery | Destination map | Remote states are later on the same promise | New Hampshire 72.2% to Wyoming and Alaska 89.0% late. Promise 4.0 to 4.1 days everywhere, arrival 5.7 to 7.0 days. | Promises by region | Verified |
| Sellers | Fulfilment slope | Seller Fulfilled is later at every speed | 83.1% vs 74.5% overall. Standard 77.2 vs 66.7, Expedited 96.6 vs 91.8, Same Day 98.8 vs 96.3 | Move volume or review seller shipping | Verified |
| Sellers | Declared vs actual handling | Declared handling days tell us nothing | Actual 1.08 to 1.10 days at every declared time (1, 2, 3, 4, 5, 7) | Stop using declared days | Verified |
| Sellers | Revenue tiers | A few sellers carry the revenue | Top 40 sellers 50.1%, next 183 30.0%, other 19.9% of net revenue. They are 3.3%, 15.3% and 81.4% of sellers. | Account managers for the top 40 | Verified |
| Sellers | Revenue per seller by category | Revenue per seller follows price level | Electronics $27,452 vs Grocery $4,468 (6.1x), on similar items per seller (203 vs 222) | Where to spend onboarding effort | Verified |
| Sellers | Card | Non-Active sellers still carry revenue | 7.1% of net revenue (about $974K): Closed 2.2%, Suspended 2.5%, Under Review 2.4% | Check seller status rules | Verified |
| Customer Experience | Tickets by issue | Late Delivery is the top ticket reason | 4,527 tickets (22.9%), next Return Request 2,422 | Delivery fix is also a support fix | Verified |
| Customer Experience | Return reasons | Most returns are preventable | 66.5% of returns and 66% of refund dollars cite damage, defects, wrong or missing items, not as described, or late arrival | Seller quality and packaging | Verified |
| Customer Experience | Open tickets by age | The ticket backlog is stale | 3,028 open or escalated (15.1%), 87.7% older than 90 days | Clean up, escalation rule | Verified |
| Customer Experience | Pending refunds by age | Refunds wait too long | 2,411 pending returns (20.1%), $157,953 pending, $136,194 (86.2%) older than 90 days | Clear the refund queue | Verified |


## Tested, no clear difference (notes only)

| Test | Result | Status |
|---|---|---|
| Lateness by parcel weight, size, order value, items per order, sellers per order | Spread at most 2.4 points | Raw |
| Order failure rate by seller type, fulfilment model, payment method, sale event | 9.7% to 10.3% | Raw |
| Return rate and rating by seller type | 4.6% to 4.7%, 4.12 to 4.13 | Verified |
| Seller return rate over time | Does not repeat (correlation -0.01), spread equals chance | Verified |
| Ticket priority vs resolution time | Urgent 12.5 h, High 12.5, Normal 12.4, Low 12.1 | Verified |
| CSAT vs resolution time | 3.92 to 4.02 across time bands | Raw |
| Late delivery vs returns, ratings, repeat buying | No clear link. Tickets per 100 orders drift from 11.3 to 11.9. | Verified (Stage 7) |


## Verified, not charted

- Origin state: late share 70.0% to 83.3% among origins with 1,500+ shipments,stable over time (correlation 0.89), holds inside each fulfilment model.Not charted beacuse the Power BI export does not include origin_state.
- Sale events: parcel ordered during a sale are about 83% late vs 77% otherwise(Raw)


## Data limits 

- Customer IDs are lopsidede: C0000001 has 16,369 orders and the top 10 IDs hold 32.9% of 178,963 orders. No customer-level claims are made.
- Review text is generic (8 sentences) and unrelated to the rating(raw).
- Tickets and return statuses are as recorded.
- Seller totals cover the whole period, so seller panels ignore month filters.
- The data is synthetic: results are associations, not causes.