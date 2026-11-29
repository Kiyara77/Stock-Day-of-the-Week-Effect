# Day-of-the-Week Effect in Stock Returns

A data analysis project investigating the **day-of-the-week effect** in Chinese stock market returns, using the Shanghai Composite Index (SSE) and Shanghai Pudong Development Bank (SPDB) as case studies.

---

## 📌 Overview

The **day-of-the-week effect** refers to the empirical observation that stock returns may differ systematically across weekdays. If such an effect exists significantly, investors could potentially earn abnormal returns based on trading day alone — contradicting the weak-form efficient market hypothesis. If the test is not significant, it suggests the market has already incorporated publicly available information.

This project analyzes daily price data through visualization and **One-way ANOVA** to test whether such a pattern exists in the A-share market.

---

## 📊 Data Source

- **Excel file**: `24108108Hong.xlsx` (worksheet: `Sheet1`)
- **Columns used**:
  - `Date` — trading date (format: `MM/DD/YY`)
  - `上证指数` — closing price of the Shanghai Composite Index
  - `浦发银行` — closing price of SPDB stock

> **Note**: The dataset contains trading days only (weekends and public holidays excluded).
> **Sample period**: 2025.11.27 – 2026.03.25, covering **77 trading days** of closing prices, yielding **76 daily return observations**.

---

## 🔧 Methodology

### 1. Data Cleaning
- Extract relevant columns (`Date`, `上证指数`, `浦发银行`)
- Convert `Date` to `datetime` format
- Drop missing values (`dropna`) and record sample size before and after

### 2. Feature Engineering
- Compute daily simple returns:

  $$R_t = \frac{P_t - P_{t-1}}{P_{t-1}}$$

- Assign weekday codes: `Monday = 1, ..., Friday = 5`

### 3. Visualization
- Reshape data into long format (`melt`)
- Plot boxplots of daily returns by weekday for both assets using `seaborn`
- Add a horizontal dashed line at `Return = 0` as a zero-return benchmark to visually assess whether group medians deviate systematically from zero

### 4. Hypothesis Testing (One-way ANOVA)
- **Null hypothesis** $H_0$: $\mu_1 = \mu_2 = \mu_3 = \mu_4 = \mu_5$ (no significant difference in mean returns across the five trading days)
- **Alternative hypothesis** $H_1$: at least one trading day has a different mean return
- **Significance level**: $\alpha = 0.05$
- **Method**: `scipy.stats.f_oneway`, applied separately to the SSE index and SPDB stock
- **Decision rule**: if $p > 0.05$, fail to reject $H_0$ — no significant day-of-the-week effect detected

---

## 📈 Key Outputs

- Descriptive statistics of returns by weekday (mean, variance, median, IQR, outliers)
- Boxplot distributions of returns by weekday, with the `Return = 0` reference line
- ANOVA test results: F-statistics and p-values
- Comparison between the market index (SSE) and the individual stock (SPDB)

---

## ✅ Main Results

| Asset | F-value | p-value | Conclusion |
|---|---|---|---|
| Shanghai Composite Index (SSE) | 0.715 | 0.585 | Not significant; fail to reject $H_0$ |
| SPDB Stock | 0.021 | 0.999 | Not significant; fail to reject $H_0$ |

Within the sample period **2025.11.27 – 2026.03.25**, neither asset exhibited a statistically significant day-of-the-week effect.

> **Boundary of the conclusion**: A non-significant ANOVA result only means "fail to reject $H_0$"; it does **not** positively prove market efficiency. The sample size is small ($n = 76$), giving limited statistical power, and the assumptions of normality and homogeneity of variance were not verified. Therefore, the conclusion should not be extrapolated to longer periods or other assets.

---

## ▶️ How to Run

1. Place the data file at the specified path, or update the file path in the script.
2. Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scipy openpyxl
