# Perceived Organizational Support, Organizational Commitment, and Turnover Intention Among Healthcare Workers in Public Hospitals, Kumasi Metropolis, Ghana

A quantitative study examining  how perceived organizational support (POS) influences turnover intention (TI) among 210 healthcare workers in public hospitals in Kumasi, Ghana, with a focus on the moderating and mediating role of organizational commitment (OC).


## Project Description

This repository contains the full R-based data analysis for a cross-sectional study examining the organizational factors shaping turnover intentions in resource-constrained public hospitals. Guided by Social Exchange Theory, the study investigates how support from the organization affects worker commitment and their intention to leave.
The analysis integrates moderation, mediation, factor analysis, and robust regression diagnostics, offering a methodological template for organizational psychology and health workforce research in low- and middle-income countries.



## Research Questions & Hypotheses

- RQ1: What is the relationship between perceived organizational support (POS) and turnover intention (TI)?
- RQ2: What is the relationship between organizational commitment (OC) and turnover intention (TI)?
- RQ3: What is the relationship between perceived organizational support (POS) and organizational commitment (OC)?
- RQ4: Does organizational commitment moderate (and mediate) the relationship between POS and TI?

All four hypotheses (H1–H4) were supported.

## Dataset

- **Source**: Primary cross-sectional survey conducted in 2025
- **Sample**: N = 210 (clinical + non-clinical staff)
- Setting: Government hospitals in Kumasi Metropolis, Ghana

- **Variables**:
  - Demographic characteristics (age, sex, education, tenure, marital status)
  - Perceived Organizational Support (11 items, adapted Eisenberger et al.)
  - Organizational Commitment (9 items, adapted Meyer & Allen)
  - Turnover Intention (9 items)
  - Open-ended item on needed organizational support
- No individual-level identifying or sensitive information is included

Raw data is not publicly shared due to ethical restrictions; aggregated/synthetic data or cleaned analysis dataset available upon reasonable request.

## Methods Used
**Scale & Reliability**
- Cronbach’s α
- Exploratory Factor Analysis (EFA)
- Item reverse-scoring diagnostics
**Descriptive & Inferential Stats**
- Summary tables
- Normality tests (Shapiro–Wilk, skewness/kurtosis)
- Pearson & Spearman correlations
**Regression Modelling**
- Hierarchical multiple regression
- Interaction terms (POS × OC)
- Simple slopes analysis
- Johnson–Neyman intervals
**Mediation Analysis**
- lavaan structural equation modelling
- Bootstrapped indirect effects (1,000 resamples)
- Diagnostics
- VIF (multicollinearity)
- Residual plots
- Breusch–Pagan (heteroskedasticity)
- Durbin–Watson (autocorrelation)
- Influence measures (Cook’s D, leverage)
**Visualizations**
- Interaction plots
- Correlation matrices
- Predicted probability curves
- Distribution plots
All analyses were performed in R through an R Markdown workflow.


## Key Findings

- POS (M = 2.81), OC (M = 2.90), and TI (M = 3.00) indicate overall low support, moderate commitment, and high turnover intention.
- Due to reverse-worded items, raw correlations appear counter-intuitive—but correct interpretation shows:
  Lower POS → Higher TI
  Lower OC → Higher TI
- OC is a significant moderator of the POS–TI relationship:
 When OC is low, POS strongly predicts TI
 When OC is high, the effect of POS on TI becomes negligible
- OC partially mediates POS → TI (indirect effect β = 0.23, p < .001)
- Significant demographic differences:
Younger workers show higher turnover intention
Female employees report higher TI than males
- Most requested organizational improvements:
Financial support, tools/equipment, career development opportunities

- Moderate perceived support (M = 2.81), commitment (M = 2.Download90), and relatively high turnover intention (M = 3.00) on 5-point scales
- Counter-intuitive positive correlations due to negatively worded items (higher raw scores = lower actual support/commitment)
- After reversing interpretation: lower POS and lower OC strongly predict higher turnover intention
- Organizational commitment significantly moderates the POS–TI relationship (ΔR² = 5.8%, p = .004): the link is strong when commitment is low, but disappears when commitment is high
- Partial mediation by OC in the POS → TI pathway (indirect effect β = 0.23, p < .001)
- Younger employees and females show significantly higher turnover intention
- Financial and technical support were the most frequently requested improvements

## Folder Structure

📁 Folder Structure
├── data/                 # Cleaned  datasets
├── scripts/              # R scripts for analysis
├── README.md             # This file
└── analysis.Rmd          # Full reproducible R Markdown workflow
🔁 Reproducibility
Install required packages:
install.packages(c(
  "dplyr", "tidyr", "ggplot2", "psych", "car", "lmtest",
  "broom", "lavaan", "interactions", "kableExtra"
))
To reproduce:
Clone the repository
Place the cleaned dataset in the data/ folder
Open analysis.Rmd in RStudio
Click Knit or run:
rmarkdown::render("analysis.Rmd")
The full HTML/PDF report will be generated.
👤 Author
Ankomah Lawrence Sei
BSc Statistics, KNUST
