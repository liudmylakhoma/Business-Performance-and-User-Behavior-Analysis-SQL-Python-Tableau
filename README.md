# Business-Performance-and-User-Behavior-Analysis-SQL-Python-Tableau
End-to-end analysis of an online furniture store's sessions and sales: data extraction from Google BigQuery with SQL, exploratory and statistical analysis in Python (Google Colab), and an interactive Tableau Public dashboard.

**Project link:** https://colab.research.google.com/drive/1Y0C2i5LFqyPU8ByMTSPY0WNzmf11x25o?usp=sharing

**Tableau dashboard:** 

[Business Performance dashboard](https://public.tableau.com/views/BusinessPerformanceAnalysis_17977068718120/BusinessPerformance?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

[User Behavior dashboard](https://public.tableau.com/views/UserBehaviorAnalysis_17977069653250/UserBehavior?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)


**Notebook Language:** Ukrainian

---

## Project goal

Understand where the store's revenue comes from, which segments (countries, channels, devices, registered users) drive it, and whether the differences between those segments are real or just noise. The work is split into three parts:

1. **SQL (BigQuery):** build one analytical dataset from six related tables.
2. **Python:** data profiling, EDA, time-series analysis, correlations, hypothesis tests.
3. **Tableau:** a two-page interactive dashboard with shared, collapsible filters.

## Data

| | |
|---|---|
| Sessions | 349,545 |
| Period | 1 Nov 2020 – 31 Jan 2021 |
| Columns | 18 (5 numeric, 12 categorical, 1 datetime) |
| Purchases | 33,538 (9.6% of sessions) |
| Registered users | 27,945 (8.0% of sessions) |

**Join logic.** Every table is attached with a `LEFT JOIN` starting from `session`, so no session is lost: sessions without an account or without an order stay in the dataset with empty account/product fields. This matters because registered users and buyers are a small share of traffic, while all sessions are needed for conversion and traffic analysis.

## Tools

`SQL (BigQuery)` · `Python` · `Pandas` · `NumPy` · `SciPy` · `Statsmodels` · `Matplotlib` · `Seaborn` · `Google Colab` · `Tableau Public`

## What was done

- **Dataset and profiling:** column types, missing-value analysis with explanations of why values are missing (no purchase, no registration, language not reported), detection of hidden "unknown" values (`(not set)`, `Undefined`, `(data deleted)`).
- **EDA:** top continents and countries, top-10 categories (global vs. the leading country), sales by device type and model, traffic source and channel shares, email verification and unsubscribe rates, conversion by segment, Pareto analysis of products.
- **Time series:** daily sales, 7-day moving average, weekly seasonality, decomposition, dynamics by continent, channel and device.
- **Pivot tables:** channel × device sessions, category × country sales, plus custom pivots for conversion and average order value.
- **Correlations:** sessions vs. sales, sales across continents, channels and top categories. The coefficient (Pearson or Spearman) is chosen automatically after a Shapiro–Wilk normality check, with 95% confidence intervals and significance stars on heatmaps.
- **Hypothesis tests:** Wilcoxon signed-rank, Kruskal–Wallis with Bonferroni-corrected post-hoc tests, Friedman, two-proportion z-test, chi-square with Cramér's V, Fisher's exact test, Mann–Whitney, bootstrap confidence intervals.

## Key findings

- **Geography:** the Americas generate **55%** of sales; the **US alone 44%**. The US and Canada together bring 51% of revenue.
- **Products:** sofas, chairs and beds make up **61%** of sales; **77 of 550 products (14%)** produce 80% of revenue. The category structure in the US is identical to the global one.
- **Conversion is ~10% everywhere.** It does not differ significantly between channels, devices, continents, or between registered and unregistered users. Sales differences between segments come from **traffic volume**, not from buyer quality.
- **Traffic drives revenue:** daily sessions and daily sales correlate at **ρ = 0.90** (still 0.78 on day-to-day changes, so it is not just a shared trend).
- **Seasonality:** strong weekly rhythm (Tuesday–Wednesday best, Sunday ~36% weaker than Wednesday), a mid-December peak (+21% vs. November) and a dip over Christmas and New Year. Only 3 months of data, so yearly seasonality cannot be assessed.
- **Channels:** Organic Search leads (36% of sales), Paid Search 27%, Direct 23%, Social 8%. The share of organic traffic is the same in Europe and the Americas (35.58% vs. 35.59%, p = 0.98).
- **Email base:** 72% of registered users confirmed their email and 17% unsubscribed. Unsubscribed users buy just as much as subscribed ones (p > 0.16).

## Challenges and how they were solved

- **Silent data gap.** Between 28 and 31 January 2021 there are 13,469 sessions but **zero orders** (versus ~380 per day before). The gap would have distorted time series, correlations and tests, so these four days were excluded from sales analysis and the decision was documented in the notebook. The same date filter is applied in Tableau.
- **Choosing the right test.** Daily sales of registered vs. unregistered users are measured on the same days, so the samples are paired: the Wilcoxon signed-rank test was used instead of a plain two-sample test. The result is significant, but the reason is that unregistered users are 11 times more numerous, not that they buy differently (conversion is equal). The notebook explains this distinction.
- **Misleading significance.** One Mann–Whitney test on order value was borderline (p = 0.042), while the bootstrap interval for the mean difference included zero. The conclusion was that there is no practical difference.
- **Tableau filters.** Applying a filter on a field that is empty for non-purchase sessions (such as product category) to all worksheets silently dropped ~90% of sessions and pushed conversion to ~98%. The fix was to keep such filters on the sales-only sheets and to use only fields filled in every session (date, continent, country, device, channel) as global filters. Top-N logic was kept inside single sheets.

## Dashboards (Tableau Public)

Two pages with shared filters (date range, continent, country, device, channel) that can be shown or hidden with a button:

1. **Business Performance:** revenue, orders, sessions, conversion, average order value, revenue map, top-10 categories, daily sales, orders by continent, sales share by channel, channel × device heatmap.
2. **User Behavior:** conversion by channel, registered users and top countries, sessions by device and operating system.
