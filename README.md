# 🏏 IPL Data Analytics & Insights using EDA

Exploratory Data Analysis (EDA) on Indian Premier League (IPL) datasets to uncover
**team strengths**, **toss/venue impact**, **win probabilities**, and **player performance trends**.
Includes clean, reproducible notebooks and ready-to-use plots.

---

## 🚀 Key Highlights
- 📊 **Match & Team EDA:** season-wise win rates, margins, home/away splits
- 🎲 **Toss & Venue Impact:** conditional probabilities (toss→bat/field→win)
- 👥 **Player Insights:** top run-scorers, strike rate vs. consistency, wicket profiles
- 🔎 **Match Situations:** chasing vs. defending trends across seasons
- 📈 **Visuals:** heatmaps, bar/line charts, distribution plots, interactive HTML (Plotly)

---

## 📂 Project Structure
ipl-insights/
│── data/ # Raw/cleaned CSVs (keep <100MB per file)
│── notebooks/ # Jupyter notebooks for EDA
│── scripts/ # Reusable analysis/plot utilities
│── results/ # Exported figures and interactive plots
│── requirements.txt # Dependencies
│── README.md

yaml
Copy code

---

## ⚙️ Setup

```bash
git clone https://github.com/daminidsarma/ipl-insights.git
cd ipl-insights

python -m venv venv
# Windows:
venv\Scripts\activate
# Mac/Linux:
# source venv/bin/activate

pip install -r requirements.txt
Open notebooks in Jupyter / VS Code and run cells.

🛠️ Tech Stack
Python: pandas, numpy, scipy

Viz: matplotlib, seaborn, plotly

Utility: jupyter, scikit-learn (for simple metrics/features)

🌟 Ideas / Next Steps
Win‐probability model (logistic/XGBoost)

Player “form” index across rolling windows

Web dashboard (Streamlit) for interactive exploration