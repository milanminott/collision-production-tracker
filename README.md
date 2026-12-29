# Collision repair production tracker

**Milan Minott** · [LinkedIn](https://www.linkedin.com/in/milanminott) · [GitHub](https://github.com/milanminott)

A car can have every part on the shelf and still be waiting for a technician. **Which cars are waiting, and what’s holding them up?**

I’ve worked as an independent AI automation consultant since October 2026. For a collision repair shop, I put together a daily report so the team could answer that question before assigning the next open bay.

I used **Claude in Chrome** to navigate **CCC ONE**, open individual repair orders and collect the vehicle details, insurer, rental company and estimated completion date. I added updates from the shop floor by hand. One daily report brought **56 repair orders** together in a single color-coded view.

[**Try the production tracker**](https://milanminott.github.io/collision-production-tracker/) · [Read the sample daily report](./production-report.pdf) · [Try the interactive demo](#try-the-interactive-demo) · [View the sample records](./repair-orders.csv)

[![First six of 16 fictional repair orders. Three vehicles have all parts in and are waiting to start. The earliest of those is two days past its target.](./report-preview.png)](./production-report.pdf)

## What I would check first

In this **fictional example**, the first two vehicles are past their targets and need different follow-ups. The third needs a status check.

| Order | What the report shows | First follow-up |
| --- | --- | --- |
| **RO-101** | All parts are in. Work is still listed as waiting to start. | Ask the production lead to confirm a bay and technician by 8:15 a.m. |
| **RO-102** | The left bracket is still on order. | Ask the parts lead to call the supplier by 8:30 a.m. before revising the completion plan. |
| **RO-110** | Yesterday’s note said the team planned to start today. The current stage is blank. | Have the coordinator check with the floor lead by 8:45 a.m. |

The third example comes from a problem I ran into with the 56-order report. Some updates were still outstanding. A plan to start work is easy to mistake for confirmation that it started. In the demo, I keep the prior note visible and flag the missing stage for follow-up.

## Try the interactive demo

Download [index.html](./index.html) and open the saved file in a browser. It works offline.

1. Select **Waiting with parts**. Three vehicles have all parts in. Only RO-101 is past its target.
2. Select **Needs update** and open **RO-110**. Compare yesterday’s note with today’s follow-up.
3. Suppose the floor lead confirms the car is in body work. Choose **Update shop details**, set the stage to **Body** and enter “Check panel fit before releasing to paint.” Save the update.
4. The list drops from four orders to three. All 16 orders remain on the report. **Export CSV** downloads the current view. **Reset demo** restores the original example.

<details>
<summary><strong>How the daily review works</strong></summary>

The repair order number links the file details to the production notes. For the next review, refresh the file details, check open actions against what happened on the floor and date any new information. Keep a previous plan separate until someone confirms it.

| Filter | Rule for a sample workday | Orders |
| --- | --- | ---: |
| Waiting with parts | Parts are marked “All in” and the stage is “Waiting to start.” | 3 |
| Past target | Estimated completion date falls before the report date. | 2 |
| Needs update | The stage, parts status or completion target is missing. | 4 |
| Total loss review | The insurer’s decision is pending or the loss is confirmed. | 2 |

The first three filters can overlap and exclude total loss reviews. In the CSV, `days_since_intake` counts calendar days since intake. A negative `days_to_target` means the target has passed. Zero means the job is due on the sample workday. A listed rental company alone cannot establish billable rental days. A passed target calls for a status check before revising any dates.

</details>

## How AI was used

I designed the daily report and used Claude in Chrome to gather repair order details from CCC ONE. I added shop floor updates by hand. ChatGPT helped build the interactive demo and create its 16 fictional records, including the prior notes, staff assignments and follow-up times. The demo runs independently of CCC ONE and cannot change shop records.
