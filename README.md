Water Quality Prediction
Project Overview
Project title: Water Quality Prediction
Objective: Predict whether a water sample is potable (safe to drink) or non-potable (unsafe to drink) using groundwater chemical-quality measurements.

This repository contains a groundwater chemical-parameter dataset attributed to the Central Ground Water Board (CGWB), Government of India. The project uses the measurements as input features for data analysis and, after suitable preparation and labelling, machine-learning classification.
Dataset
Provided file: gwq_chemical_parameter_manual_cgwb_ts_1961_2025.csv
Property	Details
Source/agency recorded in data	CGWB
Records in the supplied file	5,072
Columns	46
State represented	Telangana
Districts represented	11
Monitoring stations represented	921
Earliest observation date in file	25 May 2000
Latest observation date in file	30 May 2021
Format	CSV


Dataset-size note: The supplied file contains 5,072 records, not 10,000. Do not describe it as a 10,000-record dataset unless additional genuine records are obtained and documented. Although the filename includes 1961_2025, the dates parsed from the records in this file range from 2000 to 2021.

Main fields
The CSV includes location and sampling information such as:
- Station, Agency, State, District, Tehsil, Block, Village
- Latitude, Longitude
- Data Acquisition Time
It also includes chemical/physical measurement fields such as:
- Potential of Hydrogen (pH)
- Electric Conductivity (μS/cm)
- Total Dissolved Solids (mg/L)
- Carbonate (mg/L) and Bicarbonate (mg/L)
- Total Alkalinity (mg/L as CaCO3)
- Chloride (mg/L), Nitrate N (mgN/L), Sulphate (mg/L)
- Fluoride (mg/L), Total Hardness (mgCaCO3/L)
- Calcium (mg/L), Magnesium (mg/L), Sodium (mg/L)
- Trace-element fields including iron, arsenic, uranium, manganese, copper, lead, zinc, nickel, cadmium and chromium.
The file contains 46 columns in total. Some measurement columns are entirely empty in this supplied extract. Check missing-value counts before selecting features or training a model.
Important limitation: no Potability target is supplied
The provided CSV contains measured water-quality parameters but does not contain a Potability column. It is therefore not yet a ready-to-train supervised classification dataset.

Do not create labels by guessing or by checking only one parameter. To derive a defensible target:
1. Identify the applicable drinking-water standard and document its version (for an India-focused project, consult the relevant BIS drinking-water specification).
2. Confirm units and convert measurements where necessary.
3. Define the rule for each parameter, including acceptable limits and any permissible limits, as appropriate to the chosen standard.
4. Decide how to handle samples with missing critical measurements. Prefer Unknown/exclude from supervised training rather than assuming they are safe.
5. Include microbiological evidence where available. Chemical measurements alone cannot establish that water is safe to drink.
6. Have the resulting labels reviewed and clearly describe them as rule-derived labels, not labels supplied by CGWB.
If the project cannot obtain enough evidence to label samples reliably, use the data for water-quality analysis or anomaly/threshold screening rather than claiming verified potable/non-potable predictions.
Suggested workflow
1. Load: Read the CSV with pandas.
2. Inspect: Check dimensions, column names, data types, date range, unique locations and missing values.
3. Clean: Parse Data Acquisition Time, standardize column names/units, and investigate missing values and duplicates.
4. Select features: Retain only parameters with meaningful coverage and relevance to the documented drinking-water standard.
5. Label: Create Potability only using a documented, defensible labelling procedure.
6. Split: Split data into training and test sets. Consider grouping by station or time to reduce leakage from repeated measurements at the same location.
7. Train: Establish a baseline such as Logistic Regression, then compare Decision Tree and Random Forest.
8. Evaluate: Report confusion matrix, precision, recall, F1-score and ROC-AUC where appropriate. Do not report accuracy alone.
9. Document: Record preprocessing, exclusions, label rules, model settings and limitations.
Suggested target encoding
If a valid labelling process is established, use:
Value	Meaning
1	Potable under the documented assessment rule
0	Non-potable under the documented assessment rule
Missing / Unknown	Insufficient evidence to assign a reliable label; exclude from binary model training


These labels represent the project's assessment rule and should not be presented as official CGWB classifications.
Example: inspect the dataset with Python
import pandas as pd

df = pd.read_csv("gwq_chemical_parameter_manual_cgwb_ts_1961_2025.csv")

print("Shape:", df.shape)
print(df.head())
print(df.info())
print(df.isna().sum().sort_values(ascending=False))
Data source and attribution
The supplied file is named gwq_chemical_parameter_manual_cgwb_ts_1961_2025.csv and records CGWB as the agency. Retain the original filename and source metadata when redistributing or using the data. Consult the National Water Data Portal / Central Ground Water Board dataset page from which the file was obtained for the official dataset description, licence, citation and update information.
- National Water Data Portal: https://nwdp.nwic.gov.in/
- Central Ground Water Board: https://cgwb.gov.in/
Disclaimer
This is an academic machine-learning project, not a certified drinking-water testing service. A model prediction cannot replace laboratory testing or an assessment by a qualified water-quality authority. Potability depends on chemical, microbiological and other relevant factors, as well as the applicable standard and intended use.
