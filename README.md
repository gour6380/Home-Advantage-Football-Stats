# Home Field Advantage in European Football: Statistical Analysis

[![Python](https://img.shields.io/badge/Python-3.13-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)

A comprehensive statistical analysis investigating home field advantage in European football leagues using hypothesis testing and data visualization.

## 📊 Project Overview

This project examines whether home field advantage exists in European football by analyzing match data from major leagues spanning 2012-2025. The analysis employs descriptive statistics, visualizations, and rigorous hypothesis testing to quantify and validate the home advantage phenomenon.

**Key Research Question:** Does home field advantage exist in European football leagues?

**Main Findings:**
- ✅ Home teams score **0.32 more goals per match** on average (p < 10⁻⁵⁰)
- ✅ **Small but significant effect size** (Cohen's d = 0.18)
- ✅ Home advantage is **consistent across all major European leagues**
- ✅ Match outcome proportions vary slightly by league, but home advantage persists universally

## 📁 Repository Structure

```
.
├── analysis.ipynb                      # Main Jupyter notebook with all analysis
├── Statistical Analysis Report.pdf     # Final analysis report
├── requirements.txt                    # Python dependencies
├── data/                              # Dataset files
│   ├── games.csv                      # Raw match data
│   ├── cleaned_games.csv              # Cleaned domestic league matches
│   ├── competitions.csv               # League metadata
│   └── ...
└── README.md                          # This file
```

## 🔬 Methodology

### 1. Dataset
- **Source:** [Kaggle Player Scores Dataset](https://www.kaggle.com/datasets/davidcariboo/player-scores)
- **Total Matches:** 74,028 (51,598 domestic league matches analyzed)
- **Temporal Coverage:** July 2012 - April 2025
- **Leagues:** Top European leagues (Premier League, La Liga, Bundesliga, Serie A, Ligue 1, and more)

### 2. Statistical Tests

#### **Test 1: One-Sample t-Test**
- **Hypothesis:** H₀: μ₀ = 0 vs H₁: μ₁ > 0 (goal differential > 0)
- **Result:** t = 21.72, p < 10⁻⁵⁰ → **Reject H₀**
- **Effect Size:** Cohen's d = 0.1755 (small effect)

#### **Test 2: Chi-Square Test of Independence**
- **Hypothesis:** Test association between league and match outcome
- **Result:** χ² = 130.04, p < 10⁻²⁰ → **Reject H₀**
- **Effect Size:** Cramér's V ≈ 0.02 (negligible practical effect)

#### **Test 3: League-Level Analysis**
- Individual t-tests for each of 10 major leagues
- **Result:** All leagues show statistically significant home advantage

### 3. Visualizations
- Goal differential distribution histograms
- Match outcome proportions by league (stacked bar charts)
- League-specific goal differential analysis

## 🛠️ Installation & Usage

### Prerequisites
- Python 3.13+
- Jupyter Notebook

### Setup

1. **Clone the repository:**
```bash
git clone https://github.com/gour6380/Home-Advantage-Football-Stats.git
cd Home-Advantage-Football-Stats
```

2. **Create virtual environment (recommended):**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies:**
```bash
pip install -r requirements.txt
```

4. **Launch Jupyter Notebook:**
```bash
jupyter notebook analysis.ipynb
```

### Running the Analysis

The analysis is fully reproducible. Simply execute all cells in `analysis.ipynb` sequentially:

1. **Data Loading & Cleaning** - Import and preprocess match data
2. **Exploratory Data Analysis** - Descriptive statistics and visualizations
3. **Hypothesis Testing** - Statistical tests with detailed interpretation
4. **Results & Conclusions** - Summary of findings

## 📦 Dependencies

Key libraries used:
- **pandas** (3.0.0) - Data manipulation
- **numpy** (2.4.2) - Numerical operations
- **scipy** (1.17.0) - Statistical tests
- **matplotlib** (3.10.8) - Visualizations
- **seaborn** (0.13.2) - Statistical plotting

See `requirements.txt` for complete list.

## 📈 Key Results

### Overall Statistics
- **Home Goals:** Mean = 1.53, SD = 1.30
- **Away Goals:** Mean = 1.21, SD = 1.17
- **Goal Differential:** Mean = 0.32, SD = 1.81

### Match Outcome Distribution
- **Home Wins:** 46.9%
- **Draws:** 26.2%
- **Away Wins:** 26.9%

### Interpretation
Home teams win **74% more often** than away teams (46.9% vs 26.9%). On average, home teams score approximately **1 extra goal every 3.1 matches**, representing a small but statistically and practically significant advantage.

## 📄 Report

**[Statistical Analysis Report (PDF)](Statistical%20Analysis%20Report.pdf)** - Comprehensive final report

The report includes:
- Detailed methodology and test justifications
- Complete results with statistical interpretations
- Non-technical audience explanations
- Limitations and potential biases
- 14 academic and technical references

## 🎓 Academic Context

This analysis was conducted as part of the **Udacity AI Programming with Python Nanodegree** capstone project. The project demonstrates proficiency in:
- Statistical hypothesis testing
- Data cleaning and preprocessing
- Python scientific computing (pandas, NumPy, SciPy)
- Data visualization
- Technical reporting and documentation

## 📚 References

Key academic sources:
1. Sullivan, G. M., & Feinn, R. (2012). Using Effect Size—or Why the P Value Is Not Enough. *Journal of Graduate Medical Education.*
2. Pollard, R., & Gómez, M. A. (2018). Home Advantage in Football: A Current Review. *The Open Sports Sciences Journal.*
3. McCarrick, D., et al. (2021). Home advantage during the COVID-19 pandemic. *Psychology of Sport and Exercise.*

Full reference list available in the [Statistical Analysis Report (PDF)](Statistical%20Analysis%20Report.pdf).

## 👤 Author

**Gourav Karwasara**  
GitHub: [@gour6380](https://github.com/gour6380)

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Dataset provider: [David Cariboo](https://www.kaggle.com/davidcariboo) (Kaggle)
- Udacity AI Programming with Python Nanodegree program

---

**Repository:** [gour6380/Home-Advantage-Football-Stats](https://github.com/gour6380/Home-Advantage-Football-Stats)
