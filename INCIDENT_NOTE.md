# Incident note: store revenue pipeline

**Your name:** Isabelle Rose
**Date:** 03/12/2026

## Summary

In two or three sentences: what was wrong with the report, and what state is it in now?

## Faults found

### Fault 1

- **Symptom:** Operations (07:45) reported that all figures in the table was double of what it was yesterday. This was reproduced by running the pipeline twice, with revenue increasing from £55,069.98 to £110,139.96.
- **Root cause:** In ```pipeline/load.py``` the ```load_table()``` function used ```df.to_sql(...., if_exists="append", ...) ```. This means that everytime the pipeline reruns, new rows are added alongside the existing rows, resulting in duplicate records.
- **Fix:** Changed the  ```load_table()``` so that ```if_exists="replace"```. This  would drop the table before inserting new values, so that the existing table is replaced with the latest report each time the pipeline runs.
- **Prevention:** Running the pipeline twice and checking if the total revenue and number of payments remains unchanged during each run. 

### Fault 2a

- **Symptom:** Finance (08:20) reported that there were no single target for the month February, March and April. 
- **Root cause:** In ```pipeline/transform.py``` the ```clean_targets()``` function had an incorrect conversion of the UK dates, e.g. 01/02/2007 was converted to 2007-01-02 instead of 2007-02-01.
- **Fix:** Explicitly specified the UK date format using ```pd.to_datetime(targets["month_start"], format="%d/%m/%Y")```.
- **Prevention:** Explicitly specify the date format when converting dates and implement a test to check if the dates are putting through correctly.

### Fault 2b

- **Symptom:** Finance (08:20) reported that there were no single target for the month February, March and April. 
- **Root cause:** In ```pipeline/transform.py``` the ```clean_targets()``` function failed to recognise different store name formats such as ```store 2``` and ```STORE-02``` as the function was only restricted to the exact match of 'Store', followed by a singlular space and a single digit. This resulted in missing store IDs and preventing the corresponding targets from being matched when merging the DataFrames.
- **Fix:** Changed the regular expression to ignore capitalisation, accept spaces and hyphens, and allow multiple digits. ```store_id = targets["store"].str.extract(r"(?i)store(?i)[\s-]+(\d+)")[0]```
- **Prevention:** Implement a test that checks whether store IDs are correctly extracted from the different store name formats.

### Fault 3

- **Symptom:** Finance (08:25) reported that there were two submissions in April for store 2. The later submission should replace the earlier one, but instead both targets appeared in the report.
- **Root cause:** In ```pipeline/transform.py``` the ```clean_targets()```function was not dropping any duplicates of identical month with corresponding identical store. Instead they were retained.
- **Fix:** Included the submission columnm, then sorted the targets by submission date and removed duplicates based on store_id and month, where the last submission is kept.
- **Prevention:** Implement a test that checks whether only the most recently submitted target is retained for each store and month.

### Fault 4

- **Symptom:** Store 1 manager (08:40) reported that April is £3000 below what their tills recorded. 
- **Root cause:** In ```pipeline/extract.py``` the ```extract_payments()``` function used an end date of the midnight on the final day of the reporting period. This meant that payments made throughout 30 April were excluded from the report.
- **Fix:** Extended the end date by one day using ```end = pd.to_datetime(end) + pd.Timedelta("1 days")``` and changed the upper boundary from ```<=``` to``` < ```in both the SQL query and the offline fallback.
- **Prevention:** Implement a test that checks whether all payments made on the final day of the reporting period are included, and checking any days after the reporting period are not included.

### Fault 5

- **Symptom:** Customer services (09:05) reported that in the report there were no payments for unreturned rentals in any month. However, a film rented from store 2 in March never came back.
- **Root cause:** In ```pipeline/transform.py``` the ```clean_payments()``` function used ```dropna()``` to remove all rows containing missing values. This means that it is also dropping null values from return_date, when we should be keeping it as rental has not been returned. 
- **Fix:** Specified the columns that can be dropped in ```drop_na()```.
- **Prevention:** Implement a test that checks whether payments with missing return dates are kept and correctly flagged as unreturned.
## Checks after the fixes

Paste the last lines that `python run_pipeline.py` prints on its second run, and the summary line
from `pytest`.

```
(paste here)
```

## Anything still open

Faults you suspect but didn't fix, or questions you would ask the business.
