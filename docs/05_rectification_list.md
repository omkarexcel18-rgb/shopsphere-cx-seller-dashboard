# Dashboard rectification log

Status: first drafts of all five pages were built, then fixed in one session.
Every number was checked against Python.

## Global
- [x] One 1280 x 720 grid on every page (20 px margins, content from X 228 to 1260, Y 80 to 700)
- [x] Titles size 12 Bold, subtitles size 10, one line
- [x] KPI label colour changed to navy so labels can be read
- [x] Every slicer checked on every panel
- [x] Palette check
- [ ] Page navigation buttons: skipped by choice (page tabs are used)

## Overview
- [x] Duplicate "on-time by speed" chart removed
- [x] Fulfilment model slicer replaced with Sale event (the old slicer moved only Net Revenue)
- [x] Revenue chart widened to full width
- [ ] Revenue axis from 0: kept as is by choice
- [ ] Failed-order dollar value test: not done, optional

## Delivery
- [x] All six carriers visible, no scrollbar
- [x] Packing, what-if and carrier subtitles shortened
- [x] Carrier percentages moved inside the bars
- [x] What-if axis range extended so the last label fits
- [ ] Judged Shipments card shows 139K (header says 138,656): kept by choice
- [ ] Map legend: decided against

## Sellers
- [x] Late share chart: speeds in order, axis 60 to 100%, six labels visible
- [x] Revenue tiers chart: all three tiers visible
- [x] Category chart: clutter removed, numbers taken out of the title
- [x] Fulfilment slicer no longer changes the lateness chart
- [x] Handling chart checked: the bars barely move under a filter because the data is flat (1.08 to 1.10 days)

## Customer Experience
- [x] Issue-type and return-reason charts show every bar
- [x] Fulfilment model slicer replaced with Sale event
- [x] Donut labels at 0 decimals; header and card decimals fixed
- [x] Arrived late: Power BI showed 1,138, data says 1,157. Cause: two filters carried over when the chart was copied. Removed.

## Actions and Notes
- [x] Card heights and text trimmed, no scrollbars
- [x] Card 5 wording corrected; Card 6 lists all six preventable reasons

## Bugs found during the session
| Bug | Cause | Fix |
|---|---|---|
| Slicer moved only one card | Field came from the sellers table, which filters order lines only | Use a field from the orders table |
| Chart blank after copying | Old fields left in the copy | Clear every well and the Filters pane |
| Return chart 1.6% low | Filters copied from other charts | Removed |
| Rating card 4.1 vs 4.12 | Decimals set wrongly | Set to 2 |

## Decision on headline numbers
Titles that quote a number describe the full data set. Charts and cards follow the slicers.
This is stated in the README.

## Completed
- [x] Rename sample variables with the `s_` prefix in `05_exploration.ipynb` and rerun the sample check (24 of 24 checks pass; the sample files are unchanged)
- [x] README written and published: key findings, what was tested and not found, and what the data cannot tell us

## Still to do
- [x] Final verification checklist (links, privacy checks, notebook re-run, dashboard checks, fresh-clone test)
- [x] Confirm the email domain in the README contact line
- [x] Add the repo description and topics in the GitHub About box