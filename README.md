# Aadhaar Enrollment Trends & Demographic Analysis

This repository contains the analytical code and derived datasets used for the
UIDAI Aadhaar Data Hackathon submission. The project focuses on extracting
insight-driven, policy-relevant trends from Aadhaar enrolment and update data
using **state-level aggregated summaries only**.

The repository is designed to ensure **transparency, reproducibility, and ethical
data usage**, in line with the hackathon terms and conditions.

---

## Problem Statement and Approach

Aadhaar enrolment and update data provides a macro-level view of identification
coverage and update dynamics across India. This project analyzes how enrolment
patterns vary across states, time periods, and broad demographic groups, with
the objective of identifying stable trends, volatility, and demographic
composition insights relevant for policy evaluation.

The approach emphasizes **interpretability and analytical rigor** over model
complexity.

---

## Datasets Used

The analysis uses **only the Aadhaar enrolment and update datasets provided by
UIDAI** as part of the hackathon.

### Aggregation Levels
- **Geographic:** State / Union Territory  
- **Temporal:** Monthly  
- **Demographic:** Broad age groups  

No individual-level, household-level, or district-level data is used.

---

## Processed Datasets Included

The following **final, cleaned, and aggregated datasets** are included in
`data/processed/` and are used directly for analysis and visualization:

- **`demographic_state_final_clean.csv`**  
  State-wise aggregated demographic enrolment totals and derived adult share
  metrics.

- **`state_monthly_final_clean.csv`**  
  Monthly state-level enrolment and update summaries, including age-group
  breakdowns and update ratios.

- **`state_monthly_with_rolling.csv`**  
  Three-month rolling aggregates derived from the final state-monthly dataset to
  smooth reporting volatility and highlight long-term trends.

These datasets are **derived summaries** created exclusively from UIDAI-provided
data.

---

## Data Not Included

To comply with UIDAI data usage guidelines and hackathon requirements, the
following are **intentionally excluded** from this repository:

- Raw UIDAI datasets  
- Individual-level or household-level records  
- District or sub-district level data  
- Personally identifiable information (PII)  
- Intermediate or exploratory data artifacts  

All sensitive or granular processing is performed locally and offline.

---

## Methodology Overview

The analytical pipeline follows a structured, multi-stage process:

1. Integration of enrolment and biometric datasets  
2. Construction of derived enrolment and update metrics  
3. Demographic aggregation for age-group analysis  
4. Canonical state and UT standardization using a 36-unit reference  
5. Final dataset validation and cleaning  
6. Rolling average computation for trend smoothing  

Each stage is implemented in a dedicated Jupyter notebook for clarity and
auditability.

---

## Notebook Descriptions

All notebooks are located in the `notebooks/` directory and are intended to be
executed in sequence.

### 1. `01_enrolment_biometric_merge.ipynb`
**Purpose:**  
Combines UIDAI enrolment and biometric datasets, aligns schemas and time
dimensions, and creates derived columns required for downstream analysis.

**Output:**  
An intermediate state-month level dataset used as the base for further cleaning
and aggregation.

---

### 2. `02_demographic_aggregation_layer.ipynb`
**Purpose:**  
Aggregates Aadhaar data into broad demographic age groups and constructs
demographic indicators used for specific analytical insights.

**Note:**  
This dataset supports demographic interpretation and is not the primary
analytical core.

---

### 3. `03_state_monthly_final_cleaning.ipynb`
**Purpose:**  
Standardizes state and Union Territory names by mapping records to a canonical
36-state/UT reference list, resolving inconsistencies and duplicate entries.

**Output:**  
The final cleaned state-monthly dataset used for all core analyses.

---

### 4. `04_demographic_final_cleaning.ipynb`
**Purpose:**  
Applies the same canonical 36-state/UT mapping to the demographic dataset to
ensure consistency across all analytical layers.

**Output:**  
The final cleaned demographic dataset used for reporting and visualization.

---

### 5. `05_state_monthly_rolling_average.ipynb`
**Purpose:**  
Generates rolling aggregates from the final cleaned state-monthly dataset to
smooth short-term volatility and highlight longer-term trends.

**Note:**  
This notebook duplicates the final dataset only to compute derived rolling
metrics; no additional cleaning is performed.

---

## Data Analysis and Visualisation

The analysis produces:
- State-wise demographic composition insights  
- Monthly enrolment and update trend comparisons  
- Stability and volatility assessment using rolling averages  
- Policy-relevant visual summaries and infographics  

Key figures, tables, and code excerpts are included in the consolidated PDF
submitted for hackathon evaluation.

---

## Reproducibility and Maintenance

All analytical outputs presented in the hackathon submission can be reproduced
by executing the notebooks in sequence using the processed datasets provided.

The repository is maintained in working condition in accordance with hackathon
requirements.

---

## Disclaimer

This project is developed solely for academic and hackathon evaluation purposes.
All analyses are performed on **aggregated summaries derived from UIDAI-provided
datasets**. No attempt is made to infer or identify individual behavior.

The authors certify the originality and ownership of the solution and compliance
with all hackathon terms and conditions.

