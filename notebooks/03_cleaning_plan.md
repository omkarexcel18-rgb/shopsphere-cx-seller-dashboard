# Cleaning Plan (draft, Stage 4 Step 1)

# Data Cleaning Rules & Execution Framework

## Priority Levels

| Priority | Impact Scope | Description |
| :--- | :--- | :--- |
| **P1** | **Critical** | Changes a headline KPI |
| **P2** | **Moderate** | Affects a specific slice or a small share of data |
| **P3** | **Low / Info** | Observation only or already resolved |

---

## Standard Cleaning Pipeline Order

1. **Load** — Read raw source files with explicit text/schema defaults.
2. **Trim & Missing Markers** — Strip whitespace and standardize null/placeholder values.
3. **Spelling Mappings** — Normalize casing, underscores, and categorical variants.
4. **Dates & Numbers** — Parse date formats and cast numeric columns cleanly.
5. **Duplicates** — Deduplicate exact rows and resolve conflicting primary keys.
6. **Keys** — Enforce referential integrity and handle blank/orphan foreign keys.
7. **Flags** — Tag business-logic anomalies, edge cases, and exclusions.
8. **Validate & Export** — Run final quality checks and export clean tables.


| ID | Anomaly | Priority | Cleaning step(s) |
|---|---|---|---|
| A-01 | Wrong loading with defaults | P3 | 1 (done) |
| A-02 | customers: missing, placeholder, stray spaces | P2 | 2 |
| A-03 | customers: duplicate customer_id | P1 | 5 |
| A-04 | customers: spelling variants | P2 | 3 |
| A-05 | customers: two date formats | P2 | 4 |
| A-06 | orders: missing, placeholder, stray spaces | P1 | 2, 7 |
| A-07 | orders: duplicate order_id | P1 | 5 |
| A-08 | orders: spelling variants (includes payment_failed) | P1 | 3 |
| A-09 | orders: "None" sale event and blank coupon are valid | P2 | 3 |
| A-10 | products: missing, duplicates, variants | P2 | 2, 3, 5 |
| A-11 | order_items: missing quantity, price, discount | P1 | 7 |
| A-12 | order_items: blank and "N/A" keys | P1 | 2, 6 |
| A-13 | order_items: duplicate order_item_id | P1 | 5 |
| A-14 | payments: missing, duplicates, variants | P2 | 2, 3, 5 |
| A-15 | shipments: missing, duplicates, variants | P1 | 2, 3, 4, 5, 7 |
| A-16 | returns: missing, duplicates, variants, dates | P1 | 2, 3, 4, 5 |
| A-17 | reviews: missing, duplicates, variants | P2 | 2, 3, 5 |
| A-18 | support_tickets: missing CSAT and other values | P2 | 2, 3 |
| A-19 | sellers: missing values | P2 | 2 |
| A-20 | sellers: spelling variants | P2 | 3 |
| A-21 | keys with no parent | P1 | 6 |
| A-22 | order headers missing from orders | P1 | 6 |
| A-23 | orders without shipment, items or payment | P2 | 7 |
| A-24 | expected absences | P3 | none |
| A-25 | impossible date order | P2 | 7 |
| A-26 | dates past the order window | P2 | 7 |
| A-27 | dates written with an underscore (new, from the last check) | P1 | 4 |


## Decisions (Stage 4 Step 2)

| # | Decision | Rule | Reason |
|---|---|---|---|
| D1 | Completed orders | Delivered, Shipped, Processing. Cancelled and Payment Failed are failures. Unknown status excluded and counted. | Matches the brief's definition. |
| D2 | Processing with a shipment | Keep as completed, flag status_conflict. | 8,091 orders, tested in EDA. |
| D3 | As-of date | 31 Oct 2026. Later rows flagged. Dates after 7 Dec 2026 set to missing and flagged. | Orders end 31 Oct. Dates after today are impossible. |
| D4 | Duplicate copies | Keep the full-timestamp copy, otherwise fewest missing fields, otherwise the first. | The differing copies are format differences. |
| D5 | Seller mismatch | Trust the order item's seller_id, flag seller_mismatch. | Brief links sellers through order_items.seller_id. |
| D6 | On-time rule | Needs delivered date and promised date. Exclude and count the rest. | KPI 3 cannot be judged without both. |
| D7 | Orders with no header | Quarantine table. Other orphans: left join, "Unknown", flag. | Avoids silent row loss. |
| D8 | Missing revenue and refund inputs | Never filled in. Flag and show counts. | No invented numbers. |
| D9 |repeated foreign keys | (payments.order_id, shipments.order_id, reviews.order_item_id) are | kept and flagged, not removed.|



Keys stay empty when unknown; the Unknown member is added to the dimension tables in Stage 9.

Standing rules: missing categories become "Unknown"; rows are never deleted for a missing category; full_name, email and phone are dropped from processed customers.

"S6: compare by calendar day when a time is 00:00:00 (A-25)."


Stage 5 plan: sections S1 to S8 as above, one log entry per action.

A-28 (found in Stage 5): IDs ending in "-R" repeat another row (same order, amount and time) in payments (4), shipments (2) and reviews (1). Revises D9: keep the plain ID, remove the -R row (proposed, pending the check).
Note: returns and reviews pointing at quarantined order items (31 and 87 extra orphans) are excluded from KPI 4 and KPI 5 in S6.

A-28 (confirmed): 0.2% of IDs in 8 tables end in "-R"; all orphan keys re-link once removed (12 of 12 links, 100%).


A-22 (resolved): the 359 order headers were never missing. Their IDs carried a "-R" suffix (A-28, D10). After the repair, orders has 0 orphan rows in order_items, payments and shipments, the quarantine is empty, and all 40 orphan support tickets re-link. D7 quarantine stays in the code as a safety net.

A-15 (corrected): the 57 "non-delivered status with a delivered date" were N/A placeholders, not dates. After cleaning, 0 such shipments remain. Delivered shipments with no delivered date: 1,233 (822 blank + N/A placeholders + unparsed). Excluded from KPI 3 and counted.

A-23 (resolved): after the -R repair every Delivered or Shipped order has a shipment (shipment_gap = 0). All 8,108 Processing orders have a shipment (status_conflict is true for all of them).

A-25 (resolved): 0 impossible date orders under the calendar-day rule. The earlier 451, 6 and 7 came from date-only values and from truncated dates misread by pandas.
Stage 7 list: crosstab order_status x delivery_status; is_active products in orders.