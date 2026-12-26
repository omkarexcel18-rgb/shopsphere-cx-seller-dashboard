# ShopSphere: Customer Experience and Seller Performance

*An end-to-end analytics project on a synthetic online marketplace: raw tables, written cleaning rules, analysis, and a five-page Power BI dashboard.*

![Overview page of the dashboard](docs/images/overview.png)

## At a glance

- **Question:** Where do delivery, sellers and support let customers down, and what could the business change?
- **Data:** 10 linked tables, 180,000 orders, January 2025 to October 2026. **Synthetic** (see the note below).
- **What I built:** a Python cleaning pipeline (27 data problems found and fixed) and a five-page Power BI dashboard. Every figure on it was re-checked in Python.
- **Headline:** parcels arrive 2.0 days later than promised on average, and only 22.3% arrive on time.
- **Tools:** Python (pandas), Power BI, Git.

## Read this first: the data is synthetic

The data in this project is synthetic. It was generated, not collected from a real business, and I want that to be the first thing you read, not something you find on page three.

That shapes everything below. I tested the obvious questions: does late delivery push returns up, do ratings drop, does seller type matter, does ticket priority change how fast we resolve things. Most answers came back flat. In real data I would expect some of these to matter. Here I can't tell whether a flat result says something about a business or only about how the data was made, so I didn't force a story. I wrote the flat results down as findings, and I only drew conclusions where the gap was big enough to see.

So please read this project for what it is: proof that I can take messy data from raw tables to decisions. I profile it, clean it with written rules, test ideas honestly, build a dashboard a stakeholder can read in seconds, and say clearly what the data cannot tell us. The findings are real for this dataset. I'm not claiming they would hold for a real marketplace.

## The business question

Imagine the heads of operations and of seller management asking: *where are we losing customers' trust, and which changes are worth trying first?* They need to decide on delivery promises, whether to keep a carrier, how to manage sellers, and what to do about a growing support and refund backlog. The dashboard is built to answer those questions in seconds, and the last page turns the findings into actions.

## How the data fits together

The Power BI model is a star schema with 10 relationships. `orders` (one row per order, 180,000) and `dim_date` filter the fact tables `order_items` (one row per item, 258,865), `shipments` and `support_tickets`. `sellers` filters `order_items` and, through the items, `returns`.

`sellers` does not filter orders, shipments or tickets, so every page slicer comes from `orders` or `dim_date`. That way one click moves every card.

## The dashboard

Built in Power BI on a 1280 x 720 canvas. The first page is shown above. Every page asks one question per chart and every title states the finding.

![Delivery page](docs/images/delivery.png)
**Delivery:** which carrier, which speed and which region are late, and how much a longer promise would help.

![Sellers page](docs/images/sellers.png)
**Sellers:** who ships late, how concentrated the revenue is, and whether what sellers declare matches what they do.

![Customer Experience page](docs/images/customer_experience.png)
**Customer Experience:** why customers contact us, which returns we could prevent, and how old the backlog is.

![Actions and Notes page](docs/images/actions_and_notes.png)
**Actions and Notes:** six changes I would try, plus what the data cannot tell us.

Titles that quote a number describe the full data set. Charts and cards follow the slicers.

## What I found

| Finding | Evidence | What the business could do |
|---|---|---|
| Promises are not kept | Average promise 4.0 days, arrival 2.0 days later; 22.3% on time | Set promises the business can keep |
| One carrier is clearly worse | RapidRoute 85.9% late vs about 76% for the other five | Review the carrier |
| Packing eats the promise on fast speeds | Packing alone uses the whole promise on 55% of Same Day and 19% of Expedited parcels | Look at packing time for fast speeds |
| A longer promise would remove most lateness | Adding 3 days to every promise: 77.7% to 23.4% late. This is arithmetic on current delivery times; the effect on sales is untested | Pilot longer promises on one speed or region |
| Remote states wait longer | New Hampshire 72.2% to Wyoming and Alaska 89.0% late, on the same 4-day promise | Set promises by region |
| Seller Fulfilled is later at every speed | 83.1% vs 74.5% late; Standard 77.2% vs 66.7% | Move volume, or review how sellers ship |
| A few sellers carry the revenue | 40 of 1,200 sellers earn 50.1% of net revenue (223 sellers earn 80%) | Account managers for the top 40 |
| Declared handling time tells us nothing | Actual packing is 1.08 to 1.10 days whatever sellers declare | Stop relying on declared times |
| Revenue per seller follows category | Electronics $27,452 vs Grocery $4,468 per seller (6.1x), on similar item volumes | Decide where to spend onboarding effort |
| Sellers who are not Active still earn | 7.1% of net revenue (about $974K) | Check how account status is applied |
| Late Delivery is the top reason to contact us | 4,527 of 20,000 tickets (22.9%) | Fixing delivery also relieves support |
| Most returns are preventable | 66.5% of returns (7,977 of 12,000) cite damage, defects, wrong, missing or not-as-described items, or late arrival | Seller quality and packaging |
| The backlog is stale | 3,028 tickets open or escalated, 87.7% older than 90 days. $136,194 of the $157,953 in pending refunds (86.2%) has waited over 90 days | Clear the queue and set an escalation rule |

Ages are measured from the newest record in each table. The full list, with evidence and status, is in [`docs/04_dashboard_insights.md`](docs/04_dashboard_insights.md).

## What I tested and did not find

I treat a flat result as an answer, not a failure.

- **Late delivery and customer outcomes:** the return rate stays at 4.6% to 4.7% from on-time parcels to those 5+ days late, and ratings stay between 4.09 and 4.13. Support tickets drift up only slightly, from 11.3 to 11.9 per 100 orders.
- **Ticket priority:** Urgent tickets take 12.5 hours to resolve and Low ones 12.1.
- **Seller return rate over time:** a seller's return rate in one period does not predict the next, and the spread between sellers is about what chance would give.
- **Seller type:** return rate and rating are almost identical across seller types (4.6% to 4.7%, rating 4.12 to 4.13).
- **Checked in early exploration:** lateness by parcel weight, size, order value and basket size; order failure rate by fulfilment model, payment method and sale event (about 10% in each); satisfaction scores against resolution time.

## What I would recommend

1. **Set promises you can keep.** Try longer promises on one speed or region and watch sales.
2. **Target the weakest links.** Review RapidRoute, and set promises by region.
3. **Fix Seller Fulfilled shipping.** Move volume or review how sellers ship.
4. **Look after the 40 key sellers**, and check why 7.1% of revenue comes from sellers who are not Active.
5. **Clear the backlog.** Clean up old tickets and refunds, and set a rule for escalating.
6. **Cut preventable returns and contacts.** Late delivery is also the top reason customers contact us.

## How I worked

1. **Brief:** wrote the question, the stakeholder and the plan before touching the data.
2. **Load and profile:** found 27 data problems (inconsistent text, loosely written dates, duplicates, broken ID endings, missing values).
3. **Clean:** wrote the cleaning rules first, then applied them in a notebook so every change is traceable.
4. **Feature engineering:** lateness, handling and transit days, ticket and return age, net revenue.
5. **Explore:** tested ideas and kept only the gaps big enough to see.
6. **Model and measure:** a Power BI star schema (10 relationships) and eight KPI measures, each re-computed in Python. Net Revenue matches to the cent ($13,817,022.82).
7. **Dashboard:** five first drafts, then one rectification session. The log is in [`docs/05_rectification_list.md`](docs/05_rectification_list.md).

A few decisions that shape the numbers:

- Net revenue counts completed orders only.
- Missing revenue and refund values were never filled in.
- On-time is judged only when both the promised and delivered dates exist (138,656 of 162,123 shipments).
- Sellers with fewer than 30 orders (212 of 1,200) are set aside when comparing seller rates.

## Limitations and what I would do next

- The data is synthetic, so patterns are associations, not causes, and results may not carry over to a real business.
- Customer IDs are lopsided: C0000001 has 16,369 orders, and the top 10 IDs hold 32.9% of 178,963 orders. I make no customer-level claims.
- Review text is generic (8 sentences) and unrelated to ratings, so I did not analyse it.
- Ticket and return statuses are as recorded. Seller totals cover the whole period.
- The origin state of a shipment affects lateness (70.7% to 83.3% among large origins). I verified it but did not chart it.

With real data I would first test whether the flat results stay flat. Then I would pilot a longer promise on one speed or region and measure sales, which this data cannot do.

## How I used AI

I used AI throughout this project, as a working partner from planning to review, not as a shortcut at the end. I won't list every place, but you should know it was there. The questions, the decisions and the sign-off were mine: every figure on the dashboard was re-checked in Python before I published it, and mistakes (mine and the assistant's) were caught by testing and are listed under lessons learned.

I think AI is the best tool an analyst has today. It takes the slow, repetitive work off your plate and shortens learning, so more of your time goes into judgement: what to ask, what to trust and what to leave out. It only helps if you can check what it tells you, and I treat that as part of the job.

## Lessons learned

- **A chart copied in Power BI keeps its old fields and filters.** Two filters carried over from other charts hid 19 late-arrival returns (1,138 shown vs 1,157 in the data). I now check every chart's Filters pane.
- **A slicer must come from a table that filters every card on the page.** A fulfilment-model slicer moved only the revenue card, so I replaced it with one that moves them all.
- **A card that doesn't move may just be flat data.** I check at three decimals before calling it broken.
- **A finding can fall apart on cleaned data.** An early claim about seller handling time looked strong on the raw files and did not survive cleaning, so I replaced it with the finding above.
- **Notebook variable names can overwrite earlier work.** I prefix temporary names now.

## Repository guide

```
shopsphere-cx-seller-dashboard/
├── data/sample/    a 1,000-order sample with every linked row
├── docs/           brief, data dictionary, insight register, rectification log, images
├── notebooks/      the analysis, in numbered order
├── powerbi/        the dashboard file, theme and logo
├── requirements.txt   Python packages used
└── README.md
```

- [`docs/01_project_brief.md`](docs/01_project_brief.md): the question and the plan
- [`docs/03_data_dictionary.md`](docs/03_data_dictionary.md): every column explained
- [`docs/04_dashboard_insights.md`](docs/04_dashboard_insights.md): every insight, its evidence and its status
- [`docs/05_rectification_list.md`](docs/05_rectification_list.md): the dashboard quality checks and the bugs I found

## Run it

**Requirements:** Python 3.11, pandas 3.1.0 (conda environment `shopsphere`) and Power BI Desktop.

**The dashboard file:** open the `.pbix` in [`powerbi/`](powerbi/) with Power BI Desktop. The theme and logo are in the same folder.

```
git clone https://github.com/omkarexcel18-rgb/shopsphere-cx-seller-dashboard.git
cd shopsphere-cx-seller-dashboard
conda activate shopsphere
```

The raw and processed data are private and not published, so the notebooks cannot be re-run end to end from this repository. The sample in `data/sample/` shows the final table shapes (it passes 24 of 24 checks), and the notebooks and docs show every rule. Personal columns such as name, email and phone are never exported. The data is stored inside the Power BI file, though refreshing it needs the unpublished processed files.

## Contact Details

Omkar Sawant

LinkedIn: [linkedin.com/in/omkar-sawant-data](https://linkedin.com/in/omkar-sawant-data)

Email: [omkarexcel18@gmail.com](mailto:omkarexcel18@gmail.com)

GitHub: [omkarexcel18-rgb](https://github.com/omkarexcel18-rgb)

