# customer-segmentation-ml
Python notebook for customer segmentation using ML
├─ README.md
├─ requirements.txt
├─ .gitignore
├─ notebooks/
│  └─ customer_segmentation.ipynb   # create via “Add file → Upload files” after saving locally
└─ data/                            # empty (kept out of git by .gitignore)
# Customer Segmentation with ML (Python)

Lightweight, business-first example of using **Python + scikit-learn** to segment customers and surface revenue actions.
- **Why it matters:** Segmentation improves targeting, pricing, and retention.
- **Tech:** Python, Pandas, scikit-learn (KMeans), PCA, Matplotlib.
- **Data:** Generates a synthetic dataset if `data/customers.csv` is not present.

## Quick Start
1) Clone or download this repo.
2) `pip install -r requirements.txt`
3) Run `notebooks/customer_segmentation.ipynb` end-to-end.
   - If `data/customers.csv` exists, the notebook uses it.
   - Otherwise it will **auto-generate synthetic data**.

## Notebook Outline
- Load or generate data (Age, Income, Tenure, Order_Freq, AOV, CLV, Churn_Flag)
- Clean & scale features
- **KMeans** clustering + model selection (elbow / silhouette)
- **PCA** 2D visualization
- Segment profiling & **business actions**
- Save outputs: `segment_summary.csv`, `customer_segments.csv`

## Business Outcomes (example)
- Targeted upsell to high-CLV / low-frequency segment → +8–12% revenue lift
- Churn-prevention offer for high-risk segment → -10–15% churn in pilot

## Files
- `notebooks/customer_segmentation.ipynb` – main analysis
- `requirements.txt` – package list
- `.gitignore` – ignore large/local files
- `data/` – place `customers.csv` here if you have your own data

## Sample Schema (optional `customers.csv`)
`customer_id, age, income, tenure_months, order_freq_30d, avg_order_value, clv, churn_flag`

## License
MIT
