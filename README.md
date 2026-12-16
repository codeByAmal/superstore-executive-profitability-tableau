# Superstore Executive Profitability Report (Tableau)

## Project Overview
An end-to-end exploratory and diagnostic business intelligence dashboard built in **Tableau Public** using the **Sample - Superstore** dataset (`Orders` table). This project investigates why high-revenue product lines and specific geographic regions suffer from negative profitability, pinpointing heavy discounting as the primary root cause and outlining concrete strategic remedies.

🔗 **[Explore the Live Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/amal.aravind/viz/Superstore_Profitability_Dashboard_17974039528730/Dashboard1
)**

---

## Dashboard Preview
![Superstore Executive Profitability Dashboard](images/dashboard_overview.png)

---

## Key Business Findings
1. **High Revenue Does Not Guarantee Profitability:**
   * While **Phones** (~\$330K) and **Chairs** (~\$328K) lead in both revenue and profit, **Tables** (~\$207K sales), **Bookcases** (~\$115K sales), and **Supplies** (~\$47K sales) generate net negative profit despite strong top-line sales volume.
2. **Heavy Discounting Erodes Profit Margins:**
   * The **Discount Impact** scatter plot demonstrates a strong negative correlation between average discount rates and `Profit Ratio`. Sub-categories with average discounts exceeding **20%** (such as *Tables*, *Bookcases*, and *Binders*) consistently fall into negative or near-zero margin territory.
3. **Regional Margin Disparities:**
   * Geographic analysis reveals sharp profitability contrasts across US states—states with aggressive discounting policies (such as **Texas**, **Illinois**, **Ohio**, and **Pennsylvania**) show significant net losses, whereas states with controlled discounting (such as **California**, **New York**, and **Washington**) maintain healthy positive profit ratios.
4. **Seasonal Revenue vs. Profit Divergence:**
   * Monthly trend analysis highlights recurring Q4 revenue spikes (November–December) driven by holiday promotions, where profit margins compress relative to sales volume due to heavy seasonal discounting.

---

## Actionable Business Solutions
1. **Enforce a 20% Discount Cap on Low-Margin Categories:**
   * Require managerial approval for any discount exceeding **20%** on **Furniture** (*Tables*, *Bookcases*) and **Office Supplies** (*Binders*, *Supplies*), as discounts above this threshold consistently push unit economics below break-even.
2. **Restructure Pricing & Bundling for Loss-Making Sub-Categories:**
   * Shift **Tables** and **Bookcases** away from standalone percentage markdowns toward **value-added product bundles** (e.g., bundling *Tables* with high-margin *Chairs* or *Technology* accessories) to protect overall order margins while maintaining volume.
3. **Audit Regional Discount Policies in Underperforming States:**
   * Conduct targeted pricing and freight cost reviews in **Texas**, **Illinois**, **Ohio**, and **Pennsylvania** to eliminate blanket regional promotions and align local discount ceilings with profitable benchmarks like **California** and **New York**.
4. **Optimize Q4 Promotional Strategy:**
   * Replace across-the-board holiday discounting in November and December with **tiered volume incentives** (e.g., discounts triggered only above a minimum cart value) and prioritize promotional visibility for high-margin sub-categories (*Copiers*, *Phones*, *Accessories*).

---

## Dashboard Architecture & Analytical Components

| Visual / Component | Chart Type | Purpose & Analytical Logic |
|---|---|---|
| **Regional Map** | Filled Geographic Map | Displays state-level `Profit Ratio` using a zero-centered diverging color scale (`Orange-Blue Diverging`) with `Sales` in tooltips; acts as an interactive cross-filter for the entire dashboard. |
| **Discount Impact** | Scatter Plot | Plots `AVG(Discount)` against `Profit Ratio` across all 17 `Sub-Category` items colored by `Category` to expose margin erosion from discounting. |
| **Monthly Trend** | Shared-Axis Line Chart | Tracks continuous monthly `Sales` and `Profit` over time to evaluate seasonal growth and margin compression. |
| **Revenue vs Profit** | Sorted Bar Chart | Ranks `Sub-Category` revenue descending while applying a 2-step zero-centered color split on `Profit` to immediately flag loss-making product lines. |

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
* **Interactive Cross-Filtering:** Enabled **Use as Filter** on the `Regional Map` so clicking any state dynamically updates the scatter plot, monthly trend, and sub-category breakdown.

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
1. **View Online:** Open the [Live Tableau Public Dashboard](https://public.tableau.com/app/profile/amal.aravind/viz/Superstore_Profitability_Dashboard_17974039528730/Dashboard1
) directly in your browser.
2. **Interact:** Click any state on the **Regional Map** to filter all charts to that state's performance; click the selected state again to reset the view.
3. **Explore Locally:** Download `Superstore_Profitability_Dashboard.twbx` (packaged workbook) or the raw Excel dataset (`data/sample_superstore.xlsx`) from this repository and open it in **Tableau Desktop** or **Tableau Public Desktop**.
