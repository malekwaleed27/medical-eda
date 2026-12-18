# Medical Records | EDA & Data Visualization

Exploratory data analysis of a small patient-records dataset using Python (pandas, matplotlib, seaborn).
The notebook goes from loading the data to nine charts plus two bonus charts, each with a short insight.

> This is a small educational dataset (100 visits). The insights describe patterns in this sample only and are not medical conclusions.

## Project files

| File | Description |
|---|---|
| `medical_eda.ipynb` | The analysis notebook (code, charts, and insights) |
| `medical_records_100_rows.csv` | The dataset (100 patient visits, 14 columns) |
| `README.md` | This file |

## Dataset

| Column | Meaning |
|---|---|
| `Patient_ID` | Unique identifier |
| `Age`, `Sex`, `Blood_Type` | Patient demographics |
| `Height_cm`, `Weight_kg` | Body measurements |
| `Systolic_BP_mmHg`, `Diastolic_BP_mmHg` | Blood pressure |
| `Heart_Rate_bpm`, `Temperature_C` | Vital signs |
| `Visit_Type` | Routine, Follow-up, or Emergency |
| `Diagnosis` | One of 10 diagnoses |
| `Treatment_Plan` | Plan matching the diagnosis (one plan per diagnosis) |
| `Follow_Up_Required` | Yes or No |

The data has no missing values and no duplicate rows.

## Charts and insights

| # | Chart | Question | Key insight |
|---|---|---|---|
| 1 | Histogram | What ages are common? | Ages 19–85, mean 52; no single dominant age group |
| 2 | Density plot | How is systolic BP distributed? | Two humps (about 115 and 145–150 mmHg); 34 readings at 140 or higher |
| 3 | Bar plot | Which diagnoses are most common? | Healthy Checkup (17) and Gastritis (15) lead |
| 4 | Countplot | Visit types and follow-up | Routine is most common; about half need follow-up in every type |
| 5 | Box plot | Is heart rate unusual? Does it differ by visit? | No outliers; Emergency median 93.5 vs 80 bpm |
| 6 | Scatter plot | Is age related to systolic BP? | No clear relationship (correlation about 0.04) |
| 7 | Correlation matrix | Which numeric columns move together? | All weak (0.21 or lower in absolute value) |
| 8 | Heatmap | Same, with color | Every off-diagonal cell is pale |
| 9 | Pairplot | Several variables together | Shapeless clouds, matching weak correlations |
| Bonus 1 | Box plot | BP by diagnosis | Hypertension has the highest median systolic BP (145) |
| Bonus 2 | Bar plot | Follow-up by diagnosis | Highest for Common Cold; none of the 7 Hypertension patients |

## Main takeaways

- Routine visits and Healthy Checkup/Gastritis diagnoses are the most common.
- Emergency visits show a higher median heart rate.
- Blood pressure splits into a lower and a higher group.
- The numeric measurements are only weakly related to each other.
- Some patterns look unrealistic, which suggests the data may be simulated.

## How to run

```bash
pip install pandas matplotlib seaborn notebook
jupyter notebook medical_eda.ipynb
```

Keep the CSV in the same folder as the notebook. You can also open the notebook in Google Colab and upload the CSV.
