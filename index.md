# Kansas City vs. National Unemployment: A Statistical Analysis

**Author:**
Ali Efe Isik

**Introduction**

&emsp;&emsp;&emsp;This project investigates whether Kansas City's unemployment rate is statistically different from the national average using monthly data from the Federal Reserve Economic Data (FRED) database. The central research question is: **Is Kansas City's unemployment rate significantly lower than the national average, and has this advantage been consistent over time?**

&emsp;&emsp;&emsp;This question is directly relevant to understanding KC's economic resilience — a key consideration for financial institutions operating in the region. Data was sourced from two FRED series: the Kansas City, MO-KS Metropolitan Statistical Area unemployment rate (KANS129UR) and the U.S. national unemployment rate (UNRATE), covering January 2020 through December 2025.

**Methods**

&emsp;&emsp;&emsp;Monthly unemployment data for both KC and the national average were downloaded from FRED, merged on date, and cleaned to remove missing values. A two-sample Welch's t-test was conducted on the full dataset as well as broken out by year to assess whether the difference between KC and national unemployment rates was statistically significant at each point in time. Descriptive statistics were computed for each year to track how the gap evolved over the study period.

**Descriptive Statistics by Year**

| Year | KC Mean | National Mean | Avg Difference (KC − National) |
|------|---------|---------------|-------------------------------|
| 2020 | 4.70%   | 6.70%         | −2.00%                        |
| 2021 | 4.13%   | 5.35%         | −1.22%                        |
| 2022 | 2.69%   | 3.65%         | −0.96%                        |
| 2023 | 3.02%   | 3.62%         | −0.61%                        |
| 2024 | 3.56%   | 4.03%         | −0.47%                        |
| 2025 | 3.89%   | 4.26%         | −0.37%                        |

&emsp;&emsp;&emsp;KC unemployment was lower than the national average in every single year of the study period. The gap was largest during the COVID-19 recovery in 2020–2021 and has gradually narrowed as the national economy strengthened — suggesting KC recovered faster and more robustly than the nation as a whole.

**Figure 1 — KC vs. National Unemployment Rate (2020–2025)**

<iframe
  src="kc_vs_national_unemployment.html"
  width="100%"
  height="500"
  style="border:none;"
>
  <p>Your browser does not support iframes.</p>
</iframe>

&emsp;&emsp;&emsp;The time series shows KC tracking consistently below the national rate across the entire study period. The gap is most visible during 2021–2022, where KC's rate dipped below 3% while the national rate remained above 3.5%.

**Figure 2 — KC Unemployment Rate Relative to National Average**

<iframe
  src="kc_unemployment_difference.html"
  width="100%"
  height="500"
  style="border:none;"
>
  <p>Your browser does not support iframes.</p>
</iframe>

&emsp;&emsp;&emsp;The difference plot confirms that KC unemployment remained below the national average every month in the dataset — the line never crosses zero. The gap was widest in early 2021 at approximately −2.0 percentage points and has gradually converged toward zero through 2025.

**Figure 3 — Average Annual Unemployment Rate: KC vs. National**

<iframe
  src="kc_vs_national_yearly.html"
  width="100%"
  height="500"
  style="border:none;"
>
  <p>Your browser does not support iframes.</p>
</iframe>

&emsp;&emsp;&emsp;The grouped bar chart makes the year-by-year comparison clear. KC's blue bar falls below the national red bar in every year, with the most dramatic separation occurring in 2020 and 2021 during and immediately after the pandemic.

**Hypothesis Test Results**

&emsp;&emsp;&emsp;A two-sample Welch's t-test was conducted on the full dataset and repeated for each year individually.

**Full Dataset (2020–2025):**
- t = −5.612
- p < 0.0001
- Result: Statistically significant — KC unemployment is significantly lower than the national average

**Yearly Breakdown:**

| Year | KC Mean | National Mean | t-statistic | p-value | Significant? |
|------|---------|---------------|-------------|---------|--------------|
| 2020 | 4.70%   | 6.70%         | —           | —       | N/A (n=1)    |
| 2021 | 4.13%   | 5.35%         | −3.812      | 0.0010  | Yes          |
| 2022 | 2.69%   | 3.65%         | −15.281     | <0.0001 | Yes          |
| 2023 | 3.02%   | 3.62%         | −10.314     | <0.0001 | Yes          |
| 2024 | 3.56%   | 4.03%         | −9.041      | <0.0001 | Yes          |
| 2025 | 3.89%   | 4.26%         | −7.203      | <0.0001 | Yes          |

&emsp;&emsp;&emsp;The 2020 result could not be computed due to only one available data point for that year. Every other year returned a statistically significant result at the 0.05 level, confirming that KC's unemployment advantage over the national average is not due to chance.

**Conclusion**

&emsp;&emsp;&emsp;The data provides strong statistical evidence that Kansas City consistently maintains a lower unemployment rate than the national average. This advantage was most pronounced during the COVID-19 recovery period and has gradually narrowed as the broader U.S. economy strengthened — consistent with KC's historically higher resilience during economic downturns. For financial institutions operating in the KC metro area, these findings suggest a structurally stronger local labor market that may support more stable lending conditions and lower credit risk relative to national benchmarks.

**Tools Used**

Python (Google Colab), pandas, Plotly, SciPy, FRED (Federal Reserve Economic Data)

**Data Sources**

- [KC Unemployment Rate — FRED KANS129UR](https://fred.stlouisfed.org/series/KANS129UR)
- [U.S. National Unemployment Rate — FRED UNRATE](https://fred.stlouisfed.org/series/UNRATE)
