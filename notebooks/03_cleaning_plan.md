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