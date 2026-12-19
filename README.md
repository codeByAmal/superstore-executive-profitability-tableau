# Superstore Executive Profitability Report (Tableau)

## Project Overview
An end-to-end exploratory and diagnostic business intelligence dashboard built in **Tableau Public** using the **Sample - Superstore** dataset (`Orders` table, US orders). This project investigates why high-revenue product lines and specific geographic regions suffer from negative profitability, pinpointing heavy discounting as the primary root cause and outlining concrete strategic remedies.

🔗 **[Explore the Live Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/amal.aravind/viz/Superstore_Profitability_Dashboard_17974039528730/Dashboard1)**

---

## Dashboard Preview
![Superstore Executive Profitability Dashboard](images/dashboard_overview.png)

---

## Key Business Findings
1. **High Revenue Does Not Guarantee Profitability:**
   * **Phones** (\$330K) and **Chairs** (\$328K) lead in revenue, but profit comes from elsewhere: **Copiers** (\$55.6K), **Phones** (\$44.5K) and **Accessories** (\$41.9K) lead in profit, while Chairs earn only an 8.1% margin. **Tables** (\$207K in sales), **Bookcases** (\$115K in sales) and **Supplies** (\$47K in sales) generate net negative profit despite strong top-line volume.
2. **Heavy Discounting Erodes Profit Margins:**
   * The **Discount Impact** scatter plot shows a negative correlation (r = -0.52) between average discount rates and `Profit Ratio`. Sub-categories with average discounts above **20%** (such as *Tables*, *Bookcases* and *Machines*) fall into negative or near-zero margin territory. *Binders* (37% average discount) stays profitable at about 15%, but well below the 18% sub-category average.
3. **Regional Margin Disparities:**
   * Geographic analysis reveals sharp profitability contrasts across US states. All ten loss-making states, including **Texas**, **Illinois**, **Ohio** and **Pennsylvania**, average discounts of roughly 28-39%, while states with controlled discounting (such as **California**, **New York** and **Washington**, at about 5-7%) maintain healthy positive profit ratios.
4. **Seasonal Revenue vs. Profit Divergence:**
   * Monthly trend analysis shows recurring Q4 revenue spikes (September-December), with profit margins compressing relative to sales volume most clearly in Q4 2026 (about 9.8% margin versus about 14.6% in Q1-Q3 2026).

---

## Actionable Business Solutions
1. **Enforce a 20% Discount Cap:**
   * Require managerial approval for any discount exceeding **20%**, starting with **Furniture** (*Tables*, *Bookcases*) and **Machines**, as discounts above this threshold consistently push unit economics below break-even. *Supplies* loses money at a low discount rate, so it needs a separate cost and list-price review.
2. **Restructure Pricing & Bundling for Loss-Making Sub-Categories:**
   * Shift **Tables** and **Bookcases** away from standalone percentage markdowns toward **value-added product bundles** (e.g., bundling *Tables* with high-margin *Chairs* or *Technology* accessories) to protect overall order margins while maintaining volume.
3. **Audit Regional Discount Policies in Underperforming States:**
   * Conduct targeted pricing and freight cost reviews in **Texas**, **Illinois**, **Ohio** and **Pennsylvania** to eliminate blanket regional promotions and align local discount ceilings with profitable benchmarks like **California** and **New York**.
4. **Optimize Q4 Promotional Strategy:**
   * Replace across-the-board year-end discounting with **tiered volume incentives** (e.g., discounts triggered only above a minimum cart value) and prioritize promotional visibility for high-margin sub-categories (*Copiers*, *Accessories*, *Paper*).

---

## Dashboard Architecture & Analytical Components

| Visual / Component | Chart Type | Purpose & Analytical Logic |
|---|---|---|
| **Regional Map** | Filled Geographic Map | Displays state-level `Profit Ratio` using a zero-centered diverging color scale (`Orange-Blue Diverging`) with `Sales` in tooltips; acts as an interactive cross-filter for the entire dashboard. |
| **Discount Impact** | Scatter Plot | Plots `AVG(Discount)` against `Profit Ratio` across all 17 `Sub-Category` items colored by `Category` to expose margin erosion from discounting. |
| **Monthly Trend** | Dual-Axis Line Chart | Tracks continuous monthly `Sales` and `Profit` over time to evaluate seasonal growth and margin compression. |
| **Revenue vs Profit** | Sorted Bar Chart | Ranks `Sub-Category` revenue descending while applying a zero-centered color split on `Profit` to immediately flag loss-making product lines. |

---

## Technical Highlights & Calculated Fields
* **Weighted Profit Ratio (`Profit Ratio`):**
  ```tableau
  SUM([Profit]) / SUM([Sales])
  ```
  *Uses aggregate `SUM()` functions rather than row-level averages to ensure accurate weighted margin calculations across dynamic filter selections.*

* **Discount Tier Segmentation (`Discount Flag`):**
  ```tableau
  IF [Discount] = 0 THEN "No Discount"
  ELSEIF [Discount] <= 0.20 THEN "Low Discount (1-20%)"
  ELSE "Heavy Discount (>20%)"
  END
  ```

* **Zero-Centered Diverging Scales:** Configured custom center points at `0` on diverging color palettes so break-even thresholds remain visually accurate instead of defaulting to dataset midpoints.
* **Interactive Cross-Filtering:** Enabled **Use as Filter** on the `Regional Map` so clicking any state dynamically updates the scatter plot, monthly trend and sub-category breakdown.

---

## Repository Structure
```text
Superstore-Executive-Profitability-Tableau/
├── README.md
├── Superstore_Profitability_Dashboard.twbx
├── Superstore_Executive_Profitability_Report.pdf
├── data/
│   └── sample_superstore.xlsx
└── images/
    ├── dashboard_overview.png
    └── dashboard_texas_filter.png
```

---

## Dataset & How to Use
1. **View Online:** Open the [Live Tableau Public Dashboard](https://public.tableau.com/app/profile/amal.aravind/viz/Superstore_Profitability_Dashboard_17974039528730/Dashboard1) directly in your browser.
2. **Interact:** Click any state on the **Regional Map** to filter all charts to that state's performance; click the selected state again to reset the view.
3. **Explore Locally:** Download `Superstore_Profitability_Dashboard.twbx` (packaged workbook) or the raw Excel dataset (`data/sample_superstore.xlsx`) from this repository and open it in **Tableau Desktop** or **Tableau Public Desktop**.

---

## Related Project
For a deeper, report-backed version of this analysis (SCR report, scenario modelling and a quantified discount policy), see [Meridian Profitability & Discount Audit](https://github.com/codeByAmal/meridian-profitability-discount-audit).
