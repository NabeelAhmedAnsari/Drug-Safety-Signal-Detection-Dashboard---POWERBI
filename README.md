# Drug Safety Signal Detection Dashboard

Mining FDA adverse event reports (FAERS, 2026 Q1) with Python and Power BI.

**Author:** Nabeel Ahmed Ansari | **Guided by:** Rithik Raj Vaishya

## About
The FDA's FAERS database holds voluntary reports of medicine problems. The raw files are large, split across tables and messy. This project cleans one quarter of the data (397,224 reports) and flags drug-reaction pairs reported more often than expected, using PRR and ROR. Results are shown in a 7-page interactive Power BI dashboard.

> A flagged pair is a lead for expert review, not proof that a drug causes a reaction.

## Dashboard pages
About, Overview, Drug Explorer, Signal Detection, Patient Profile, GLP-1 Case Study, Data Quality.

![Overview](images/overview.png)

## Method
1. **Clean (Python, pandas):** merged DEMO, DRUG, REAC, OUTC and INDI files; kept primary suspect drugs; standardised drug names and ages.
2. **Exclude:** product-use terms, non-specific outcomes, efficacy terms, indication matches, and a device (copper IUD).
3. **Detect:** PRR and ROR per drug-reaction pair. Flagged if at least 10 reports, PRR of 2 or more and ROR lower bound above 1. Tiers add checks for report volume, lawyer-submitted reports and clustering on a few dates.
4. **Visualise:** three CSVs (`fact_reports`, `fact_pairs`, `fact_signals`) loaded into Power BI.

## Key findings
- Frequent reactions (fatigue, nausea) are not signals; report volume reflects usage as much as risk.
- GLP-1 drugs show the expected stomach-related pattern.
- Lawyers submitted about 34% of dulaglutide reports, versus about 1% for tirzepatide, so reporting source matters.
- About 38% of reports have no age and 35% no reporter type.

## Limitations
Voluntary reports show association, not causation. There is no data on how many people took each drug, and only one quarter is covered.

## Run it
1. Download the FAERS 2026 Q1 ASCII files from the FDA FAERS page into `data/raw/` (not included).
2. `pip install pandas numpy`
3. Run the notebooks to create the CSVs in `data/processed/`, then load them in Power BI.

## Tech
Python (pandas, numpy), Power BI (DAX), FDA FAERS public data.

*For educational purposes only. Not medical advice.*
