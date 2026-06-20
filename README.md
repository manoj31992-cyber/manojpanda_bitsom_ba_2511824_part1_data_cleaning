# Part 1 — Business Data Cleaning, Validation & Excel Reporting

## Problem summary

I was given order-level sales data exported from a retail company's internal systems, and asked to clean it up, validate it against a set of business rules, and turn it into reporting that's actually usable for a business review. The raw export had the kind of problems you'd expect when data gets pulled from multiple systems — inconsistent text casing/spacing, dates stored in four different formats, duplicate and conflicting records, invalid discount values, and sales/profit figures that didn't always match what they should calculate to.

## Dataset description

`raw_orders.xlsx` has 932 order-level rows and 21 columns: order and shipping dates, customer/segment/region/location info, product category details, quantity/pricing/discount, sales/cost/profit, and payment/order status. After cleaning, `cleaned_orders.xlsx` ends up with 912 rows (20 exact duplicates removed) and 42 columns — the original fields plus the calculated and flag columns required for this task.

## Tools used

- Python (pandas, openpyxl) for the actual cleaning logic and report generation
- LibreOffice headless, to recalculate the workbook and confirm there are zero formula errors
- Excel-equivalent techniques applied: TRIM/whitespace normalization, case standardization, date parsing across multiple formats, duplicate detection, and conditional flagging — same logic you'd build with TRIM/SUBSTITUTE/Find & Replace/conditional formulas in Excel directly, just applied programmatically given the row count

## Cleaning steps performed

1. **Text fields** — stripped leading/trailing/double spaces and standardized casing across `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, and `order_status`.
2. **Dates** — `order_date` and `ship_date` arrived in four different formats (`DD Mon YYYY`, `MM/DD/YYYY`, `DD-MM-YYYY`, `YYYY-MM-DD`). Parsed all of them into a single consistent date format, then computed `shipping_delay_days` and flagged any row where the ship date came before the order date.
3. **Duplicates** — removed 20 rows that were 100% identical to another row. Found 31 order_ids that appeared more than once; where the repeated rows actually disagreed with each other (24 order_ids), I kept both versions and flagged them rather than guessing which one was right.
4. **Missing values** — `region` (25 rows) and `ship_mode` (21 rows) missing values were filled as "Unknown" and flagged. Missing discount (18 rows) was set to 0 only where the rest of the row's pricing fields were intact.
5. **Discount validation** — found discounts stored as text percentages (`"70%"`), negative values, and values up to 85%. Treated 0%–30% as the valid range based on where the data naturally clusters, and flagged everything outside it.
6. **Calculated columns** — added `cleaned_discount`, `calculated_sales`, `calculated_profit`, `profit_margin`, `shipping_delay_days`, `order_month`, `order_year`, and an overall `data_quality_flag` (Clean / Warning / Invalid).

## Business rules applied

| Rule | Action |
|---|---|
| Missing region / ship_mode | Filled "Unknown", flagged |
| Missing discount | 0 if other pricing fields valid, otherwise left blank |
| Negative or >30% discount | Flagged invalid |
| Cancelled orders / failed payments | Excluded from completed sales summaries |
| Refunded orders | Summarized separately |
| Ship date before order date | Flagged invalid |

Full reasoning and edge cases are in [`outputs/cleaning_log.md`](outputs/cleaning_log.md).

## Summary of data quality issues found

- 20 exact duplicate rows, 24 order_ids with conflicting duplicate data
- 25 missing region, 21 missing ship_mode, 18 missing discount
- 15 negative discounts, 15 discounts above the 30% ceiling
- 21 rows where ship date precedes order date
- 54 rows where recalculated sales/profit didn't match the originally reported figures (mostly downstream of the invalid discount issue)
- Final split: 760 Clean, 109 Warning, 43 Invalid records

## Summary of final pivot reports

`outputs/pivot_summary.xlsx` contains six pivot views: sales & profit by region, sales & profit by category/sub-category, order count by ship mode, profit margin by segment, refunded/cancelled/failed orders by region, and a monthly sales trend. The region and category sheets are sorted by sales descending; the monthly trend is sorted chronologically.

## Key business insights

- **Technology is the strongest category**, both in sales (₹25.7L) and margin (30.3%), narrowly ahead of Furniture and Office Supplies.
- **Home Office and Consumer segments carry the best profit margins** (~30%), while Small Business has the highest order volume but the thinnest margin (28.8%) of the four segments.
- **Storage and Furnishings are the weakest sub-categories on margin** (~27–29%), while Machines and Labels run notably higher (31–33%) — worth a look if there's room to push volume toward the higher-margin sub-categories.
- **The North region has a noticeably higher cancellation rate** (22%) than the South, East, or West (13–16%), which stood out enough that I'd flag it for a closer look rather than assume it's noise.
- South leads on total completed sales, but West and East aren't far behind, so the company isn't overly dependent on one region.

## Assumptions and limitations

- The 0%–30% valid discount range was inferred from the data's own distribution, not stated explicitly in the brief — this would need confirming against actual pricing policy in a real setting.
- `cost` turned out to be a total line cost rather than a per-unit cost; I confirmed this against the existing profit column rather than assuming either way.
- Conflicting duplicate records were flagged, not resolved — I didn't have a reliable way to determine which version was correct, so I left that decision to a human reviewer.
- Slash-formatted dates were all read as `MM/DD/YYYY`; this was the only interpretation that produced valid dates across the entire column, but I didn't verify it row-by-row against any external source.

Full detail on every decision and its reasoning is in the cleaning log.

## Screenshots

- `screenshots/raw_data_preview.png` — raw dataset before cleaning
- `screenshots/cleaned_data_preview.png` — cleaned dataset with calculated columns
- `screenshots/pivot_summary_1.png` — sales & profit by region
- `screenshots/pivot_summary_2.png` — monthly sales trend
