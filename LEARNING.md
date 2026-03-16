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

**Big insight:**
I assumed GDP would dominate. It's strong, but social support is nearly as strong. This matters for AI/ML — if I blindly used GDP as my only feature in a predictive model, I'd leave a lot of signal on the table.

**What surprised me:**
Generosity has almost no correlation with happiness. This felt counterintuitive. Possible explanation: wealthy, happy countries may donate more in absolute terms, but the *proportion* they give (relative to income) doesn't track happiness. Context matters when interpreting correlations.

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
