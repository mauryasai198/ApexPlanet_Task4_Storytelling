# Data Storytelling & Statistical Validation — ApexPlanet Sales Dataset

**ApexPlanet Software Pvt Ltd — Data Analytics Internship | Task 4**

Synthesizing all findings from Tasks 1-3 into a compelling business narrative, validated with 4 statistical hypothesis tests.

---

## 🎯 Objective

Structure all findings from Tasks 1–3 into a cohesive data story for a business audience, build a professional presentation deck, and validate key findings using statistical hypothesis testing.

---

## 📁 Repository Structure

```
.
├── cleaned_sales_dataset.csv         # Dataset (from Task 1)
├── hypothesis/
│   └── hypothesis_testing.py         # 4 hypothesis tests (T-test + Chi-squared)
├── presentation/
│   └── ApexPlanet_Task4_Presentation.pptx   # 6-slide professional deck
├── reports/
│   └── hypothesis_testing_summary.md # Full results with business conclusions
├── requirements.txt
└── README.md
```

---

## 📖 The Data Story (4-Part Narrative)

| Part | Task | Key Finding |
|---|---|---|
| 01 | Data Wrangling | 1,000 records cleaned, 12 → 27 columns engineered |
| 02 | EDA & Insights | Electronics = 35% revenue, Unit Price is top driver |
| 03 | RFM Segmentation | 5.5% repeat rate — retention is the #1 growth lever |
| 04 | Statistical Validation | All 4 hypotheses failed to reject H0 at alpha=0.05 |

---

## 🧪 Hypothesis Testing Results

| Hypothesis | Test | P-value | Result |
|---|---|---|---|
| Male AOV = Female AOV | Welch's T-test | 0.4950 | Fail to Reject H0 |
| Electronics AOV = Others | Welch's T-test | 0.4137 | Fail to Reject H0 |
| Weekend AOV = Weekday AOV | Welch's T-test | 0.2757 | Fail to Reject H0 |
| Category independent of Gender | Chi-Squared | 0.0588 | Fail to Reject H0 |

**Key Insight:** All 4 hypotheses failed to reject H0 — the business does NOT need to segment campaigns by gender or day of week, simplifying marketing strategy significantly.

---

## 🚀 How to Run

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run hypothesis testing
python hypothesis/hypothesis_testing.py
```

Then open `presentation/ApexPlanet_Task4_Presentation.pptx` to view the full slide deck.

---

## 💼 Business Recommendations

1. **Fix retention** — 5.5% repeat rate is the single biggest growth gap
2. **Win back At-Risk customers** — 218 customers with a time-limited offer
3. **Double down on Electronics** — grow via volume and bundling
4. **Simplify marketing** — no gender or day-of-week segmentation needed

---

## 🛠️ Tools Used

- **Python** — pandas, NumPy, SciPy (T-test, Chi-squared)
- **PowerPoint** — 6-slide professional presentation deck

---

## 👤 Author

**[Datrak.MauryaSai]** — Data Analytics Intern, ApexPlanet Software Pvt Ltd
💻 [github.com/mauryasai198](https://github.com/mauryasai198)
