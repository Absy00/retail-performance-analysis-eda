# 📊 Retail Performance Analysis (EDA)

Exploratory Data Analysis of retail sales transactions using Python. Identifies patterns, anomalies, and key performance indicators from Superstore dataset.

> ⚠️ **Learning Project** — Built to practice Pandas/data visualization. Analysis is basic.

---

## 🚀 Quick Start

```bash
# Clone
git clone https://github.com/Absy00/retail-performance-analysis-eda.git
cd retail-performance-analysis-eda

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install pandas matplotlib seaborn jupyter

# Run notebook
jupyter notebook retail_eda_analysis.ipynb
```

---

## 🛠 Tech Stack

| Category | Technology |
|----------|------------|
| **Language** | ![Python](https://img.shields.io/badge/-Python_3.x-3776AB?style=flat&logo=python&logoColor=white) |
| **Data** | ![Pandas](https://img.shields.io/badge/-Pandas-150458?style=flat&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/-NumPy-013243?style=flat&logo=numpy&logoColor=white) |
| **Visualization** | ![Matplotlib](https://img.shields.io/badge/-Matplotlib-11557c?style=flat) ![Seaborn](https://img.shields.io/badge/-Seaborn-3776AB?style=flat) |
| **Environment** | ![Jupyter](https://img.shields.io/badge/-Jupyter-F37626?style=flat&logo=jupyter&logoColor=white) |

---

## 📊 Project Flow

```
┌──────────────────┐      ┌──────────────────┐      ┌──────────────────┐
│   Raw CSV Data   │  →   │  Data Cleaning   │  →   │   Visualization  │
│  (Superstore)    │      │  (Pandas)        │      │  (Seaborn/Plt)   │
└──────────────────┘      └──────────────────┘      └──────────────────┘
                                   │
                                   ▼
                          ┌──────────────────┐
                          │  Insights/KPIs   │
                          │  - Sales trends  │
                          │  - Top products  │
                          │  - Anomalies     │
                          └──────────────────┘
```

**Dataset:** `data/Sample - Superstore.csv` (~2.3MB, retail transactions)

---

## 🎓 Lessons Learned

| What I learned | How |
|----------------|-----|
| Pandas DataFrame operations | `.groupby()`, `.pivot_table()`, filtering |
| Data cleaning workflow | Handling missing values, type conversions |
| Statistical visualization | Distribution plots, correlation heatmaps |
| Jupyter Notebook structure | Markdown cells for documentation |

---

## 🔮 Future Improvements

> Things I want to add:

- [ ] **More analysis depth** — Currently just basic aggregations
- [ ] **Interactive charts** — Plotly instead of static Matplotlib
- [ ] **requirements.txt** — Proper dependency management
- [ ] **Export findings** — Summary report as PDF/HTML
- [ ] **Time series analysis** — Trend decomposition, seasonality

---

## 📁 Project Structure

```
retail-performance-analysis-eda/
├── data/
│   └── Sample - Superstore.csv   # Source dataset
├── retail_eda_analysis.ipynb     # Main analysis notebook
├── README.md
└── LICENSE
```

---

## License

MIT