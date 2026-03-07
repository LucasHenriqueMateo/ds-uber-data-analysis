# Uber Drives 2016 — Personal Trip Analysis

Exploratory analysis of 1,155 Uber trips made throughout 2016, covering trip frequency, distance patterns, business mileage, and estimated tax savings.

---

## Key Results

| Metric | Value |
|---|---|
| Total trips analyzed | 1,155 |
| Total miles driven | 12,204.7 |
| Average trip length | 10.57 miles |
| Median trip length | 6.0 miles |
| Longest single trip | 310.3 miles (Customer Visit) |
| Trips under 5 miles | 496 (42.9% of all trips) |
| Peak week (trips) | 54 trips — week of Dec 25, 2016 |
| Total business miles (Meetings) | 2,851.3 miles |
| Estimated tax savings | $1,596.73 (at $0.56/mile) |
| Trips with missing purpose | 502 out of 1,155 (43.5%) |

---

## Highlights

- **Most trips are short and local:** 496 trips (43%) fall in the 0–5 mile range and 341 (29%) in the 5–10 mile range — together accounting for nearly three quarters of all rides, suggesting the vehicle was primarily used for routine, nearby tasks.
- **Business travel generates meaningful tax value:** the 2,851 miles logged under "Meeting" purpose translate into $1,596.73 in estimated deductions at the IRS standard mileage rate, a concrete financial benefit for any self-employed or business user tracking rides.
- **Trip frequency spikes around specific events:** the single busiest week reached 54 trips around Christmas 2016, and secondary peaks in February and September suggest that holidays and likely business cycles drive demand well above the typical weekly baseline.
- **Meetings and meals dominate stated purposes:** when users did fill in the purpose field, Meetings and Meal/Entertainment are the top categories, indicating the dataset reflects a business-oriented traveler rather than leisure use.
- **The purpose field is largely empty and limits deeper analysis:** 43.5% of trips have no stated purpose, which means any purpose-based segmentation covers less than 60% of the data — user prompting at trip end would substantially improve future analyses.
- **Long-distance trips are rare but notable:** only 15 trips exceeded 100 miles and 11 fell in the 50–100 mile band; these outliers represent true business engagements (e.g., the 310-mile Customer Visit from Latta to Jacksonville) and are valid, not data errors.

---

## Notebook Structure

| Section | Description |
|---|---|
| Import | Dataset download from Kaggle, extraction, and initial DataFrame load |
| Data Preparation | Null value inspection; identification and removal of the aggregated totals row (index 1155); distribution of trip purposes visualized |
| Trip Length Analysis | Mean trip length computed (10.57 miles); histogram of distance distribution; longest trip identified (310.3 miles) |
| Trip Frequency Analysis | START_DATE converted to datetime; weekly resampling; line chart showing peaks across 2016 |
| Tax Savings Analysis | Business miles filtered by Meeting purpose; tax savings estimated at $0.56/mile ($1,596.73 total); bar chart comparing miles vs. savings |
| Trip Distance Distribution | Trips binned into six distance bands (0–5, 5–10, 10–20, 20–50, 50–100, 100+ miles); counts per band tabulated |
| Conclusion & Summary | Key findings consolidated into a summary DataFrame covering average length, peak months, tax savings, and top purposes |

---

## Stack

`pandas` · `matplotlib` · `seaborn`

---

## How to Run

1. Open a new Kaggle notebook and attach the dataset **My Uber Drives - 2016** by zusmani.
2. Confirm the CSV path is `/kaggle/working/My Uber Drives - 2016.csv` after extraction (the notebook handles the unzip automatically).
3. Run all cells in order — no additional configuration required.
4. All libraries are pre-installed in the Kaggle environment; no `pip install` steps are needed.

---

## Data Source

[https://www.kaggle.com/datasets/zusmani/uberdrives](https://www.kaggle.com/datasets/zusmani/uberdrives)
