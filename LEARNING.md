# What I Learned: EDA on World Happiness Data

An honest log of what was easy, what tripped me up, and what surprised me.

---

## Data Cleaning

**What I found tricky:**
- Deciding how to handle null values. I went with median imputation because the dataset is small and I didn't want to lose rows. But I learned that in ML, null handling can significantly affect model performance — worth revisiting.

**What I'd do differently:**
- Document WHY each cleaning decision was made inline in the notebook, not after the fact. Future me will thank current me.

---

## Correlation Analysis

**Prior observation (not currently reproducible from this repository):**
An earlier run suggested GDP and social support were both correlated with happiness. The source data and notebook outputs are not checked in, so this observation should be revalidated against the exact dataset before being treated as a finding.

**What surprised me:**
An earlier run suggested a weak correlation for generosity. Without the source data and outputs, this result is unverified. Any proposed explanation is speculative; correlation alone cannot establish why measures are associated.

---

## Visualization

**What worked well:**
- Adding region as a color dimension to scatter plots revealed patterns that plain scatter plots hid
- Saving every chart to `/visuals/` as PNG before `plt.show()` — easy to embed in README

**What I'll improve:**
- Add chart titles and axis labels *before* asking "does this look right?" — I kept fixing them at the end
- Explore Plotly for interactive charts — static PNG is fine for GitHub but interactive would be more impressive

---

## Connection to AI Engineering

This EDA taught me something important: **feature selection is the highest-leverage step in ML**. I spent more time understanding the data than I would spend tuning a model — and that's the right ratio. Garbage in, garbage out.

*Updated: 2026-03*
