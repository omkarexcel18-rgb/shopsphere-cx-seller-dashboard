# ShopSphere: Customer Experience & Seller Performance

**Project Brief** · Status: Draft (Stage 1) · Type: Portfolio project (data analysis and dashboard)

> **Contents:**
> [1. Business question](#1-business-question) ·
> [2. Stakeholders](#2-stakeholders) ·
> [3. KPIs](#3-kpis) ·
> [4. Questions the dashboard must answer](#4-questions-the-dashboard-must-answer) ·
> [5. Assumptions and limits](#5-assumptions-and-limits) ·
> [6. Claims to verify in Stage 3](#6-claims-to-verify-in-stage-3)

---

## 1. Business question

ShopSphere is an online marketplace where independent sellers (about 1,200, *to be confirmed from data*) sell to customers across several product categories (about nine, *to be confirmed from data*). Orders are delivered by several carriers (about six, *to be confirmed from data*).

**Where is the customer experience weakest (delivery, returns or support), and which sellers, carriers, categories and customer segments are associated with it?**

The answer should help the business decide what to fix first to protect revenue and repeat purchases.

---

## 2. Stakeholders

| Stakeholder | Decision they need to make |
|---|---|
| **Head of Customer Experience** | Which customer problems to fix first (late deliveries, returns or support issues), and where to put support effort. |
| **Seller Operations Manager** | Which sellers to reward, coach, put under review or suspend, and which seller rules (handling time, fulfilment model) to tighten. |
| **Logistics & Fulfilment Manager** | Which carriers and shipping speeds to keep, renegotiate or replace, and whether the delivery promises shown at checkout are realistic. |

---

## 3. KPIs

> **Note:** Field names in the formulas are provisional until Stage 2 (loading and inspecting the tables). Some KPIs may change once the real columns are confirmed.

**Definition:** a *completed order* is any order whose status is not Cancelled or Payment Failed.

| # | KPI | Plain words | Formula | Slice by |
|---|---|---|---|---|
| 1 | **Net Revenue** | Money the business keeps from items sold: sales after discounts, minus refunds paid out, leaving out orders that were cancelled or failed to pay. | `SUM(quantity × unit_price − discount_amount)` for completed orders, minus `SUM(refund_amount)` for refunded returns | Month, category, seller, sale event, ship-to state |
| 2 | **Order Failure Rate** | Share of orders that never reach the customer because they were cancelled or the payment failed. | `COUNT(orders with status Cancelled or Payment Failed) ÷ COUNT(all orders)` | Month, payment method, order channel, sale event, coupon |
| 3 | **On-Time Delivery Rate** | Share of delivered orders that arrived on or before the promised date. | `COUNT(delivered shipments where delivered date ≤ promised_delivery_date) ÷ COUNT(delivered shipments)` | Carrier, shipping speed, seller, fulfilment model, ship-to state, month |
| 4 | **Return Rate** | Share of items sold that customers sent back. *(To confirm in Stage 3: whether returns are recorded per item or per order.)* | `COUNT(returns on items from completed orders) ÷ COUNT(items from completed orders)` | Category, seller, return reason, seller type, month |
| 5 | **Average Review Rating** | How satisfied reviewers are, on a 1 to 5 scale. Covers only customers who chose to write a review. | `AVG(rating)` | Category, seller, carrier, late vs on-time delivery, month |
| 6 | **Support Tickets per 100 Orders** | How often an order is followed by a customer complaint or question. | `COUNT(tickets) ÷ COUNT(all orders) × 100` | Issue type, channel, priority, carrier, category, month |
| 7 | **Seller Handling Gap (days)** | How much longer (or shorter) a seller takes to ship than the handling time they declared. | `AVG(shipped_datetime − order_datetime, in days) − declared_handling_days`, calculated per seller | Seller, seller type, fulfilment model, primary category, account status |
| 8 | **Repeat Customer Rate** | Share of buying customers who ordered more than once. | `COUNT(customers with 2 or more completed orders) ÷ COUNT(customers with 1 or more completed orders)` | Membership tier, acquisition channel, preferred device, first-order delivery outcome |

**Supporting measures** used inside the questions: Average Order Value, Average Days Late, Refund Amount, Average Ticket Resolution Hours, Average CSAT Score.

### Definition decisions

Each decision below is documented so that two analysts building the dashboard get the same numbers.

1. **Net Revenue and refunds.** Headline revenue is shown *after* refunds. A manager wants the money the business actually keeps, and revenue before refunds would overstate it for categories or sellers with many returns. Revenue before refunds stays available as a supporting measure. Only returns with a Refunded status count as refunds; the exact status values are confirmed in Stage 3.

2. **Return Rate.** The formula assumes one return record per item sold. This is marked *to confirm*, and the formula changes if returns turn out to be recorded per order.

3. **Repeat Customer Rate.** Customers who joined recently have had less time to order again, so including them understates the rate and makes recent cohorts look worse than they are. To compare fairly, only customers whose first order is at least a fixed number of days old (for example 90 days) are counted, or customers are grouped by signup month.

4. **Average Review Rating.** Reviewers are a self-selected group. See the limitation in [section 5](#5-assumptions-and-limits).

5. **Date used for "Month".** Each KPI uses the date of the event it measures, so it reads the way a manager would report it.

   | KPI | Date used | Reason |
   |---|---|---|
   | Net Revenue, Order Failure Rate, Return Rate, Tickets per 100 Orders | Order date | Keeps returns, refunds and tickets next to the sales they belong to, so the numerator and denominator come from the same group of orders. |
   | On-Time Delivery Rate | Delivered date | A delivery result only exists once the parcel arrives, and logistics teams report "how did we do in March" by arrivals in March. |
   | Average Review Rating | Review date | That is when the customer expressed the opinion. |
   | Seller Handling Gap | Shipped date | That is when the seller's handling is complete. |

   Returns, tickets and reviews arrive weeks after a sale, so the most recent months will look better than they really are. Recent months are marked as incomplete on the dashboard, or excluded from trend lines.

6. **Timing of refunds.** In the monthly view, a refund is subtracted from the month of the **original order**, not the month of the return. The refund then sits next to the sale it belongs to, so monthly Net Revenue and Return Rate describe the same group of orders. A finance view of cash going out would use the refund date instead, so the choice is documented here rather than left implicit.

7. **Denominators.**
   - **Return Rate** counts only items from completed orders, because an item from a cancelled or failed-payment order was never delivered and cannot be returned.
   - **Tickets per 100 Orders** counts all orders, because customers also contact support about cancelled and failed-payment orders (for example payment problems). Those tickets are real workload, so their orders belong in the base.

---

## 4. Questions the dashboard must answer

**Priority:** *Must have* questions (about five) are built first. *Nice to have* questions are built only if time allows.

> The wording "associated with" means two things move together. It does not prove that one causes the other.

| # | Priority | Question | KPIs used |
|---|---|---|---|
| 1 | **Must have** | **Business health.** How are revenue and order volume trending by month, and how much revenue is lost to cancelled and failed-payment orders? | 1, 2 |
| 2 | **Must have** | **Delivery promise.** Are we delivering when we promise? Which carriers, shipping speeds and regions have the lowest on-time rate? | 3 |
| 3 | **Must have** | **Seller scorecard.** Which sellers earn the most revenue, and which are associated with the most late deliveries, returns and low ratings? How concentrated is revenue in a few sellers? | 1, 3, 4, 5, 7 |
| 4 | Nice to have | **Seller risk.** Do sellers marked Under Review, Suspended or Closed perform differently from Active sellers, and do any Active sellers look just as risky? | 3, 4, 5, 7 |
| 5 | **Must have** | **Returns.** Why do customers return items, and which categories, sellers and reasons account for the most returns and refund cost? | 1, 4 |
| 6 | **Must have** | **Experience and loyalty.** Are late deliveries associated with lower ratings, more support tickets, more returns and fewer repeat purchases? | 3, 4, 5, 6, 8 |
| 7 | Nice to have | **Support quality.** What are customers contacting us about, and how long do tickets take to resolve? How large is the backlog of Open and Escalated tickets? | 6 |
| 8 | Nice to have | **Customer segments and promotions.** Which customer groups (membership tier, acquisition channel, device) have the highest repeat rate? Are sale events and coupons associated with higher revenue, and with different delivery or return outcomes? | 1, 3, 4, 8 |

---

## 5. Assumptions and limits

- The data is synthetic (made by a script), so findings are practice results, not real business facts.
- We have no answer key. We discover everything through analysis.
- Currency is assumed to be USD.
- "Late" means the delivered date is after the promised delivery date. We assume the promised date is the one shown to the customer at checkout.
- Net Revenue excludes tax and shipping fees.
- Ratings come only from customers who chose to write a review. They may feel more strongly than the typical customer, so the average rating may not represent all customers.
- Customer behaviour questions describe buyers only, not everyone who registered.
- Associations found in the data are not proof of cause and effect.

---

## 6. Claims checked in Stage 3

Each claim below was tested. Ticked means it held, crossed out means it was wrong, and the result and evidence are recorded.

**Coverage and structure**

- [x] The number of sellers, product categories and carriers matches [section 1](#1-business-question). *(Dashboard shows 1,200 sellers, 6 carriers, 9 categories; tick once section 1 agrees.)*
- [x] Order dates cover a continuous window: every month from January 2025 to October 2026 has orders. ~~No table has dates outside the expected period~~ Wrong: shipments, promised dates and tickets run 2 to 10 days past it; returns and reviews run to December 2026, and 59 are dated after today (A-26). Unreadable underscore dates are in A-27.
- [x] The support tickets file and the sellers file need different loading settings from the other files (separator, JSON format). *(Open: confirm from the loading notebook.)*
- [x] The seller on each order item matches the seller on the product record: 99.6% (1,028 of 255,217 differ). See A-12.

**Data quality**

- [x] Tables contain duplicate IDs that need removing. Duplicates were found and removed in cleaning.
- [x] Text fields use inconsistent formatting (capital letters, extra spaces, underscores). Text was made consistent using the spelling mappings.
- [x] Date fields use mixed formats. Dates are now read strictly, and unreadable ones are logged (A-27).
- [x] Key fields have missing values. Missing revenue and refund values were never filled in (decision D8), and CSAT is missing for 27.3% of tickets.
- [x] Some rows point to IDs that do not exist in the parent table. Broken ID endings were repaired so orders and items match, and 271 shipments have no order row (A-15).

**Orders, shipments and returns**

- [x] Seller on each order item matches the product's seller: 99.6% (1,028 of 255,217 differ). See A-12.
- [x] ~~Every delivered shipment has a promised date~~ Wrong: 1,063 of 139,345 (0.76%) do not (271 no order row, 792 no usable date). See A-15.
- [x] CSAT is missing for 27.3% of tickets.

**Customers, reviews and tickets**

- [x] Not every registered customer has placed an order: 39,951 of 60,120 have no order.
- [x] Only a minority of items have a review, and the review text carries little usable detail: 45,000 reviews against 258,865 items (about 17%), and the text is generic and unrelated to ratings.
- [x] The tickets missing a CSAT score differ from the rest. *(Open: not tested yet.)*

**Result for the main hypothesis**

"Late delivery hurts the customer experience": not supported for returns, ratings, repeat buying and CSAT. Support tickets show a small upward drift (11.3 to 11.9 per 100 orders). See Stage 7.