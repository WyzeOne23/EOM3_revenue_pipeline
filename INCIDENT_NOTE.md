# Incident note: store revenue pipeline

**Your name:** Farwah Mir
**Date:** 03/12/26

## Summary

In two or three sentences: what was wrong with the report, and what state is it in now?

## Faults found

Copy the block below once for every fault you fixed.

### Fault 1: Duplicate Data on Second Run (Operations, 07:45)

- **Symptom:** Running the pipeline a second time doubled the figures in the table (from £55,069.98/13,102 payments to £110,139.96/26,204 payments). Operations tried this at 7 30am and they got double figures from yesterday.
- **Root cause:** load.py- line 14 of load_table function. The code appended the rows instead of replacing them
- **Fix:** changed "append" to "replace" on line 14
- **Prevention:** Add a test that calls load_table twice with the same data and checks that the table still has 6 rows instead of 12, plus a check in run_pipeline.py that fails if the loaded row count is greater than expected


### Fault 2 and 3: Missing Targets (NaN) (Finance, 08:20) We sent targets for both stores for February, March and April. The report doesn't show a single target.

- **Symptom:** target_gbp and pct_of_target are showing NaN for all 6 rows. When outputting or testing clean_targets function, every single month became 2007-01-01. The store ids are also messed up and have some missing values (NAs)
- **Root cause:** Is in the clean_targets function in transform.py. This is because by default in pandas, pd.to_datetime() assumes US month-first formatting (mm/dd/yyyy) unless it is explicitly mentioned otherwise. Also, the regex in line 28 only focuses on filtering for store IDs with a capital S. The raw target data has mixed cases and different fomatting including the use of - and 0. Therefore, the regex needs to be updated too.
- **Fix:** To fix this, I added format="%d/%m/%Y" on line 29 of transform.py and also in line 28  I updated the regex for store IDa to be case insensitive(?i), discount any spaces, hyphens, or nothing between "store" and the number ([\s-]*) and 0*(\d+) = skips leading zeros (like 02) and captures the store number
- **Prevention:** you would run todo_test_clean_targets_reads_dates_day_first and todo_test_clean_targets_reads_every_store_format



### Fault 4: (Finance, 08:25) Reminder: we resubmitted store 2's April target on 10 April. The later submission replaces the earlier one.

- **Symptom:**  Finance resubmitted Store 2's April target on 2007-04-10 (14500), which should replace the earlier 2007-03-16 submission (13500). Right now, both rows stay in the table (7 rows instead of 6).
- **Root cause:** clean_targets function in transform.py. The function ignored the submitted date column and never deduplicated rows sharing the same store_id and month, leaving multiple submissions for the same store and month in the table.
- **Fix:** Parsed the submitted column as a datetime, sorted the cleaned DataFrame chronologically by submitted, removed duplicate (store_id, month) pairs using .drop_duplicates(subset=["store_id", "month"], keep="last") so only the latest submission is kept, and dropped the helper submitted column before returning.submitted column of hte raw target data and keep 
- **Prevention:** Finish and enable test_clean_targets_keeps_only_the_latest_submission in test_transform.py, and add a uniqueness check asserting there are no duplicate (store_id, month) pairs after clean_targets()

### Fault 5 Missing April revenue

- **Symptom:** Store 1 manager, 08:40 said Aprils revenue is 3k below expected. 
- **Root cause:** from settings.py file, we see the end date is mentioned to be 30th of april. When checking int he notebook and the extract.py, payment_date includes a timestamp (hours, minutes, and seconds). filtering with <= :end in SQL and <= end in pandas treated "2007-04-30" as midnight (2007-04-30 00:00:00), cutting off all 1,311 payments made during the day on 30 April 2007.
- **Fix:** Updated PAYMENTS_SQL to use p.payment_date < CAST(:end AS date) + 1 and updated the CSV fallback in extract_payments() to compare normalized dates, matching the date boundary logic in pipeline/checks.py.
- **Prevention:** Add a unit test for extract_payments() using payments timestamped later in the day on REPORT_END

Loaded 6 rows into fm_store_monthly_revenue
Loaded: £60,793.87 from 14,413 payments
Source: £60,797.86 from 14,414 payments

### Fault 6: Customer Services, 09:05, unreturned rentals. The report says there were no payments for unreturned rentals in any month. We know a film rented from store 2 in March has never come back. 

- **Symptom:** There is currently 1 payment missing still missing preventing totals from matching source. This is a difference of £3.99, assuming this is the one unreturned rental in March
- **Root cause:** in transform.py inside clean_payments(), calling drop.na() in line 8 without a subset drops a row if any column is missing. This means this unreturned rental was dropped and is missing.
- **Fix:** added subsets for drop.na()- namely: (subset=["payment_id", "amount", "payment_date", "store_id"])
- **Prevention:** test_clean_payments_keeps_unreturned_rentals in tests/test_transform.py. Gnerally best to avoid calling blanket .dropna() without specifying required columns in subset



## Checks after the fixes

Paste the last lines that `python run_pipeline.py` prints on its second run, and the summary line
from `pytest`.

```
Loaded 6 rows into fm_store_monthly_revenue
Loaded: £60,797.86 from 14,414 payments
Source: £60,797.86 from 14,414 payments
Totals match the source: True
```

## Anything still open

Faults you suspect but didn't fix, or questions you would ask the business.

Store 2 manager, 09:15 (stretch). I reran the dashboard and it still stops at March.

this still needs to be loked at ^