1. Quantity & yield anomalies

In the MO list you’ve got columns like Quantity, Expected Duration, Real Duration, Component Status, State, etc.

Look for:

Produced ≠ Planned

Quantity To Produce vs Quantity Produced very different (big shortfalls or big overproduction).

MOs that consistently need backorders (Odoo splits the original MO into WH/MO/0001-001 style backorders when only part of the quantity can be made).
Odoo

→ Good anomaly rule: flag MOs with produced_qty / planned_qty outside, say, 90–110%.

Zero or negative-ish situations

MOs with 0 quantity (data entry error).

Lots of very tiny MOs for the same product in a short period (might indicate planning or demand translation issues).

Weird yield by product

For each product, compute typical yield = produced / planned.

Flag MOs where yield for that product is much lower/higher than its historical average.

2. Timing & lead-time anomalies

Odoo 18 starts a timer on work orders and records Real Duration versus Expected Duration.
youtube.com

Things to watch:

Huge gap between Expected vs Real Duration

Real Duration >> Expected Duration → bottlenecks, breakdowns, wrong routing.

Real Duration << Expected Duration → bad standard times, people forgetting to start/stop timers.

Very late starts or finishes

Start Date much later than Scheduled Date.

End Date much later than Deadline.

Aging work-in-progress

MOs stuck in Confirmed/Planned/In Progress for way longer than similar MOs.

Easy check: in list or pivot view, group by State and Scheduled Date and look for old records still not Done.

Good metric ideas:

MO cycle time = End Date – Scheduled Date

Operation time = Real Duration per work order
Flag MOs where those are, say, 2–3× the median for that product or work center.

3. Status / workflow anomalies

With work orders & dependencies enabled, each work order can be Ready / In Progress / Waiting for another WO / Done.
Advance Insight Docs
+1

Red flags:

Stuck statuses

Work orders sitting in Waiting for another WO even though previous steps are Done (configuration/comms issue).

MOs in To Close / In Progress with no recent time logged.

Illogical combinations

MO = Done but one or more work orders ≠ Done.

MO canceled while some components were already consumed or finished goods moved to stock.

Frequent unlocks / re-opening

In Odoo 18 you can unlock confirmed MOs to adjust raw materials. Overuse of this is a sign of weak planning or bad master data.
Cybrosys Technologies

For anomaly detection, treat “state transitions” as events and flag rare or reversed sequences (e.g., Done → In Progress, or Canceled after partial production).

4. Material consumption & BOM anomalies

Each MO uses a Bill of Materials and generates moves for components.
Odoo

Look for:

Component qty deviation vs BOM

Actual consumed qty far above or below BOM quantity, not explained by scrap or alternates.

Same product normally consumes e.g. 1.00 kg of a component but this MO shows 0.2 or 3.5.

Missing or wrong components

Lines manually removed/added often.

Components from the wrong product category or UoM (e.g., using a gallon item on a recipe that normally uses kg).

Lot / serial issues

Missing lot numbers for products that should be tracked.

Mixed lots on a step where you normally enforce single-lot usage.

Frequent manual edits

Many MOs where raw material moves were edited after being reserved or done → possible systemic BOM errors.

5. Scrap & quality anomalies

In Odoo, scrapping moves goods to a virtual Scrap location and you can record scrap from MOs and work orders.
Odoo
+1

Watch for:

High scrap %

Scrap quantity / planned quantity much higher than usual for that product.

Sudden jump in scrap for a specific product, work center, or shift.

Concentration of scrap

Many scrap records tied to the same:

work center,

operator,

machine,

supplier lot.

Bad scrap reasons

“Other” or blank reasons.

New scrap reason codes appearing frequently (new failure mode) or one reason dominating (e.g., “seal failure” suddenly 80% of scrap for a week).

If you use Quality checks integrated with manufacturing, you can join quality_failures per MO – spikes in failures per product or work center are strong anomalies.
Odoo

6. Inventory & backorder anomalies

Backorders and inventory moves are tightly tied to MOs.
Odoo
+1

Look for:

Unexpected backorders

Many backorders created for the same product / day — likely planning or stock issue.

Backorders when stock was available (reservation / routing config problem).

Negative or wrong stock

Moves that push component locations negative.

Finished goods produced while components showed “Not Available” in the MO list.

Allocation anomalies

Finished goods allocations that don’t match priority customers / due dates (if you’re using allocation report features).

7. Cost anomalies

If you’ve set work center costs and product cost methods properly, Odoo can compute real vs expected cost per MO.
Odoo

Check:

Unit cost outliers

Cost per finished unit much higher / lower than historical.

MOs whose cost is driven mainly by operations vs materials, unlike the rest.

Missing cost elements

MOs with zero or unusually low labor/overhead despite long durations → timers not used correctly.

8. Data-integrity / “obvious error” anomalies

Some easy wins that are usually data mistakes:

MO without a Bill of Materials.

Product or UoM inconsistent with the product’s default.

Duplicate MOs (same product, same quantity, similar scheduled date).

MOs for discontinued products.

State = Done but no finished goods move to stock (no production move).

9. Turning this into practical anomaly rules

If you’re building actual anomaly detection (in Python, Power BI, etc.), typical features to pull from Odoo MOs + work orders:

Quantities: planned, produced, scrapped; yield %, scrap %.

Times: scheduled vs start vs end, expected vs real duration, WIP age.

Counts: number of work orders, number of quality failures, number of backorders, number of unlocks/edits.

Categorical: product, product category, work center, routing, shift, operator, customer (for make-to-order).

Then:

Start with simple rules / thresholds (z-score, IQR, or “2× median”) per product or per work center.

Layer in an unsupervised model (e.g., isolation forest) if you want something more automatic.