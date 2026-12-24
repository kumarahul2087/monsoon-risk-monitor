# Monsoon Risk Monitor (1901–2017)

An interactive climate risk dashboard, analytical notebook, and policy briefing analyzing **117 years of India Meteorological Department (IMD) sub-divisional monsoon rainfall data** to identify regions with high inter-annual volatility and long-term rainfall decline.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| **`monsoon_risk_monitor.html`** | Interactive, zero-backend web dashboard built with Chart.js, PapaParse, SheetJS, Tailwind CSS, and Gemini AI. |
| **`Sub_Division_IMD_2017.csv`** | Source dataset: raw IMD sub-divisional monthly rainfall records (1901–2017). |
| **`Sub_Division_IMD_2017_imputed_highlighted.xlsx`** | Cleaned Excel dataset with missing rainfall values imputed in python (linear interpolation with median fallback) and highlighted. |
| **`rainfall_data_imputation.ipynb`** | Jupyter Notebook performing missing-data imputation and exporting the highlighted Excel workbook. |
| **`monsoon_risk_monitor.ipynb`** | Jupyter Notebook containing exploratory data analysis (EDA) and statistical verification. |
| **`Prioritizing India's Drought-Resilience Funding.pptx`** | Executive policy presentation summarizing key findings and drought-funding priorities. |

---

## Key Dashboard Features

* **In-Browser CSV & Excel Processing:** Upload either **`Sub_Division_IMD_2017.csv`** or **`Sub_Division_IMD_2017_imputed_highlighted.xlsx`** directly via the **Upload CSV / Excel** button—no server or setup required.
* **Dynamic Year-Range Filtering:** Dual slider (`1901–2017`) that filters both charts and recalculates subdivision normals, monsoon share, swing (CV), deficit counts, and missing years in real time.
* **Interactive Visualizations (Chart.js):**
  * **Headline Risk Cards:** Worst national monsoon year, highest inter-annual swing, and steepest 30-year decline (`1958–1987` vs. `1988–2017`).
  * **National Deficit Bar Chart:** Click any bar to inspect every deficient subdivision ($\ge 20\%$ below normal) for that year.
  * **Sub-Divisional Trajectory Chart:** Compare two subdivisions side-by-side against their long-term normals with deficient years highlighted.
* **Sortable Risk Matrix Table:** Tracks normal JJAS, monsoon share, swing (CV), epoch deficit counts, % change in average JJAS, and missing years per subdivision.
* **Grounded AI Features (Gemini):**
  * **Explain this region:** Generates a 4-sentence District Collector briefing using only the selected subdivision's computed metrics.
  * **Ask the data:** Plain-English Q&A over the full summary table, answering strictly from quoted figures (or replying `"That is not in this data"` for out-of-scope queries).

---

## How to Run Locally

1. Clone or download this repository.
2. Open **`monsoon_risk_monitor.html`** in any modern web browser.
3. Click **Upload CSV / Excel** in the top-right corner and select **`Sub_Division_IMD_2017_imputed_highlighted.xlsx`** (or the raw **`Sub_Division_IMD_2017.csv`**).

> **Note:** To view the Python workflows, open `rainfall_data_imputation.ipynb` or `monsoon_risk_monitor.ipynb` in Jupyter Notebook, VS Code, or Google Colab.

---

## Data Source

**India Meteorological Department (IMD)** — *Sub Divisional Monthly Rainfall 1901 to 2017*, via [data.gov.in](https://data.gov.in).
