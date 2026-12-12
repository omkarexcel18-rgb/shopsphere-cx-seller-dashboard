# ShopSphere data dictionary

Data is synthetic. Built from the cleaned tables (see docs/03_cleaning_plan.md and docs/02_feature_definitions.md).
Rules referenced: D1 completed = Delivered, Shipped, Processing. D6 on-time only with delivered and promised dates. D8 missing revenue or refund inputs are never filled in.
"Missing" counts are rows with no value. Many are by design and noted below.

## customers (60,000 rows, one per customer)
| Column | Type | Missing | Meaning |
|---|---|---|---|
| customer_id | text | 0 | Unique customer key |
| state | text | 360 | US state of the customer |
| membership_tier | text | 356 | Standard, Plus or Premium |
| acquisition_channel | text | 332 | How the customer was acquired (e.g. Paid Search) |
| preferred_device | text | 364 | Device the customer prefers |
| signup_date | datetime | 0 | Signup time. Unreliable: 49% of orders predate it |
| total_orders | integer | 0 | All orders of the customer, any status |
| completed_orders | integer | 0 | Delivered, Shipped and Processing orders (D1) |
| failed_orders | integer | 0 | Cancelled and Payment Failed orders |
| first_order_date | date | 41,115 | First completed order. Blank for non-buyers |
| last_order_date | date | 41,115 | Last completed order. Blank for non-buyers |
| total_order_value | decimal | 41,219 | Sum of order value of completed orders, before refunds |
| is_buyer | true/false | 0 | At least one completed order |
| is_repeat_buyer | true/false | 41,115 | Two or more completed orders. Buyers only (KPI 8) |
| repeat_eligible | true/false | 41,115 | First order at least 90 days before 31 Oct 2026 (D12) |
| first_order_month | date | 41,115 | First day of the first order month. Use for cohorts |
| first_order_delivery | text | 41,115 | Late, On time or Not judged, for the first order |
| order_segment | text | 0 | No completed order, One, Two or Three or more orders |
| value_segment | text | 41,219 | Low, Mid or High value (thirds of buyers) |

## orders (180,000 rows, one per order)
| Column | Type | Missing | Meaning |
|---|---|---|---|
| order_id | text | 0 | Unique order key |
| customer_id | text | 1,037 | Customer key. Blank when unknown |
| order_datetime | datetime | 0 | When the order was placed |
| order_date | date | 0 | Calendar date of the order |
| order_month | date | 0 | First day of the order month. Month basis for revenue, returns, tickets |
| order_status | text | 1,093 | Delivered, Shipped, Processing, Cancelled, Payment Failed |
| status_group | text | 0 | Completed, Failed or Unknown (D1) |
| shipping_speed | text | 1,009 | Standard, Expedited or Same Day |
| source_channel | text | 1,052 | Where the order came from (device channel) |
| coupon_code | text | 370 | Coupon used, or "No coupon" |
| sale_event | text | 1,071 | Sale event, or "No event" |
| ship_to_state | text | 1,014 | Delivery state |
| promised_delivery_date | date | 1,051 | Promise shown at checkout |
| promised_days | integer | 1,051 | Days from order date to promised date |
| items_in_order | integer | 0 | Number of items |
| order_value | decimal | 1,751 | Sum of line revenue, without tax and shipping |
| order_value_incomplete | true/false | 0 | At least one item has no computable revenue (D8) |

## order_items (258,865 rows, one per item in an order)
| Column | Type | Missing | Meaning |
|---|---|---|---|
| order_item_id | text | 0 | Unique item key |
| order_id | text | 0 | Order the item belongs to |
| product_id | text | 1,886 | Product key. Blank when unknown |
| seller_id | text | 0 | Seller of the item. Taken from the item; 1,751 blanks recovered from the product (D5) |
| category | text | 4,190 | Product category, looked up from the product. Blank if the product or its category is unknown |
| quantity | integer | 1,214 | Units bought |
| unit_price | decimal | 1,199 | Price per unit |
| discount_amount | decimal | 1,277 | Discount on the line |
| line_revenue | decimal | 3,690 | Quantity x unit price - discount. Blank when any input is missing (D8) |
| item_order_status | text | 0 | Status group of the item's order: Completed, Failed or Unknown (D1) |
| item_order_month | date | 0 | First day of the order month |
| is_returned | true/false | 0 | The item has a return record |
| return_reason | text | 247,029 | Return reason. Blank by design for items never returned |
| return_status | text | 247,023 | Return status. Blank by design for items never returned |
| refund_countable_amount | decimal | 250,901 | Refund counted for revenue: only Refunded returns with an amount (D8). Blank by design otherwise |
| net_line_revenue | decimal | 3,690 | Line revenue minus countable refund (KPI 1) |
| order_is_late | true/false | 59,530 | The item's order was delivered late. Blank when the delivery could not be judged (D6) |
| seller_mismatch | true/false | 0 | The item's seller differs from the product's seller (about 1,025 rows) |

## shipments (162,123 rows, one per shipment)
| Column | Type | Missing | Meaning |
|---|---|---|---|
| shipment_id | text | 0 | Unique shipment key |
| order_id | text | 0 | Order shipped |
| carrier | text | 1,317 | Delivery carrier |
| delivery_status | text | 1,351 | Delivered, In Transit, Out for Delivery or Delayed |
| shipped_datetime | datetime | 1,449 | When the shipment left |
| delivered_datetime | datetime | 22,669 | When it arrived. Blank if not delivered or date unknown |
| delivery_attempts | integer | 922 | Number of delivery attempts |
| handling_days | decimal | 1,449 | Days from order to shipped (calendar days when a time is 00:00:00) |
| transit_days | decimal | 23,919 | Days from shipped to delivered |
| delivery_days | decimal | 22,669 | Days from order to delivered. Compare this with the promise |
| days_late | decimal | 23,467 | Days after the promised date, 0 if early. Eligible shipments only |
| is_late | true/false | 23,467 | Delivered after the promised date. Eligible shipments only (D6) |
| on_time_eligibility | text | 0 | eligible, no delivered date or no promised date. Only "eligible" counts in on-time KPIs |
| multiple_attempts | true/false | 922 | More than one delivery attempt |
| delivery_month | date | 22,669 | First day of the delivered month. Month basis for on-time |
| shipped_month | date | 1,449 | First day of the shipped month. Month basis for handling |

## returns (12,000 rows, one per return)
| Column | Type | Missing | Meaning |
|---|---|---|---|
| return_id | text | 0 | Unique return key |
| order_item_id | text | 0 | Item returned |
| reason | text | 164 | Return reason |
| return_status | text | 158 | Requested, In Review, Refunded, Rejected or Exchange |
| return_request_date | datetime | 237 | When the return was requested. 59 future dates were set to blank |
| refund_amount | decimal | 97 | Refund value. Blank when not recorded (never filled in, D8) |
| refund_countable | true/false | 0 | Status is Refunded and an amount exists. Only these count in net revenue |
Note: 1,280 returns sit on orders that never completed. They are excluded from net revenue and the return rate (D1).

## reviews (45,000 rows, one per review)
| Column | Type | Missing | Meaning |
|---|---|---|---|
| review_id | text | 0 | Unique review key |
| order_item_id | text | 0 | Item reviewed |
| customer_id | text | 0 | Reviewer |
| product_id | text | 0 | Product reviewed |
| rating | integer | 330 | 1 to 5 stars. Reviews are self-selected |
| verified_purchase | true/false | 450 | Review is from a verified purchase |
| review_datetime | datetime | 456 | When reviewed. Future dates set to blank |
| helpful_votes | integer | 289 | Helpful votes received (0 to 10) |
Review title and text are not exported (they are templated and carry no analysis value).

## support_tickets (20,000 rows, one per ticket)
| Column | Type | Missing | Meaning |
|---|---|---|---|
| ticket_id | text | 0 | Unique ticket key |
| order_id | text | 0 | Order the ticket is about |
| customer_id | text | 0 | Customer who opened it |
| issue_type | text | 221 | Late Delivery, Return Request, Damaged Item and so on |
| channel | text | 201 | Email, Chat, Phone, Social or Web Form |
| priority | text | 193 | Low, Normal, High or Urgent |
| status | text | 197 | Open, Resolved, Closed or Escalated |
| created_datetime | datetime | 0 | When the ticket was created |
| resolution_hours | decimal | 135 | Hours to resolve |
| csat_score | integer | 5,523 | Satisfaction 1 to 5. 27.6% blank, so averages describe the rated tickets only |

## products (25,000 rows, one per product)
| Column | Type | Missing | Meaning |
|---|---|---|---|
| product_id | text | 0 | Unique product key |
| seller_id | text | 0 | Seller of the product |
| category | text | 222 | One of 9 categories |
| sub_category | text | 198 | Sub-category |
| brand | text | 231 | Brand |
| list_price | decimal | 0 | List price |
| is_active | true/false | 0 | Currently active (1,721 inactive) |

## sellers (1,200 rows, one per seller)
Results are computed from completed orders (D1).
| Column | Type | Missing | Meaning |
|---|---|---|---|
| seller_id | text | 0 | Unique seller key |
| seller_type | text | 0 | Enterprise, Individual or Small Business |
| fulfilment_model | text | 0 | Marketplace Fulfilled or Seller Fulfilled |
| account_status | text | 0 | Active, Under Review, Suspended or Closed |
| home_state | text | 7 | Seller's state |
| primary_category | text | 3 | Main category sold |
| declared_handling_days | integer | 10 | Packing days the seller declared |
| onboarding_date | datetime | 0 | When the seller joined |
| completed_orders | integer | 0 | Distinct completed orders |
| items_sold | integer | 0 | Items in completed orders |
| gross_revenue | decimal | 0 | Line revenue before refunds |
| refund_amount | decimal | 0 | Countable refunds |
| net_revenue | decimal | 0 | Revenue after refunds (KPI 1) |
| return_rate | decimal | 0 | Returned items / items sold (KPI 4). Share, 0 to 1 |
| on_time_rate | decimal | 0 | 1 - late share, once per seller and order (D14, KPI 3). Share, 0 to 1 |
| avg_rating | decimal | 1 | Mean rating (KPI 5). One seller has none |
| review_count | integer | 0 | Reviews with a rating |
| low_rating_share | decimal | 1 | Share of 1 and 2 star reviews |
| avg_handling_days | decimal | 0 | Average days from order to shipped |
| handling_gap_days | decimal | 10 | Average handling minus declared days (KPI 7). Negative = faster than declared |
| revenue_share | decimal | 0 | Share of total net revenue |
| revenue_rank | integer | 0 | 1 = highest net revenue |
| low_volume | true/false | 0 | Fewer than 30 completed orders (D13). Rank and compare with care |

## Not in the main tables
- dim_date.csv: one row per day, 1 Jan 2025 to 31 Dec 2026 (730 rows), with year, quarter, month and weekday.
- data_quality.csv: 11 data issues with row counts, shown in the dashboard.
- payments: cleaned but not exported, no KPI uses it.