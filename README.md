# Task 2: Exploratory Data Analysis (Titanic Dataset)

**Objective:** Understand the data using statistics and visualizations.
**Tools:** Pandas, Matplotlib, Seaborn, Plotly

## Files
- `Titanic_EDA.ipynb` - the full analysis (with outputs)
- `data/Titanic-Dataset.csv` - dataset
- `images/` - saved plots


## Task checklist
| Task point | Done in notebook |
|---|---|
| 1. Summary statistics (mean, median, std) | Step 1: `describe()`, mean/median/std/skew, missing values |
| 2. Histograms and boxplots | Step 2: for Age, SibSp, Parch, Fare |
| 3. Pairplot / correlation matrix | Step 3: heatmap and pairplot |
| 4. Patterns, trends, anomalies | Step 4: survival rates, age vs survival, interactive Plotly scatter, outliers |
| 5. Feature-level inferences | Step 5: summary of what each feature tells us |

## Key findings
- 891 passengers; 38% survived.
- Sex is the strongest factor: women 74% survived, men 19%.
- Class matters: 1st 63%, 2nd 47%, 3rd 24%.
- Fare is right-skewed with outliers (3 fares about 512, 15 fares equal 0).
- Age has 177 missing values, Cabin has 687.
- Pclass and Fare are negatively correlated (-0.55).
