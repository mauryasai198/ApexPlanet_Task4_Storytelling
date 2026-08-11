# Hypothesis Testing Summary
**ApexPlanet Software Pvt Ltd — Data Analytics Internship | Task 4**

Significance level: **alpha = 0.05**
Dataset: 1,000 sales transactions | 947 unique customers

---

## H1: Do Male and Female customers spend differently?
- **Test:** Welch's Two-Sample T-test
- **H0:** Male AOV = Female AOV
- **H1:** Male AOV != Female AOV
- Male AOV: Rs.141,807 (n=511) | Female AOV: Rs.136,883 (n=489)
- T-statistic: 0.6826 | P-value: 0.4950
- 95% Confidence Interval: [-2,156, 12,005]
- **Result: FAIL TO REJECT H0** — No statistically significant difference in spending by gender (p=0.4950 > 0.05)
- **Business Conclusion:** Marketing campaigns need not be heavily gender-targeted. Both segments respond similarly to price points.

---

## H2: Does Electronics have a higher AOV than other categories?
- **Test:** Welch's Two-Sample T-test (one-tailed)
- **H0:** Electronics AOV = Other Categories AOV
- **H1:** Electronics AOV > Other Categories AOV
- Electronics AOV: Rs.143,442 (n=354) | Others AOV: Rs.137,184 (n=646)
- T-statistic: 0.8179 | P-value: 0.4137
- 95% Confidence Interval: [-822, 13,339]
- **Result: FAIL TO REJECT H0** — Electronics AOV is not statistically higher than other categories (p=0.4137 > 0.05)
- **Business Conclusion:** Electronics leads in revenue due to volume of orders, not dramatically higher per-order value.

---

## H3: Are Weekend sales higher than Weekday sales?
- **Test:** Welch's Two-Sample T-test
- **H0:** Weekend AOV = Weekday AOV
- **H1:** Weekend AOV != Weekday AOV
- Weekend AOV: Rs.133,233 (n=288) | Weekday AOV: Rs.141,894 (n=712)
- T-statistic: -1.0911 | P-value: 0.2757
- 95% Confidence Interval: [-15,741, -1,580]
- **Result: FAIL TO REJECT H0** — No significant difference between weekend and weekday spending (p=0.2757 > 0.05)
- **Business Conclusion:** Promotions can run any day of the week — no need to concentrate campaigns on weekends.

---

## H4: Is category preference independent of gender?
- **Test:** Chi-Squared Test of Independence
- **H0:** Category preference is independent of gender
- **H1:** Category preference depends on gender
- Chi-squared: 9.0936 | P-value: 0.0588 | Degrees of freedom: 4
- **Result: FAIL TO REJECT H0** — Category preference is independent of gender (p=0.0588 > 0.05)
- **Business Conclusion:** Both male and female customers buy across all categories equally — no gender-specific category dominance.

---

## Overall Summary Table

| Hypothesis | Test | P-value | Result | Business Action |
|---|---|---|---|---|
| H1: Gender vs AOV | T-test | 0.4950 | Fail to Reject H0 | Gender-neutral pricing |
| H2: Electronics AOV | T-test | 0.4137 | Fail to Reject H0 | Focus on Electronics volume |
| H3: Weekend vs Weekday | T-test | 0.2757 | Fail to Reject H0 | Any-day promotions |
| H4: Gender vs Category | Chi-squared | 0.0588 | Fail to Reject H0 | Unified category marketing |

**Key Insight:** All 4 hypotheses failed to reject H0 at alpha=0.05, meaning the observed differences
are not statistically significant. This is a valuable finding — it tells us the business does not need
to segment campaigns by gender or day of week, simplifying marketing strategy significantly.
