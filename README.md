# 🏦 Loan Default Scorecard — LightGBM + WoE/IV

## 📌 Description
End-to-end credit scorecard development following the industry-standard
methodology used in banking (Basel II/III compliance). Implements Weight of
Evidence (WoE) encoding, Information Value (IV) feature selection, Logistic
Regression scorecard, and LightGBM as challenger model. Outputs a
points-based credit score on a 300–850 scale (FICO-style).

## 🎯 Objectives
- Select predictive features using Information Value (IV)
- Transform variables using Weight of Evidence (WoE) encoding
- Build a Logistic Regression scorecard (regulatory-compliant, interpretable)
- Train LightGBM as challenger model
- Convert model output to a points-based scorecard (PDO=20, Base=600)
- Evaluate with AUC-ROC and Gini coefficient

## 🛠️ Tech Stack
- Python 3.11
- Pandas, NumPy — data processing & WoE/IV calculation
- Scikit-learn — Logistic Regression, preprocessing
- LightGBM — gradient boosting challenger model
- Matplotlib, Plotly — IV chart & visualizations

## 📊 Dataset
[Give Me Some Credit — Kaggle](https://www.kaggle.com/c/GiveMeSomeCredit)
- 150,000 borrowers | 10 financial features
- Target: SeriousDlqin2yrs (90+ day default within 2 years)
- Default rate: ~6.68%

> ⚠️ Dataset not included in repo. Download from Kaggle and place in `data/raw/cs-training.csv`

## 📈 Results

### Model Performance

| Model | AUC-ROC | Gini |
|-------|---------|------|
| 🏆 Logistic Regression + WoE | **0.8180** | **0.6360** |
| LightGBM + WoE features | 0.8152 | 0.6304 |

> **Industry benchmark:** Gini > 0.60 is considered production-ready
> in retail banking credit scoring (Basel II guidelines).

### Feature Selection — Information Value (IV)

| Feature | IV | Predictive Power |
|---------|-----|-----------------|
| revolving_util | 1.1134 | ⭐ Very Strong |
| past_due_30_59 | 0.4718 | ✅ Strong |
| age | 0.2592 | 🔵 Medium |

> **IV Guide:** < 0.02 Useless · 0.02–0.10 Weak · 0.10–0.30 Medium
> · 0.30–0.50 Strong · > 0.50 Very Strong

### Scorecard Configuration
Scale:      300 – 850 points (FICO-style)
Base Score: 600 points @ 1:50 good:bad odds
PDO:        20 (points to double the odds)
Formula:    Score = Offset - Factor × ln(odds)


**Interpretation:**
- Higher score → lower default risk
- +20 points → odds of being good double
- Score 600 → 1 bad customer per 50 good customers

## 📁 Repository Structure
loan-default-scorecard/
├── data/
│   └── raw/              # cs-training.csv (download from Kaggle)
├── notebooks/
│   └── 01_Loan_Scorecard.ipynb
├── reports/
│   └── figures/
│       └── iv_chart.png  # Information Value by feature
├── src/
│   ├── woe_iv.py
│   ├── scorecard.py
│   └── evaluate.py
├── requirements.txt
├── .gitignore
└── main.py


## 🚀 How to Run
git clone https://github.com/gmespinozar15/loan-default-scorecard
cd loan-default-scorecard
pip install -r requirements.txt


## 📚 References
- Basel Committee on Banking Supervision (2006). *Basel II: International
  Convergence of Capital Measurement and Capital Standards.*
- Siddiqi, N. (2006). *Credit Risk Scorecards.* Wiley.

## 👩‍💻 Author
Gabriela Espinoza — [LinkedIn](www.linkedin.com/in/gabriela-espinoza-a75447388) · [GitHub](https://github.com/gmespinozar15)