# hk-ae-wait-time-analysis

Excel and Python analysis of Hong Kong Hospital Authority A&E waiting times across **18 public hospitals** and **24,984 15-minute records** (Oct 15–29, 2026), evaluating triage disparities, variance, and operational bottlenecks.

## Key Takeaways
- **Triage disparity:** Category IV/V waits are roughly an order of magnitude higher on average and far more volatile than Category III waits.
- **Geographic spread:** High-catchment urban hospitals show noticeably higher averages and wider dispersion than lower-volume sites.
- **Data hygiene note:** `Cat_I_Managing` and `Cat_II_Managing` contain 656 blank rows out of 24,984 records; workbook range offsets and trailing columns are documented for transparency.

## Repository Contents
- `Project.xlsx` — Consolidated 15-minute A&E dataset (`AED Waiting Times`), dashboard layout, and column definitions.
- `Project (2).docx` — ENGG1003 project report covering preprocessing, summary statistics, regression, and AI usage logs.
