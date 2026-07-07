# Titanic EDA — Synthetic Dataset Exploratory Data Analysis

An exploratory data analysis (EDA) project that generates a **synthetic, Titanic-like passenger dataset** and walks through a full set of standard EDA visualizations: distributions, outlier detection, categorical breakdowns, correlations, and survival-pattern analysis.

No external dataset download is required — the notebook generates its own reproducible synthetic data (891 passengers, seeded for reproducibility) with realistic relationships between class, age, fare, gender, and survival.

## What it does

`notebooks/titanic_eda.ipynb` defines a `TitanicEDA` class that:

1. **Generates data** — passenger class, survival, gender, age, fare, siblings/spouses aboard, parents/children aboard, and embarkation port, with class-conditioned distributions and ~5% injected missing values (to mimic real-world messiness).
2. **Visualizes distributions** — histograms with mean/median overlays for all numeric columns.
3. **Detects outliers** — boxplots (overall and by passenger class) with IQR-based outlier counts.
4. **Breaks down categoricals** — bar charts for class, gender, and embarkation port with percentage labels.
5. **Explores relationships** — a 4x4 pair plot of numeric features colored by survival, plus a correlation heatmap.
6. **Highlights key patterns** — scatter plots of age vs. fare and age vs. class, both colored by survival outcome.
7. **Summarizes findings** — a printed list of observations (e.g. the effect of class, gender, and age on survival).

All plots are saved as PNG files to `outputs/` and also rendered inline in the notebook.

## Sample Output

<p align="center">
  <img src="outputs/titanic_count_plots.png" width="90%" alt="Categorical distributions"><br/>
  <em>Passenger class, gender, and embarkation port distributions</em>
</p>

<p align="center">
  <img src="outputs/titanic_correlation_heatmap.png" width="55%" alt="Correlation heatmap"><br/>
  <em>Correlation heatmap of numeric features and survival</em>
</p>

More outputs (histograms, boxplots, pair plot, scatter plots) are in the [`outputs/`](outputs) folder.

## Project Structure

```
titanic-eda/
├── notebooks/
│   └── titanic_eda.ipynb     # Main analysis notebook (data generation + all visualizations)
├── outputs/                  # Generated plots (PNG), committed as sample results
├── requirements.txt          # Python dependencies
├── .gitignore
├── LICENSE
└── README.md
```

## Getting Started

### Prerequisites
- Python 3.9+

### Setup

```bash
# Clone the repository
git clone <your-repo-url>
cd titanic-eda

# (Optional) create a virtual environment
python3 -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Run

```bash
jupyter notebook notebooks/titanic_eda.ipynb
```

Run all cells. The notebook will regenerate the dataset (same output every time, thanks to the fixed random seed) and re-save all plots into `outputs/`.

## Notes

- The dataset is **entirely synthetic** — it's generated in-notebook using NumPy with distributions designed to resemble the real Titanic dataset, not sourced from Kaggle or any external file. This makes the project fully self-contained and reproducible with no data download step.
- Random seed is fixed (`seed=42`), so results and plots are deterministic across runs.
- Generated PNGs in `outputs/` are committed to the repo so the plots above render directly on GitHub without needing to run the notebook first.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
