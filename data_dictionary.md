# Data dictionary: grocery demand and stock evaluation dataset

Real data from one grocery store in Morocco, prepared read-only for an independent evaluation.
Prepared on 29 December 2026 (version 2: 6 exchanged pieces moved from sales to returns). Product names, brands, suppliers, customers, staff and all prices have been removed.

## 1. At a glance

| Item | Value |
|---|---|
| Products | 28 (P001 to P028), the same IDs in all files |
| Actuals period | 17 June 2026 to 16 December 2026 (183 calendar days, no gap in sales records) |
| `daily_sales_stock.csv` | 5,124 rows = 28 products x 183 days, one row per product and day |
| `forecasts.csv` | 3,734 rows: 3,183 thirty-day forecasts and 551 daily forecasts |
| Store time zone | Africa/Casablanca (UTC+1 until 20 September 2026, 02:00; UTC+0 since, per the IANA time zone database) |
| Unit | All products are sold and counted by the piece |
| Currency, prices | Not included |

Blank cell = unknown or not applicable. Blank never means zero.

## 2. What is observed and what is estimated

| Nature | Columns |
|---|---|
| **Observed** (till records) | `units_sold`, `units_returned`, `units_received` |
| **Recorded** (stock level in the till software, not a physical count) | `opening_stock`, `closing_stock` |
| **Derived** by a fixed rule from the columns above (section 4) | `product_listed`, `out_of_stock`, `ran_out_during_day`, `stock_record` |
| **Estimated** by the retailer's software, afterwards | `out_of_stock_estimated` |
| **Forecast** or recommendation made by the retailer's software | every value in `forecasts.csv`, except `actuals_complete` |

No missing value was filled in, and no forecast was created or recalculated for this dataset.

## 3. products.csv

| Column | Meaning |
|---|---|
| `product_id` | Anonymous ID, assigned in random order |
| `category` | Generic product category |
| `unit_of_measure` | Unit of every quantity for this product (`piece`) |

**How the products were chosen.** Random draw within sales-pattern groups, spread over categories: 7 fast-moving,
7 regular, 6 intermittent, 3 slow-moving, 3 often out of stock, 2 introduced during the period. A product was eligible if it
had at least 4 selling days, at least 20 stored forecasts, at least 20 stock records, a category, and few stock records judged
unreliable by the software. Forecast accuracy was not looked at when choosing. The groups are not proportional to the store's
full range (about 6,000 products, most of them slow), so averages over this sample do not describe the whole store.

## 4. daily_sales_stock.csv

| Column | Meaning |
|---|---|
| `date` | Calendar day, store local time (YYYY-MM-DD) |
| `product_id` | See products.csv |
| `product_listed` | 1 from the product's first receipt or sale; 0 before that. Only P006 (from 3 August) and P008 (from 4 August) have days at 0, and their other values are blank on those days |
| `units_sold` | Pieces sold that day, completed sales only, before customer returns. **0 = the store was open and sold none** |
| `units_returned` | Pieces brought back by customers that day, refunded or exchanged (14 pieces in total) |
| `units_received` | Pieces received from suppliers that day |
| `opening_stock` | Stock level saved by the software once that day, normally before or early in trading |
| `closing_stock` | The next day's `opening_stock`. Blank if the next day has no record |
| `out_of_stock` | 1 = opening stock at or below zero, nothing received, nothing sold, and closing stock not above zero (or unknown). 0 = the product was available for at least part of the day. Blank = cannot be determined |
| `ran_out_during_day` | 1 = stock was available, some was sold, and closing stock was at or below zero, so **sales may be lower than demand**. Blank if opening or closing stock is unknown |
| `out_of_stock_estimated` | The software's own estimate, 1 or 0, rebuilt afterwards from stock movements. It covers nearly every day, including days without a stock record. Use it as a secondary source |
| `stock_record` | `complete` (opening and closing known), `opening_only`, `closing_only`, `missing`, or `not_listed` |

**Zero sales, stockout and missing data are three different things:**
- `units_sold` = 0 and `out_of_stock` = 0: available, but nobody bought it (a true zero).
- `units_sold` = 0 and `out_of_stock` = 1: nothing to sell, so demand is unknown.
- `units_sold` = 0 and `out_of_stock` blank: sales are truly zero, but availability is unknown.

**Counts.**

| Value | Rows |
|---|---|
| Stock record complete / opening only / closing only / missing / not listed | 2,919 / 462 / 438 / 1,210 / 95 |
| `out_of_stock` = 1 / 0 / blank | 550 / 3,283 / 1,291 |
| `ran_out_during_day` = 1 | 50 |
| Listed days with zero sales | 3,777 |

## 5. forecasts.csv

Two types of forecast, never to be mixed:

| `forecast_type` | What it is |
|---|---|
| `30_day_total` | One figure for the 30 days after the generation date, for all 28 products. 117 generation dates from 17 June to 16 December 2026 |
| `daily` | One figure per day, with a low and a high value, from **one single run** on 4 December 2026, for 19 products, covering 4 December 2026 to 1 January 2027 |

| Column | Meaning |
|---|---|
| `product_id` | See products.csv |
| `forecast_type` | `30_day_total` or `daily` |
| `forecast_generated_at` | When the software stored the forecast. Date only for `30_day_total`, because the time was not stored |
| `generated_at_precision` | `date` or `second` |
| `predicted_date_start`, `predicted_date_end` | First and last day predicted, both included. The same day for `daily` |
| `horizon_days` | Number of days predicted (30 or 1) |
| `predicted_demand_units` | Predicted demand in pieces over the whole predicted period |
| `predicted_units_per_day` | The same forecast per day. For `30_day_total` this is the value as stored; the total is this value x 30 |
| `predicted_low_units`, `predicted_high_units` | Low (10%) and high (90%) values, `daily` only |
| `recommended_reorder_qty` | Quantity the software recommended ordering, in pieces, when a dated one exists. 0 = no order recommended. Blank = none stored, or not decided by the software |
| `recommendation_generated_at` | When that quantity was calculated |
| `actuals_complete` | 1 if every predicted day falls inside the actuals period, so the forecast can be scored; otherwise 0 |

**What can be scored.** 2,399 thirty-day forecasts (89 generation dates, the last on 14 November 2026) and 247 daily forecasts
(4 to 16 December 2026).

## 6. Known limitations

1. **Which software made the forecasts.** They come from the store's back-office system, which has kept its past forecasts. The
   newer stock management application does not keep dated past forecasts, so **this dataset does not measure that newer
   application's own forecasts**.
2. **Software updates.** The back-office system was updated during the period, notably in mid-August and early December 2026. No version
   number is stored with the forecasts, so accuracy may change over time for that reason.
3. **No thirty-day forecast from 30 June to 13 August 2026**, and a few other missing dates. The two products introduced during the
   period start later: P008 on 14 August (110 forecasts) and P006 on 30 October (43). Ten other products miss one or two dates.
4. **Thirty-day forecasts overlap.** Forecasts made on consecutive days share 29 days, so they are not independent observations.
5. **A thirty-day figure is a total, not a daily profile.** Dividing it by 30 does not give a real forecast for each day.
6. **Reorder quantities are scarce.** 29 exist: 26 on 16 December 2026, the last day of actuals, and 3 for P002 (30 September to 2 October). Their
   result cannot be judged properly with this dataset.
7. **Stock is a software record, not a count.** On complete days, opening + received + returned - sold equals closing on 93.5% of rows. The
   rest comes from corrections, losses, counts, or a record saved after trading had begun. For 6 exchanged pieces (5 product-days), the till
   lowered the stock instead of raising it. Five opening values are negative and were left as stored.
8. **Stock records are missing on many days**, mostly from June to early September. Some were left blank on purpose because the software
   had judged them unreliable.
9. **`out_of_stock` and `out_of_stock_estimated` sometimes disagree**: on 125 of the 3,831 rows where both are known.
10. **Actuals stop on 16 December 2026** because the store then lost its Internet connection. That day is complete.
11. **Promotions are not recorded** in the source system, so there is no promotion column. This does not prove that there were none.
12. **Not included:** holidays, weather, supplier delivery times, order multiples and prices. The software may have used information that is not
    given here, including sales from February 2024 onwards.

## 7. Suggestions for a fair evaluation

- Score only rows with `actuals_complete` = 1, and score the two forecast types separately.
- For a thirty-day forecast, compare `predicted_demand_units` with the sum of `units_sold` over the predicted dates.
- Sales are not demand when the product was missing. Report results with and without periods containing stockouts.
- Compare with a simple reference, for example the average daily sales of the previous 28 days known at the generation date.
- Use measures that accept zeros (for example total absolute error divided by total sales, and bias), because many days have no sales.
