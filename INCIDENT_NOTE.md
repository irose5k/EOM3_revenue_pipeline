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

## Checks after the fixes

Paste the last lines that `python run_pipeline.py` prints on its second run, and the summary line
from `pytest`.

```
(paste here)
```

## Anything still open

Faults you suspect but didn't fix, or questions you would ask the business.
