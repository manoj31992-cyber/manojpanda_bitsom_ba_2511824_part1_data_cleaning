# Cleaning Log

## Overview

This log walks through what was wrong with `raw_orders.xlsx`, what I did about each issue, and the assumptions I had to make along the way. The dataset has 932 order-level rows and 21 columns. After cleaning, `cleaned_orders.xlsx` has 912 rows and 42 columns (the extra columns are the calculated fields and quality flags required by the task).

## Issues found

**Text formatting**
- `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, and `order_status` all had a mix of leading/trailing spaces, double spaces between words, and inconsistent casing (e.g. `SMALL BUSINESS`, `small business`, `  Small Business`, `Small  Business` all referring to the same segment).
- I didn't find any cases where the same category was spelled two genuinely different ways (e.g. "Tech" vs "Technology") — once spacing and casing were fixed, the labels merged correctly into the same handful of categories per column.

**Dates**
- `order_date` and `ship_date` were stored as text, and not in one consistent format. I found four different formats mixed throughout the column: `21 Jul 2024`, `08/31/2024`, `28-11-2024`, and `2024-05-24`.
- No date values were missing, and none were unparseable garbage text — every value matched one of the four formats above once I checked.
- 21 rows had a ship date earlier than the order date. These are flagged (`ship_before_order_flag` = TRUE) rather than corrected, since I have no way to know which of the two dates is actually wrong.

**Duplicates**
- 20 rows in the raw file were 100% identical duplicates (every column matched another row exactly). These were removed, keeping the first occurrence.
- 31 distinct `order_id` values appeared more than once. Of those, some were just the exact duplicates already mentioned above, but 24 order_ids had rows that share the same order_id yet disagree on other fields (different sales amount, different order_status, etc.). I did not pick a "winner" between these — both rows were kept and flagged with `conflicting_duplicate_flag` = TRUE so a human can decide which record is correct. A noticeable batch of these conflicting pairs were duplicate entries for the same order_id with different order_status / sales values, almost like the same order got re-entered into the system later with revised numbers — but since I can't confirm that's actually what happened, I left both versions in rather than guessing.

**Missing values**
- `region` was missing in 25 of the cleaned rows. Filled with "Unknown" and flagged (`region_missing_flag`).
- `ship_mode` was missing in 21 rows. Filled with "Unknown" and flagged (`ship_mode_missing_flag`).
- `discount` was missing in 18 rows.

**Discounts**
- Discount values weren't even all the same type — most were decimals (0.2, 0.55), but a handful were stored as text percentages like `"70%"` or `"85%"`.
- 15 rows had a negative discount, which doesn't make business sense for this field.
- 15 rows had a discount above 30%, which I treated as the practical ceiling. Looking at the distribution of "normal" discount values, they cluster cleanly at 0%, 5%, 10%, 15%, 20%, and 25% — the values above that (55%, 65%, 70%, 85%) look like data entry errors rather than real discount tiers, so I drew the valid range at 0%–30%.
- For any row with a missing or invalid discount, I set `cleaned_discount` to 0 **only if** quantity, unit_price, and cost were all present for that row (per the task instructions). If those other fields weren't reliable either, I left `cleaned_discount` blank rather than inventing a number, and the row gets flagged Invalid.

**Sales / profit calculation mismatches**
- I recalculated sales as `quantity * unit_price * (1 - cleaned_discount)` and compared it to the `sales` column already in the file. 54 rows didn't match (more than a 1-unit difference). Almost all of these come directly from the invalid discount issue above — once the discount value used in the original calculation was wrong, the resulting sales figure was wrong too.
- One thing worth noting: the `cost` column in this dataset is the **total cost for the line**, not a per-unit cost. I confirmed this by reverse-checking the existing `profit` column against `sales - cost` for several rows where the discount was clean — it matched exactly. If `cost` were per-unit, profit would come out wildly negative for almost every row, which is what happened on my first pass before I caught it.
- `calculated_profit` is `calculated_sales - cost`, and the same 54 rows show a profit mismatch as well, for the same underlying reason.

## Business rules applied

| Rule | What I did |
|---|---|
| Missing region | Filled as "Unknown", flagged |
| Missing ship_mode | Filled as "Unknown", flagged |
| Missing discount | Treated as 0, but only when quantity/unit_price/cost were all valid for that row |
| Negative discount | Flagged invalid, not used in cleaned_discount |
| Discount above 30% | Flagged invalid, not used in cleaned_discount |
| Cancelled orders | Excluded from completed sales summaries (`excluded_from_completed_sales` = TRUE) |
| Failed payments | Excluded from completed sales summaries |
| Refunded orders | Summarized separately in the pivot report, not folded into completed sales |
| Ship date before order date | Flagged invalid, both dates kept as-is |

## Assumptions made

1. The valid discount range is 0%–30%. This isn't stated explicitly in the brief, so I derived it from where the "clean" discount values naturally cluster in the data.
2. `cost` is a total line cost, not per-unit — confirmed against the existing profit figures rather than assumed blindly.
3. Where dates were ambiguous in a slash format (e.g. `06/08/2024`), I treated all slash-formatted dates consistently as `MM/DD/YYYY`, since that was the format that produced valid calendar dates across the whole column without exceptions. I did not try to detect day/month swaps row-by-row.
4. A "mismatch" between calculated and reported sales/profit is anything more than 1 unit of currency off, to avoid flagging normal floating-point rounding as an error.

## Records removed

- 20 exact duplicate rows removed (every column identical to another row).

## Records flagged (not removed)

- 24 order_ids (covering more rows) flagged as conflicting duplicates.
- 25 rows flagged for missing region.
- 21 rows flagged for missing ship_mode.
- 18 rows flagged for missing discount, 15 for negative discount, 15 for discount over 30%.
- 21 rows flagged for ship date earlier than order date.
- 54 rows flagged for a sales calculation mismatch, 54 for a profit calculation mismatch (largely the same rows).
- Overall: 760 rows ended up fully "Clean," 109 "Warning," and 43 "Invalid" in the final `data_quality_flag` column.

## Limitations

- I didn't have a way to independently verify which value was correct in the 24 conflicting-duplicate cases — I made the conservative call to keep both and flag them rather than silently picking one.
- The 0%–30% discount ceiling is a judgment call based on the data's own distribution, not a number given anywhere in the brief. A real-world version of this task would have me confirm that range with whoever owns the pricing policy.
- For the small number of rows where quantity, unit_price, or cost themselves were missing alongside an invalid discount, I left `cleaned_discount` blank rather than 0, since filling it in would have made an already-incomplete row look more reliable than it actually is.
- This cleaning was done in Python/pandas rather than manually in Excel formulas, but the techniques mirror what TRIM/SUBSTITUTE/Find&Replace would do — it was just faster to apply consistently across 900+ rows this way, and the underlying logic is the same.
