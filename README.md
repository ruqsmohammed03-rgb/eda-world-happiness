# EDA: World Happiness Report 🌍

An exploratory data analysis of the [World Happiness Report](https://worldhappiness.report/) dataset — uncovering what actually predicts human happiness across countries, and what that means for the world.

> **Why I chose this:** I wanted to practice EDA on a dataset with real human meaning — not just numbers, but questions about society, economy, and wellbeing. It also gave me practice with multiple variable types: continuous scores, categorical regions, and time series trends.

---

## 🔍 Questions I Explored

1. Which countries are consistently happiest — and which are falling behind?
2. What factors correlate most strongly with happiness? (GDP? Social support? Freedom?)
3. How has global happiness trended over time?
4. Are there regional clusters? Do neighboring countries share happiness patterns?
5. **For the AI angle:** Which features would be most useful for predicting a country's happiness score?

---

## 📊 Key Findings

### Finding 1: Social Support > GDP
GDP per capita is often cited as the driver of happiness, but social support (having someone to count on) shows a stronger correlation in this dataset. This has implications for policy — and for which features to prioritize in a predictive model.

### Finding 2: Regional Clustering is Real
Nordic countries form a tight cluster at the top. Sub-Saharan Africa clusters at the bottom — but with high variance, meaning the story is more complex than regional averages suggest.

### Finding 3: Freedom Matters More Than You'd Expect
The freedom to make life choices ranks higher in feature importance than generosity or perceptions of corruption. Small finding, big implication.

## Important limitation

The findings are exploratory associations, not causal effects. Country-level correlation can be affected by omitted variables and overlapping measures of economic, social, and institutional conditions.

---

## 🗂️ Project Structure

```
eda-world-happiness/
├── README.md
├── LEARNING.md              ← my honest reflections
├── data/
│   ├── raw/                 ← original dataset, untouched
│   └── cleaned/             ← after handling nulls, types, outliers
├── notebooks/
│   └── world_happiness_eda.ipynb   ← full analysis
├── visuals/                 ← exported charts (PNG)
└── requirements.txt
```

---

## 📈 Sample Visualizations

> *(Add screenshots of your charts here once generated)*
> Example: `![Happiness vs GDP](visuals/happiness_vs_gdp.png)`

---

## 🏃 How to Run

```bash
git clone https://github.com/ruqsmohammed03-rgb/eda-world-happiness.git
cd eda-world-happiness
pip install -r requirements.txt
jupyter notebook notebooks/world_happiness_eda.ipynb
```

---

## 📦 Dataset

- Source: [World Happiness Report](https://www.kaggle.com/datasets/unsdsn/world-happiness)
- Years covered: 2015–2023
- Variables: Happiness Score, GDP per capita, Social support, Life expectancy, Freedom, Generosity, Corruption

---

## 🔗 What's Next

The feature importance analysis in this EDA directly informs my next project — building a **machine learning model to predict happiness scores** from country indicators.
